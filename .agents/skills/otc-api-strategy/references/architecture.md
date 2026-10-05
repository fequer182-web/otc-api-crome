# Architecture and implementation landmarks

Read the canonical files before relying on this summary: `PLAN.md`, `docs/API.md`, and `configs/calibrations/README.md` remain authoritative.

## Runtime flow

```text
OTClient objects in RAM -> readers in OTCApi.dll -> JSON-lines named pipe -> separate app
separate app -> pipe command -> client input/function on UI thread -> OTClient acts
```

- `src/core/dllmain.cpp` starts the pipe and the player, container, creature, and map readers.
- `src/ipc/pipe_server.cpp` owns the single-client named pipe.
- `src/ipc/commands.cpp` validates/routes requests and formats action replies.
- `src/core/player_reader.cpp` owns the live profile, LocalPlayer restoration, player/inventory polling, calibration state, and profile saving.
- `container_reader.cpp`, `creature_reader.cpp`, and `map_reader.cpp` discover/read their respective object graphs and publish snapshots or diffs.
- `src/core/actions.cpp` resolves client functions and executes actions through the game window thread.
- `src/core/profile.cpp` and `include/otc_api/profile.h` define `{buildId}.json` serialization and layout fields.
- `tools/p1-calibrate.js` through `p5-calibrate.js` drive calibration; `pipe_test.js` and `p4-test.js` exercise the public surface.

The pipe contract is public. Calibration commands are tooling internals, and offsets/RVAs never leave the profile layer.

`profile_store.cpp` saves runtime calibration to `<dll>/calibrations/{buildId}.json`. A valid external file has precedence; otherwise it loads the exact buildId profile compiled into the DLL from `configs/calibrations/`. There is no game-side or CWD fallback. `tools/embed-calibration.ps1` promotes the runtime JSON and rebuilds the portable DLL. The pipe is single-client; calibrators and the Monitor must connect at different times and at a Windows integrity level compatible with the game.

## Read invariants

- `buildId` fingerprints the executable PE on disk.
- Find one object anchor and express layout as relative offsets. Avoid one absolute address per API function.
- P1 anchors LocalPlayer; P2 open containers; P3 known creatures; P5 map tile blocks.
- Preserve `playerStats.position`: prefer the P1 field, then LocalPlayer's tile using the P3 layout and cache the live offset.
- P2 emits only open container windows. `capacity` is grid slot count; names compare case-insensitively.
- Smart-pointer width is calibrated rather than inferred from process architecture. The green Karma client uses an 8-byte Win32 `shared_ptr`; the current DeusOT build uses 4-byte raw/intrusive pointers. On x64, a raw pointer is 8 bytes and an MSVC `shared_ptr` value is 16 bytes. Keep the profile-first and established Win32 paths in their current order, then consider the additive 16-byte x64 representation, selecting it only from live evidence and persisting it in the new profile.
- P3 omits LocalPlayer, filters to the same `z` and at most 12 Chebyshev squares, and classifies kind from OTClient ID ranges.
  Calibration must use the exact visible HP percentage. The tool defaults to
  100 for a full-health fixture; an explicit 0..100 value is required otherwise.
  A field is not valid merely because its current value lies in that range.
- P5 reads RAM at runtime, returns non-empty tiles on the player's floor within the profile radius, and derives coordinates from block key/index rather than Tile fields.
  TibiaScape x64 saved a coherent `map-blocks` layout after the MSVC x64 RTTI
  correction and a later saved-profile read followed the current position with
  the expected radius-8 window. A clean restart restored P1/P2/P3/P5 directly,
  including another map position, and the byte-identical profile was promoted.
  This does not validate unobserved action effects or replace Karma regression.
- A P1 hit is distributable only with `chainSteps>0` and a clean restart without hints. Chainless HP copies are diagnostic candidates, never persistent identity.
- Failed saved P1 chains may recover through semantic Game members in a bounded,
  pointer-aligned 0..64-byte window. Position/equipment validation and two observations
  are required; only the chain changes. Valantis needs +4, not +0. See `player_recovery.h`
  and the [2026-09-02 evidence](../../../../docs/CALIBRATION-NOTES-2026-09-02.md).
- On x64, recovery must accept a calibrated 16-byte inventory `shared_ptr` stride.
  When bind metadata cannot identify Game, a restored module-relative P2 collection
  can bound a nearby LocalPlayer-field search. Require position, all equipment
  pointers, the complete stats layout and two equal observations before replacing
  only the P1 chain.
- P2 heap collection references require dereferencing both hops; candidate chains must
  resolve exactly to the discovered collection before acceptance. Closed containers can
  survive through Lua references, so a same-name object is not collection membership.
  After established discovery fails, a module-resident map may be accepted only when
  its complete tree, container indices and live item evidence agree across all name hits.

## Action and ABI invariants

- Invoke OTClient functions on the game window thread with `PostMessage`; synchronous dispatch can deadlock dispatcher-backed calls.
- The legacy bind scanner reads absolute x86 immediates. On x64, add only a
  RIP-relative `LEA` decoder fallback for bind strings, module objects and method
  targets. An inline Game may begin with LocalPlayerPtr instead of a vtable; require
  the independently calibrated P1/P2/P3 fields to form one bounded module cluster.
  TibiaScape build `pe-55ddf475-6a82c258-00fdb000-009d6200-8664` proved this
  fallback for `say` live and persisted the discovered Game/talkChannel RVAs in
  its own profile. Do not infer that the remaining x64 action ABIs are equivalent.
- `attack` and `follow` take CreaturePtr by value: increment shared-pointer uses before the call. Repeating the same target is treated as sticky by the pipe and must not trigger the client's toggle-off behavior.
  On MSVC x64, pass the address of the caller's 16-byte temporary rather than
  flattening its two fields into registers. Do not publish expired control blocks
  as actionable creatures. The unambiguous 0x40000000..0x7fffffff monster range
  overrides an inconsistent optional kind field.
- Raw/intrusive x86 creature actions are a separate ABI. Inspect the method epilogue (`ret 4` versus `ret 8`) instead of branching on a server. A non-null raw target is currently fail-closed because direct WndProc invocation re-enters callbacks/dispatcher on the DeusOT build; null cancel remains separate.
- `Game::follow` cancels attack. Attack chase is `setChaseMode`, exposed as `attack` with `follow: true|false`.
- `Game::move` receives its smart pointer by reference; do not bump uses.
- `Map::getTile` returns a TilePtr slot on the known ABI, not a raw Tile pointer. Unwrap before calling `Tile::getTopUseThing`.
  On MSVC x64 the TilePtr control block is at `+sizeof(void*)` and RTTI Complete
  Object Locator TypeDescriptor fields are 32-bit image RVAs. TibiaScape x64
  validated tile `look` live after applying those native-width rules.
- `click` means client `use` on the tile's top-use thing. It is not mouse clicking or walking.
- Action success requires live client behavior and should report `via: "client"` except key-based `step`/`stop`, which report `via: "keys"`.
- Ambient-light discovery keeps the Win32 accessor matcher first. The additive
  MSVC x64 form must resolve bind names through RIP-relative references and prove
  matching UIMap/MapView displacements in getter and setter. Its RTTI COL stores
  a 32-bit TypeDescriptor RVA, while vftable[-1] points to the COL at native
  width. A bounded x64 heap scan may prioritize the live LocalPlayer neighborhood
  but must still validate UIMap and MapView RTTI. TibiaScape validated two on/off
  cycles and persisted build-specific setter/getter RVAs.

## Known map layout caution

The green KarmaOT_GL profile uses 16 `std::map` tile-block collections with stride 8, 32x32 blocks, OTClient block-key order, and embedded TilePtr slots. Its map node key is at offset 16 and tile array at 20; this deliberately differs from the P3 creature map's shared-pointer alignment at 24. These are calibration facts, not C++ constants for all clients.

The current DeusOT profile preserves the 32x32/key structure but uses 4-byte TilePtr/things and a things vector at Tile+36 instead of Karma's Tile+40. This is why `tilePtrSize`, `itemPtrSize`, and `thingsOffset` all remain profile fields.

## New-executable validation flow

```text
fresh DLL + emitted buildId
  -> P1 exact hints (chainSteps > 0)
  -> refine position/states/inventory with concrete hints
  -> P2 open/update/close
  -> P3 appear/update/disappear
  -> safe P4 actions / map anchors
  -> P5 and move one SQM
  -> restart same PE without hints
  -> promote profile + rebuild
  -> Monitor as the sole pipe client
```

The current DeusOT build `pe-a6b7516c-6a8eddb3-01ba3000-0121a200-014c` has live-validated P1/P2/P3/P5 read coverage. `attack`/`follow` with non-null raw targets are explicitly not green and retain zero RVAs. The older `pe-a9376da6-…` profile is another PE with only historical P1 coverage.

## Validation routing

- Contract/parser change: focused pipe test plus affected snapshot/action behavior.
- Profile serialization change: round-trip/load the profile and verify old JSON remains accepted.
- Reader/scan change: relevant calibrator and pipe state/events, then live KarmaOT_GL regression.
- Action change: relevant `p4-test.js` command and visible in-client outcome, then live KarmaOT_GL regression.
- Build/injection change: produce the matching pair in `dist/` (`OTCApi-Win32.dll` + `OTCInjector-Win32.exe` or x64 equivalents), inject, connect, and observe expected `dllStatus`.
- Monitor handoff: close calibrators, match process privilege, require `ready`, and compare all read states against the UI. `connected` alone is not readiness.
- New build support: publish a per-surface matrix and preserve explicit external gaps. Static parsing/build checks do not count as the required live regression of a previously green client.

- P3 position candidates must reproduce the independent P1 LocalPlayer position when available. Reject the OTClient `0xffff` coordinate sentinel and keep P1 as the runtime viewport anchor so a bad P3 offset cannot hide valid creatures.

- Treat creature ids as lifecycle-scoped. Discard them on `creatureDisappear`; never retarget another same-name creature silently. Resolve a fresh id from an exact, unambiguous position when a test must survive target replacement.

- MSVC shared_ptr strong uses follow the native-width control-block vptr; balance by-value calls at `_Rep+sizeof(void*)`. Returning without an exception is not sufficient: validate the action's observable client state before `ok:true`.

- Recover x64 CreaturePtr action arity from call sites. If the method branches past protocol send when `R8B` is true, treat it as local-only: an empty CreaturePtr encodes cancel and both API attack and cancel pass false. Do not reuse that arity for `follow`.


- Mark attack/cancel green only after live chase or damage and after cancel stops server-side combat. Local target selection alone is insufficient.

- Inventory hint slots use the OTClient enum: head, necklace, backpack, armor, right hand, left hand, legs, feet, ring, ammo (1-10). Verify the UI slot; a correct item id paired with the wrong slot can persist a rotated array anchor.
