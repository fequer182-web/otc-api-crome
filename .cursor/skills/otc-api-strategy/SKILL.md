---
name: otc-api-strategy
description: Enforces the otc-api Rifbot-style strategy after the P0–P5 pipe baseline — injected DLL, memory-first reads, named-pipe JSON, client-executed actions, calibration per exe buildId, never break a working server (KarmaOT_GL), implement from scratch, no new-poc copy, no XTEA/Winsock/protocol. Use in the otc-api repo for any coding, planning, DLL, injector, pipe, LocalPlayer, containers, battle list, map, say/step/attack, new pipe fields, new client actions, calibration, a new .exe/server, or when the user mentions Rifbot, new-poc, wire, Karma, DeusOT, the app repo, healer, or cavebot.
---

# otc-api strategy

Read this skill **before** planning or writing code in this repository. Re-read after a long detour. Do not skip.

Canonical docs: [PLAN.md](../../../PLAN.md), [docs/API.md](../../../docs/API.md). Baseline table: [reference.md](reference.md).

## Objective

Keep a **complete game API** on `\\.\pipe\OTCApi` and grow it by features:

- **Read** the OTClient world from process memory (player, inventory, containers, battle, map).
- **Act** by making the client perform the action (window key/mouse or in-process client function).
- **Never** decode or encrypt Tibia packets. The client already did.

P0–P5 are **closed** (green on KarmaOT_GL). New work is incremental: a pipe field or an action the live client obeys. Document it in `docs/API.md` first.

This repo is **API only** (DLL + injector + pipe contract + `buildId` profiles + optional `tools/` calibrator). The player app (UI, scripts, healer, cavebot) is a **separate repo**.

## Compatibility — working servers

QUALQUER MUDANÇA QUE FOR FEITA NO CODIGO NAO PODE QUEBRAR OQUE JA EXISTE E FUNCIONA EM OUTROS SERVIDORES.

This is a hard rule. KarmaOT_GL (and any other `buildId` already green) is the regression baseline. A new `.exe` (DeusOT, …) gets its **own** `{buildId}.json`. It does **not** get a C++ special case, and it does **not** get a global heuristic that changes what already matches on a working client.

Before changing scan/read/act C++:

1. Study the miss (log + layout). Do not patch on the first hypothesis.
2. Prefer **additive** fallbacks: the path that already works on Karma must still run first and still win when it matches. Do not retune scores, windows, or `looksLike*` so Karma’s hit is replaced.
3. Never `if (server == …)` / `if (exe == …)` / `if (buildId == …)` in C++. Layout differences live in JSON.
4. After any such C++ change: inject **KarmaOT_GL** (or the last green `buildId`) and confirm the same pipe fields/actions still work live. A DeusOT-only “fix” that is not re-checked on Karma is not done.
5. A failed refine on a new server is **not** a license to loosen validation (vtable, item id, 10-slot array) for everyone.

Support is per surface, not a single yes/no label. A build may be green for P1/P2/P3/P5 and still have a P4 ABI gap. Record that matrix explicitly; keep unresolved action RVAs at zero and fail closed. Never call a read-ready profile “fully green” when an action was not obeyed live.

New-exe inventory notes: [reference.md](reference.md).
Canonical new-exe runbook: [configs/calibrations/README.md](../../../configs/calibrations/README.md#fluxo-completo-para-um-exe-novo).

## From scratch — no new-poc

Implement every file in this repository. **Do not copy, port, or merge** `C:\Projetos\new-poc` (or POC2 / tibia-henrique-poc).

`new-poc` is a closed experiment. Its wire/XTEA path is what we are **not** doing. It is not a code donor.

If a past approach is useful as a warning (e.g. “packet decode fought memory”), describe it in one sentence. Then write new code.

## Every task — gate

Copy and fill:

```
Feature:
Valid delivery? field on the pipe | action the game obeys | neither (STOP)
Touches wire/XTEA/opcode? no | yes (STOP)
Copied from new-poc? no | yes (STOP)
Belongs in the app repo? no | yes (STOP — do not build here)
Documented in docs/API.md? yes | no (write the contract first)
Breaks a working buildId (KarmaOT_GL or other green)? no | yes (STOP)
C++ branch on server/exe/buildId? no | yes (STOP)
```

If the work is not a **new pipe field** or an **action the live client obeys**, do not do it (docs/build/calibration that serve that delivery are allowed).

One feature at a time. Do not start healer/scripts/Electron product UI. Do not invent a P6 or a backlog.

## Read vs act (do not mix)

| Kind | How | Not how |
|------|-----|---------|
| Read (P1, P2, P3, P5, new fields) | Find one **object** in the client, relative offsets from that anchor, store in `{buildId}.json`, expose JSON | One absolute offset per API function; packet parsers as world model |
| Act (P4, new actions) | Key/mouse to the game window, or call a client function so **it** sends | XTEA, `send()` on the game socket, packet encoder |

Historical anchors: P1 `LocalPlayer` → P2 open containers → P3 battle list → P5 map tiles. A new read feature still picks **one** object and relative offsets.

## Hard bans

Never add:

- Winsock hooks (`send` / `recv` / `WSARecv` / `GQCS`)
- XTEA, key scan, checksum/header brute
- Opcode decoder/encoder, protocol parsers
- Network as source of HP, position, creatures, containers, or map
- `ready` that waits on a network key
- `if (server == Karma)` / `if (exe == …)` / `if (buildId == …)` or hardcoded exe names in C++
- A scan/heuristic change that makes a green `buildId` stop matching so a new client can match
- Product Electron app, Lua VM, healer, targeting, looter, cavebot, waypoint walker
- Offsets leaking into the pipe JSON
- Source files copied from new-poc

## Build

Build internals: `build/` (Win32) and `build-x64/` (x64). Final artifacts are
always together in `dist/` as `OTCApi-Win32.dll`, `OTCApi-x64.dll`,
`OTCInjector-Win32.exe`, and `OTCInjector-x64.exe`.
Injector, DLL, and target process must have the same architecture. Architecture
support is additive: an x64 fallback must not reorder, widen, or weaken a green
Win32 path. On x64, test both the native 8-byte raw pointer and the 16-byte
two-pointer `shared_ptr` representation; persist the discovered width only in the
new `{buildId}.json`. Never infer smart-pointer width from process architecture.

If the linker cannot overwrite `OTCApi.dll` (`LNK1104`, file in use): identify the injected game holding that exact DLL, then terminate it and rebuild to the same folder. The user explicitly granted standing authorization on 2026-09-07 for this termination whenever the loaded DLL blocks a rebuild; do not ask for confirmation again. Before each termination, confirm the current PID and the absolute path of its loaded DLL against the intended build output. Terminate only that confirmed PID, never by executable name or for unrelated processes. Do not create `build/ReleaseNew`, `ReleaseNew2`, `OutDir` extras.

```
taskkill /F /PID <pid>
cmake --build build --config Release --target OTCApi OTCInjector
```

The host must be restarted and injected again after that kill. Tell the user.

Game, injector, Node calibrator, and Monitor must run at a compatible Windows integrity level. `OpenProcess` error 5 or pipe `EPERM` is usually a privilege mismatch. The pipe has one client: do not leave Monitor connected while a calibrator runs. If the injector reports `already loaded`, restart the exact game process before claiming the newly built DLL was tested.

## Calibration (read work)

- `buildId` = fingerprint of the PE **on disk**, never `.text` in memory
- Profile = layout of that **build**, not a character. Level/HP hints are not identity
- Offsets **relative** to the current anchor. No absolute addresses in JSON
- Restore: pointer-chain first; heap scan only as fallback
- `capacityScale` and offsets live in the JSON, not in C++ `if`
- P1 acceptance: supply all exact UI hints when available. Save only a restorable chain (`chainSteps > 0`), never a chainless HP copy. Refine position/states/inventory with an exact item id and slot, then restart the same PE without hints. Mixed fields are profile data: e.g. stats can be `double` while experience is `uint64`; optional unknown fields stay omitted.
- Re-running full P1 for the same buildId replaces the P1 chain and stat layout but preserves already calibrated position, states, inventory, P2, P3, P4, and P5 surfaces unless that run produced a replacement for the same surface. Never carry surfaces across different buildIds.
- P2: pointer width is calibrated, not inferred from Win32. Preserve the existing 8-byte `shared_ptr` path first; an additive raw 4-byte `Item*` path is valid when the profile and live item id prove it. Container `--name` is case-insensitive; `--capacity` is window slot count. Only open windows qualify. Collection may be `map` or `umap`; element width controls deque layout. Initial calibration needs an item. Same-name objects may be stale Lua references: when normal chain discovery fails, a module-map fallback must prove tree membership and matching window indices across all candidates, not trust the first name hit. Keep empty/closed states valid after calibration.
- P3: calibrate `creaturePtrSize` independently and preserve the shared-pointer path. Known builds use either 8-byte shared `CreaturePtr` (map T* at 24) or 4-byte raw/intrusive pointers (map T* at 20). Do not make either global. `kind` comes from OTClient id bands, not heap likeness. Pipe list: same `z`, ≤12 SQM, no LocalPlayer. Do not invent a default HP hint: use `--hpperc` only for an exact observed bar. Keep the established Win32 position discovery before additive x64 mirror checks; when LocalPlayer and Creature layouts differ, an exact target HP may be retried without the player-field mirror after the stronger check fails.
- P4: dispatcher-backed actions use asynchronous UI-thread dispatch. Preserve established shared paths. Shared `attack`/`follow` take `CreaturePtr` by value and bump `_Rep`; raw/intrusive x86 methods may end in `ret 4` or `ret 8`, which must be inspected from the method rather than assigned by server. A non-null raw creature action is fail-closed until a dispatcher-backed call route is demonstrated live; null cancel is separate. `Game::follow` cancels attack; chase is `setChaseMode` via `attack` `{follow:true}`. `Game::move` is by reference. `Map::getTile` can return a smart-pointer slot; unwrap according to calibrated width.
- P4 x64 discovery: keep the x86 immediate-address scanner unchanged. As an x64-only fallback, decode bounded `LEA reg,[RIP+disp32]` references to Lua bind names and image targets. A clustered P1/P2/P3 module layout can identify an inline Game whose first member is LocalPlayerPtr and has no vtable at offset zero. Persist only RVAs proven by a live action.
- P5: block size, map node layout, TilePtr width, thing width, and `thingsOffset` all live in JSON. The green Karma layout uses 8-byte smart pointers and things at `Tile+0x28`; the current DeusOT build uses 4-byte pointers and things at `Tile+36`. Both keep OTClient block-key semantics. Never turn either layout into a universal constant.
- Position: `playerStats.position` uses the P1 offset; if that fails, the LocalPlayer tile (P3 creature layout) and a cached live offset. Do not drop `position` while the char is on the map.
- P1 restart recovery: accept 4/8/16-byte calibrated inventory strides. If Game bind metadata is unavailable but P2 has a module-relative collection anchor, a bounded nearby module scan may repair only the P1 chain after two identical candidates pass position, every equipment pointer, and the full saved stats layout. Never reuse an incidental multi-object chain merely because it has several steps.

## New executable calibration gate

Follow this order and do not skip restart validation:

1. inject the fresh Release and record the emitted PE `buildId`;
2. P1 full hints, requiring exact snapshot and `chainSteps>0`;
3. P1 refine for position/states/inventory with observable hints;
4. P2 open/update/close and P3 appear/update/disappear;
5. safe P4 actions; use tile `look` to resolve map anchors when needed, and stop at any unproven ABI;
6. P5 map, then move one SQM and verify the window follows;
7. restart without hints, promote the DLL-side `calibrations/` JSON to `configs/calibrations/`, rebuild, and test the Monitor with no calibrator connected;
8. live-regress an already green build after any C++ scan/read/action change, or record the external validation gap explicitly.

Approved profiles in `configs/calibrations/` are compiled into the DLL. A valid `<dll>/calibrations/{buildId}.json` remains the writable calibration override and wins when present; if it is missing or invalid, load the embedded profile for the exact buildId. Game-side JSON is ignored. After P1-P5, run `tools/embed-calibration.ps1 -BuildId <id> -Architecture <Win32|x64>`; it must force regeneration of the generated catalog even when the copied JSON keeps an older timestamp. Distribute the rebuilt DLL without requiring external profile files.

## Definition of done (feature)

Contract in [docs/API.md](../../../docs/API.md) + live client shows the field or obeys the action. Closed P0–P5 **Pronto** lines stay in [PLAN.md](../../../PLAN.md) as the baseline. Do not mark a read done because a packet parsed. Do not mark an action done because a packet was built — the character in the client must move or speak.

For a new executable, definition of done also includes a second-process restore without scan, the profile copied into the normal Release calibration directory, and an explicit per-surface support matrix. Build success and old-profile parsing are not substitutes for live regression.

## Examples

**Do:** document a new pipe field in `docs/API.md`, then read it from the current anchor and emit JSON.

**Do:** `{"action":"say","text":"exura"}` → client speak → chat appears in game.

**Don't:** copy `pipe_server.cpp` or `injector/main.cpp` from new-poc.

**Don't:** add a Winsock hook “only to capture say confirmation”.

**Don't:** implement heal scripts in this repo.

**Don't:** parse map opcode `0x64` because a feature is “map”. Map is memory tiles.

**Don't:** `cmake --build … -p:OutDir=build/ReleaseNew2` because the DLL is locked. Kill the game process and overwrite `build/Release`.

**Don't:** open a second feature before the current one is in `docs/API.md` and verified live.

**Don't:** change inventory/position/container scan windows or scores for DeusOT (or any new `.exe`) without an additive fallback and a live Karma re-check.
