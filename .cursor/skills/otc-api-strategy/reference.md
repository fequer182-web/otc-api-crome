# otc-api strategy — reference

Read from SKILL.md. P0–P5 are the **closed baseline**. New work is one feature at a time (pipe field or client action), documented in `docs/API.md`.

Canonical contract: [docs/API.md](../../../docs/API.md). Layout/ABI discoveries: [configs/calibrations/README.md](../../../configs/calibrations/README.md).

## Baseline (etapa 1 — fechada)

| Phase | Delivery | Done when |
|-------|----------|-----------|
| P0 | DLL + injector + pipe, no network | Inject → pipe `connected`. No XTEA/Winsock in tree |
| P1 | Self + equipment from memory | Two chars, same build, correct stats. Log: pointer-chain resolved. `position` present on the map |
| P2 | Open containers from memory | **Green** (KarmaOT_GL): open BP → items on pipe; close → gone |
| P3 | Visible creatures from memory | **Green** (KarmaOT_GL): appear/update/disappear; `id,name,x,y,z,hpperc,kind,skull,inViewport,distance`; no self |
| P4 | say, step, use/move, attack, then walkTo | **Green** (KarmaOT_GL): `say` / `walkTo` / `useItem` (+ `to`) / `attack` (`follow?` = chase) / `cancelAttack` / `follow` / `cancelFollow` / `moveItem`; `step`/`stop` via keys |
| P5 | Tiles around player from memory | **Green** (KarmaOT_GL): `getState what=map` returns ground under the player; walk 1 SQM → window follows |

P4 action order (historical): `say` → `step` → `use`/`move` → `attack` (`creatureId` = P3 `id`) → `walkTo`.

Out of this repo: app UI, player scripts, healer, cavebot. A **separate** app repo consumes the pipe.

## After P5

Do not invent a P6. A feature is: contract in `docs/API.md` → memory read or client-executed action → live verify. One at a time.

## Pipe (summary)

Events: `{"type":"event","event":"<name>","data":{}}`  
Commands: `{"action":"<verb>",...,"requestId":"..."}`  
Full field list: [docs/API.md](../../../docs/API.md)

`dllStatus` `phase`: `loaded` (DLL up) then `connected` (pipe client attached) then `ready` (live LocalPlayer memory).

P1 `playerStats` / `inventory` re-emit every ~250 ms (full snapshot). P2/P3 emit diffs. `getState` replies with event `state`. `ping` → `pong`. Unknown `action` = no reply.

`playerStats.position` is present while the char is on the map (P1 offset; fallback LocalPlayer tile / P3 layout).

P4 `attack.follow` is chase (`setChaseMode`), not `Game::follow`. Repeat same `creatureId` does not toggle off.

## Code origin

Write new files in this tree. Do not copy `C:\Projetos\new-poc`. That repo is not a source tree for otc-api.

## Build output

Build internally in `build/` or `build-x64/`; publish final artifacts in `dist/`
with architecture suffixes. If the matching DLL is locked, kill the injected game
process and rebuild. Never `ReleaseNew*`.

## Compatibility (working servers)

Any C++ change must keep green `buildId`s working (KarmaOT_GL first). New client = new JSON, not a C++ `if`. Study a miss before patching. Additive fallback only; re-verify Karma live. Details: SKILL.md section **Compatibility — working servers**.

## DeusOT P1 inventory miss — investigação histórica

Host: `DeusOT.exe` (`buildId` `pe-dbba2c22-6a84550e-01b95000-0120e400-014c`). MSVC Win32 OTClient (`VCRUNTIME`, `shared_ptr`). Equipped bag id 2853 slot 3.

Live evidence (do **not** retune Karma `probeInventorySlots`):

- A 2-step chain is not enough: PID 5048 skipped two chainless copies then locked `0x14A6E870` (`healthOff=112`, `vtable=0`, `chainSteps=2`). HP/mana/level matched; **cap=5, exp=4.7e11, totalCapacity=2**, position `{29440,25462,0}`. JSON had `freeCapacity` and `maxMana` both at 16 (discoverFields left Profile defaults when `--cap/--exp` did not land). Scan now **requires** hinted cap and exp when those flags are set. Karma without `--cap/--exp` is unchanged; with them it already matched.
- PID 7548: rebuild + scan saved **chainSteps=2** again (`healthOff=1588`, `vtable=0`, deref `10673508`, position `{29440,25462,0}`). `healthOff>=256` treated that 2-step copy as strong and stopped at `hpPairs=1`. Strong chain is **vtable or ≥3 steps** only (Karma 2-step still has vtable). Inventory on that object: inline-u16 `stride=12` failed live check (slot 3 empty) — correct reject.
- PID 23888: the good 3-step lock (`healthOff=1384`). Inventory: `idHit rel=-332` `257 116 [2853] 0 … 1`. Same miss with and without `--slot`.
- PID 18120: rejecting 2-step no-vtable worked (`chainSteps=0`, not saved). The 3-step never appeared: `findChain` filled `ptrs=6400470` from `.text` immediates, then each 2-step walk hit 8s and logged `hp-pair chainless` (no `weak chain`). Good first RVA is in `.text` (`21272`), so the 2-step must still read the image; it only follows values that land in committed heap.
- PID 14396: scan hung ~6 min after two `layouts miss` (no `findChain cache` log). `prepareHeapMids` sorted/probed every unique heap pointer with no timeout, and `extraUntil` grew by that wall time. Cap prepare; do not extend extra scan by more than 8s per `findChain`. Skip restore of the stale disk chain while `phase=scanning`.
- PID 27100: scan finished (`timeout=1`) and calibrator correctly refused `chainSteps=0`. `prepare` hit 2s on `.text` order: `ptrs=3040777 checked=6513 mids=5`, then miss on the copy cluster (`0x0B26DC68`, `0x0B26E3D0` +1896). 2-step never saw Game. Prepare now unique-mids **near statsBase** (256 MB) closest-first, then vtable; skip 2-step until that list is ready.
- PID 25688: `near=121649 mids=354`. 2-step ran but `findChain` kept **1-deref** hits (`steps=2`, `healthOff=1456/3352`, `vtable=0`) because score was `healthOff` only — a stats copy with a larger noderef beat a 3-step LocalPlayer. Score is now vtable, then `steps>=3`, then healthOff. Karma 1-step vtable still returns before 2-step.
- PID 2960: chained hit `0x14B8DA80`, `healthOff=3704`, **chainSteps=3**, cap/exp match. Refine `inline-u16 arrayOff=-258 stride=2` was a **false row** (uint32 2853, bag on pipe slots 2 and 4). Heap follow must skip interior pointers; live-check hinted slot before save.
- Good scan (PID 24916): skipped that copy (`int32 hp-pair layouts miss`), locked `0x155DE104`, chain 3 steps, `healthOff=736`, `levelPercent=0`.
- `--refine --inventory --id 2853` on chained object: `itemObjs=0 heapPtrs=281 idHits=1 probe=0`. No Item* with vtable in the object; **2853 appears once as `uint16`**. Next fallback: inline id row (`slotsArePointers=false`), only after pointer scans miss. Skip `skip-unknown` when `itemObjs=0`. Karma still matches the 10-`ItemPtr` path first.
- Later chained lock (`statsBase=0x15A6FB54`, `healthOff=48`, `vtable=0`, `chainSteps=3`): stats match, but inventory window collapsed to **span=48** (`idHits=0 heapPtrs=13`). `objectBaseOf` treated the last chain step (+48) as LocalPlayer start — that is a stats field. `--id` miss then widens after-stats to +4096 and scans the chain parent (object before last deref). Tight 400-byte ItemPtr path unchanged. Position `{33104,2783,0}` / `states offset=-4` on that refine are still packed false positives (separate).

- PID 27852: scan hung after `calib hints` with **no** `fillDataPtrs` log — two full `.data` walks called `VirtualQuery`/`looksLikeSharedRep` on every aligned word (minutes). Collect with `ptrInRanges` (already-built heap map) and a 1.5s cap; log `fillDataPtrs start` immediately.
- PID 22372 (after PAGE_GUARD skip): no crash. `fillDataPtrs` `ms=1515` `.bss-first` → `ptrs=54 shared=8 vtable=48` `strong=0`. Heap then `502 MB, 3 hp-pairs` (copy `0x0DC2E0D0`, layouts miss `0x0DC2E770`) — `MEM_MAPPED` ate the 20s extra. Do not lock copies.
- PID 25620: “small writable first” walked **6/58** module regions → `ptrs=0`. Heap high-to-low hit `0x9699AF44` (mana miss even `[-1024,1536]`) and burned 512 MB before `0x14xxxxxx`. Revert module walk to **high-address first**; heap HP scan `MEM_PRIVATE` **below 2GB first** (low-to-high), then high VA. Keep Game inners to +512 and int32 wide window after tight miss.
- PID 22188: `ptrs=54 shared=8 vtable=48` again. Shared T* have no stats in 4KB (`vt=0` except `0x0ED015F0`). Game+512 (`gameInner=6144`) `strong=0`; one `exp miss` at `0x1E346750`. Heap copy `0x0AEFE2D0`, mana miss `0x167349FC`, then **1708 MB / 20s** in huge private regions (`scanned += RegionSize`, extraUntil ignored byte cap). Next: Game waves to +4096 (breadth-first, 4s), shared probe 8KB, int32 field window `[-4096,4096]` after medium, heap 2s/region and count bytes walked.
- PID 23892: Game waves **did** reach +4096 (`gameInner=31362`, 4s) and still `strong=0`. `fillDataPtrs` only **walked=4/58** high regions — those 55 ptrs are not `g_game`. Heap copy `0x0C17DF80`; object window on `0x0C17E670` (mana/exp ~−1.7KB) still chainless. Walk PE **`.data` then `.bss`** first; Game-walk `.data` slots before other vtables.
- PID 21668: `.data` walked (`data=1 bss=0`) but **shared=0 vtable=3** — fillDataPtrs drops in-module first words (`!inHeap`), so a global `Game g_game` never enters `dataPtrs`. Then **~8s heap 512 MB**. Skills UI: soul **100** (copies had soul=HP 155), speed 222. Collect static C++ objects (vtable in `.data` / pointer-to-static) as Game candidates.
- PID 15316: PE has `.data` 2.6 MB, **no `.bss`**, plus Detours (`.detourc`). `staticObj=95` then Game-walk **97** objects hit 4s at `gameWave=2048` (`gameInner=42748`) `strong=0`. Score static/Game by shared_ptr+heap ptrs in first 1 KB; keep top 16.
- PID 21708: `gameObjectScore` **during** `fillDataPtrs` walk regressed heap collection (`vtable=1 staticObj=29`, `walked=4`). Real `g_game` is a `.data` slot → heap `Game*`. Remove score from walk; cap static at 8; rank heap `Game*` before static for Game probe.
- PID 19112: `vtable=6 heap=5` but `findChain` `twoStep` capped at **+256** — DeusOT LocalPlayer ref often past +256 on `Game`. Walk **`.data` only** (2.5s), no static noise; `twoStep`/`followInner` to +4096 with second hop.
- PID 10248: `ptrs=2` regression + Game probe stuck at `gameWave=64` (`gameInner=23`) — second hop in `followInner` too slow; injector said **already loaded** (stale DLL risk). Bulk 64KB `.data` scan + deferred vtable filter; `threeStep` in `findChain`; revert `followInner` hop.
- PID 27000: bulk `heapSeen=3633` but post-filter hit **1.5s budget** → `ptrs=1 vtable=0`. Finish uniq vtable/scored pass without walk budget; shared_ptr probe runs `followInner`; mids accept `gameObjectScore>=0`; chain hops use `looksLikeHeapPtr` (MAPPED ok).
- PID 27692: scan **hung** after `fillDataPtrs start` — `gameObjectScore` on every uniq (~3k). Cap uniq checks at 1024; `cheapHeapMemberCount` (256 B) for ranked fallback; full score only on vtable hits.
- PID 2924: `ptrs=69` but **42s** fillDataPtrs + **68 false Game** from cheapHeap; `findChain near=54` wrong axis (`g_game` in `.data`, not near stats). Fix: only `.data` slot→vtable; chain via `dataGame` first; drop cheap scored; quick hp precheck.
- PID 15496: `dataVt=7 shared=3` — log `data slot rva=…`; `dataGame`/`Game` walk include **shared** `.data` slots; `strong` = vtable or ≥3 steps or 2-step shared head (not bare `shared` flag).
- PID 22652: shared `rva=0x16E970C` `vt=0`, stats `0x1651xxxx`, `findChain` miss — `threeStep` hop scan was **512 B**; add `followTripleFromGame` on shared `g_game` (+4096/+4096); sort shared-first in Game probe.
- PID 24376: shared back (`shared=2`) but triple on `0x16E970C` ate **12 s** → `gameInner=0`. Game probe **before** shared triple; per-slot cap **3.5 s**; dedicated **6 s** game 2-hop budget.
- PID 29584: `gameInner=6144 gameWave=4096` but `strong=0` — path likely **4 heap hops** from shared `0x16E970C`. Add `followQuadFromGame` + `findChain fourStep` (shared-only, hop cap 512/1024).
- PID 28784: shared ate **15 s**; heap had only weak hp copies. Cap shared phases (1.5s/2s/2s); log `shared chain partial rva=… off1/2/3`; drop duplicate triple/quad passes.
- PID 25064: partial `inner=0x200FF` noise — `notePartial` requires hp/full + heap `>=0x01000000`; `consider` cap **8192**; filter `dataVt`/`dataGame` with `looksLikeHeapPtr`; retry lock from partial when `full=1`.

Do **not** put `levelPercent` 0–100 in `plausible()` — that vetoed the only `int32` 155/155 in 512 MB. Packed position false positives stay separate. After C++: re-check Karma inventory.

Packed position false positives (`8504,1716,9`, `z` walking) stay a separate issue.

## TibiaScape x64 P1/P2 recovery — 2026-09-07

- Build `pe-55ddf475-6a82c258-00fdb000-009d6200-8664`. The first P1 scan saved
  a four-step chain through a `FrameBuffer`; after restart its +1680 member was
  `1`, proving that chain incidental despite matching the complete snapshot.
- P2 found a stable module-resident container map. The verified LocalPlayer
  shared pointer was a nearby module field, while x64 inventory slots used a
  16-byte `shared_ptr` stride. Recovery searches only a bounded neighborhood,
  validates position, every equipment pointer and the saved stats layout twice,
  then replaces only the P1 chain.
- PID 10092 restored without hints: P2 was valid with zero open windows; two
  observations selected the same LocalPlayer; the saved P1 chain became a direct
  two-step module-field-to-stats chain. `playerStats` emitted HP 94/155, mana 5/5,
  level 2, experience 117, capacity 329 and position 32095,32204,7.
- This validates P1 restart recovery for this PE. It does not close P2/P3 event
  cycles, the remaining P4 actions, P5, profile promotion or the required live
  Karma regression.
- The first x64 `say` discovery retest timed out in the RIP-reference scan before
  saving RVAs or calling a client function. Per-byte page validation across the
  executable section was too slow; the decoder now validates each section once
  and walks its bytes directly. Do not interpret that timeout as an ABI crash.
- After restart/reinject, `say calibration-test` returned `ok:true` with
  `via:"client"` and was confirmed live. The build profile persisted Game RVA
  15717232 and talkChannel RVA 1344928. This proves only the x64 `say` route;
  every other P4 action still needs its own ABI and live-behavior validation.
- The first `walkTo` failed closed with `autoWalk not resolved` and kept its RVA
  zero because `pickAutoWalk` still used only x86 immediate xrefs. Its x64-only
  fallback now uses the same bounded RIP-relative string/target decoder as talk;
  x86 ordering and matching are unchanged. The retest moved the character to
  32096,32204,7 and persisted autoWalk RVA 1453952.
- The next tile `look` failed closed and kept `lookRva=0` because the shared
  `collectBinds` helper still used only x86 xrefs. That helper now adds the same
  x64-only RIP-relative decoder while preserving the established x86 path. The
  retest persisted look/map/getTile/topUse RVAs, then failed `tile not resolved`.
  Its log proved an x64 TilePtr slot with Tile* at +0 and control block at +8;
  actions still read +4 and used the x86 absolute RTTI TypeDescriptor. TilePtr
  reads now use native pointer stride and x64 RTTI resolves the 32-bit image RVA.
  After reinjection, tile `look` was executed and confirmed in the client. The
  profile kept look RVA 1332736, map RVA 15718208, getTile RVA 2230048 and
  topUse RVA 2606592. Discovered use/useWith/move RVAs remain unvalidated until
  each action's effect is observed live.
- The first P5 attempt used an out-of-range item hint (268436904) but failed
  earlier with no Tile at the player position. P4 had already proved that Tile;
  `map_reader.cpp` had a second x86-only RTTI parser. Its x64 TypeDescriptor now
  resolves the 32-bit image RVA, while x86 remains unchanged. Retry P5 without
  an item hint before applying a real client item id.
- P5 hints used to survive across pipe clients when the next tool invocation
  omitted `--id`. The tool now always sends mapItemId (zero clears it), the DLL
  treats zero as no filter, and the tool rejects values outside 100-59999 before
  connecting. Creature ids from `look` are never valid map item hints.
- The next no-id P5 run returned a coherent same-floor tile window around
  32096,32204,7, set `hasMap:true`, and saved the x64 `map-blocks` layout in this
  build's DLL-local profile. A later read without recalibration saw the player at
  32092,32203,7 and returned the matching radius-8 window x=32084..32100 and
  y=32195..32211, proving the saved map follows movement. A clean restart without
  hints then entered `phase:"ready"` and restored player, inventory, the open Bag,
  creatures, and the radius-8 map around 32097,32204,7 without a calibrator. The
  DLL-local JSON was promoted byte-for-byte to the source catalog. P2/P3 event
  cycles, unconfirmed P4 effects, and live Karma regression remain open.
- TibiaScape `setLight` required the existing x64 RIP-relative bind fallback plus
  a strict native accessor pair: both functions must expose identical UIMap and
  MapView member displacements. In x64 RTTI the COL contains a 32-bit
  TypeDescriptor RVA, while `vftable[-1]` is an 8-byte relocated COL pointer.
  Heap search starts near LocalPlayer on x64 so a recreated UI remains reachable
  within the four-second bound, and still requires UIMap/MapView RTTI. Two live
  on/off cycles applied intensity 1 and restored 0. The promoted profile stores
  setter RVA 1504544 and getter RVA 1505216.
- TibiaScape P3 initially confused a four-byte enum with HP. Exact 100% evidence
  corrected it to byte offset 104. Shared-pointer collections must omit expired
  control blocks before publishing snapshots. Standard monster ids in
  0x40000000..0x7fffffff take precedence over an inconsistent optional kind
  field. MSVC x64 passes the 16-byte CreaturePtr value through the address of a
  caller temporary; increment its shared count before the client destroys that
  temporary. `attack 1074106917` returned `ok:true` via the client with this ABI.

## DeusOT P1 closure — historical build

Build `pe-a9376da6-6a885df0-01b9c000-01215000-014c`, validated live on 2026-08-24:

- Root discovery is semantic and generic: Lua bind metadata for `talkChannel` identifies writable `Game` candidates. No executable, server name, RVA, or field offset was added to C++.
- Stable chain saved in the build profile: image-relative `Game` → `Game+0` LocalPlayer → stats block. The exact RVA and offsets live only in `configs/calibrations/pe-a9376da6-6a885df0-01b9c000-01215000-014c.json`.
- Mixed layout: health/mana/level/cap are `double`, experience is `uint64`, and displayed capacity requires truncation. Unknown optional fields are omitted rather than aliased.
- Snapshot after calibration: HP `138/155`, mana `5/5`, level `2` (`10%`), experience `110`, free capacity `290`, position `32025,32198,7`.
- Two clean process restarts resolved different heap addresses from the same profile and reproduced the complete snapshot and position without scan or hints.
- Live Karma regression was not available in this session: KarmaOT v1.3 is no longer available, and the local v1.4 process exited before injection. This is an explicit external validation gap, not a green result; old profile parsing/build compatibility is still checked statically.

This PE was superseded during the calibration effort. Its profile remains valid only for its exact fingerprint and must not be renamed to a newer DeusOT build.

## DeusOT full read closure — current build

Build `pe-a6b7516c-6a8eddb3-01ba3000-0121a200-014c`, validated live through 2026-08-27. Distributed profile: `configs/calibrations/pe-a6b7516c-6a8eddb3-01ba3000-0121a200-014c.json`.

### P1 / restore evidence

- Generic root: image-relative `g_game` discovered from OTClient/Lua bind evidence, then dereference `Game+0` to LocalPlayer and use a relative stats offset. No server name, executable name, build id, RVA, or Deus field offset exists in C++.
- Profile chain is three steps and restores independently of heap address. The current JSON records `Game` RVA, `Game+0` dereference, then stats at LocalPlayer+1600.
- Mixed stats encoding is real: health/mana/level/cap fields are `double`; experience is `uint64`; `capacityScale=1`. Unknown `totalCapacity`, `magicLevel`, and `soul` were omitted instead of reusing another offset.
- Profile-relative layout: experience +128, level +136, levelPercent +144, mana +152, maxMana +160, free capacity +32; player position is `int32` at stats−1588 and states at stats−136. These are evidence for this PE only.
- A live snapshot observed HP `136/160`, mana `10/10`, level `3`, experience `351`, free capacity `290`, and position `32055,32242,8`. Earlier hint sets with different HP/experience also resolved the same layout, showing that character values are scan evidence, not profile identity.
- `scan found no chained LocalPlayer (... HP copy ignored)` is the correct failure when only copied HP pairs exist in the 512 MB scan budget. The tool must never save those copies. `chainSteps=0` remains a hard rejection.

### P1 inventory / P2 / P3 / P5 evidence

- Inventory is ten pointer slots with `slotsArePointers=true` and `ptrSize=4`: each slot is a raw `Item*`, not Karma's 8-byte `shared_ptr`. Item id/count remain at object offsets 48/52. A known equipped item plus exact slot was required before save.
- Containers use an image-relative `std::map` anchor, raw Container* map values, and a `std::deque` of 4-byte Item*. A Bag with 8 slots and one occupied slot was the live calibration fixture. Open state and item contents were read from the pipe.
- Creatures use `std::map` with raw Creature* at node+20, width 4. Rat was found/reused without requiring attack; one observed id was `1074454001`. Object layout supplied id, name, int32 position, and uint8 hp percentage. LocalPlayer remained excluded.
- Map uses 16 floors of 32×32 map blocks, OTClient key order, embedded 4-byte TilePtr slots at node+20, and 4-byte thing entries. The things vector is at Tile+36, not Karma's Tile+40. `getState what=map` worked both without an item hint and with one; generic candidate scoring selected 36.
- The profile was promoted to `configs/calibrations/` and `dist/calibrations/`; those copies were byte-identical at the final package check.

### P4 and raw intrusive ABI evidence

- Safe paths resolved profile RVAs for `talkChannel`, `autoWalk`, `use`, `useWith`, `move`, `look`, `g_map`, `getTile`, and `getTopUseThing`. Live focused checks covered walk/look/use/useWith/move behavior needed by the read/map flow.
- Deus Item/Creature handles have one pointer word. This is not a malformed shared pointer; it is a separate raw/intrusive ABI selected from calibrated widths while Karma's shared path continues to run first for its profile.
- Static method evidence showed this build's `Game::attack` as `attack(CreaturePtr, bool)` on x86 (`ret 8`), not the shared `(T*, _Rep)` pair. The generic implementation inspects `ret 4` versus `ret 8`; it does not assign a signature by server/build.
- `cancelAttack` with a null raw pointer returned promptly and was observed live. A non-null Rat target entered `setAttackingCreature`/Lua callback work from the direct WndProc call and hung the client. Therefore non-null raw creature actions are intentionally refused until a dispatcher-backed route is resolved and live-validated.
- Current profile keeps `attackRva=0`, `followRva=0`, and `chaseModeRva=0`. This is an explicit capability gap, not a failed read calibration. Never fill these from static guesses merely to make `hasTalk` look complete.

### Reproducible flow learned from this build

1. Use the freshly built Win32 DLL, restart if injector reports `already loaded`, and match Windows privilege across game/injector/Node/Monitor.
2. Stay logged in on the map. Run P1 with exact current/max HP, current/max mana, level, experience, and free capacity. Require `chainSteps>0` and exact `playerStats`.
3. Refine position and inventory with x/y/z plus a known client item id and exact inventory slot. Run a separate `--battle` refine only while the battle state is active.
4. Open a non-empty container and calibrate its visible name and slot capacity. Then keep Rat visible on the same floor and calibrate P3 by name; attack is unnecessary.
   The P3 tool sends `hpperc=100` by default and accepts a different explicit
   `--hpperc 0..100` only when it matches the visible bar. Never save a merely
   in-range byte as HP; values 0..3 commonly alias enum fields.
5. Resolve only safe actions. A tile `look` safely stores map anchors needed by P5. Do not test non-null raw attack/follow.
6. Run P5 first without an item hint, then with a known tile item only if needed. Move one SQM and confirm the returned map follows.
7. Restart the exact PE and require `ready` without hints/scan. Promote its JSON, rebuild to the normal Release, close calibrators, then connect the Monitor as the only pipe client.

Full operator commands and acceptance gates live in `configs/calibrations/README.md`; keep this file as evidence and failure history.

### Remaining compatibility gap

The established Karma shared-pointer paths were preserved structurally and old profiles still load/build, but no live Karma regression could be completed: v1.3 is unavailable and the local v1.4 process exited before injection. Do not describe this as green. The next available Karma/other previously green PE must revalidate affected reads and actions live.

## Valantis / profile portability — 2026-09-02

Full evidence and limitations: [session notes](../../../docs/CALIBRATION-NOTES-2026-09-02.md).

- Runtime profiles save beside the DLL in `calibrations/`; game overrides are
  ignored. Approved source profiles compile into the DLL, while a valid external
  file keeps precedence during calibration. Missing or invalid external data falls
  back to the exact embedded buildId. The log still lives beside the game.
- Eight local profile copies were backed up and removed at the user's request. The
  source catalog currently has no JSON. Earlier DeusOT distribution statements above
  are historical, not a statement that those files ship in this checkout.
- Valantis `pe-61beeb3a-6a9365ea-00b47000-006cdc00-014c`: saved 4/5-step P1 chains
  failed after restart. Memory inspection proved a stale intermediate pointer.
- Semantic Game discovery found the LocalPlayer at member +4, not +0. Recovery
  probes a bounded aligned member window, requires calibrated position/inventory,
  validates objects and two observations, and replaces only the chain. No server branch.
- PID 4472 recovered to stats `0x20C22D08` and saved three steps. PID 1216 restored
  directly to `0x1DCB3520` at 16:08:30 without hints/scan. Game RVA `10776304`, member
  +4 and final stats +1200 are this build's profile data, never global constants.
- P2 heap-chain return incorrectly used a non-dereferencing final member. Fixed and
  guarded by equality with the discovered collection. Subsequent Valantis P2 succeeded
  via a direct module collection; this is not isolated live proof of the heap fallback.
- Later logs show successful P3 and P5 calibration. Final P2-P5 restart, event cycles,
  map movement, optional stats (`soul=7`) and look-coordinate output need validation.
- X/Y no longer have regional cutoffs; uint16 bounds remain. P3 floor-only hints use
  unknown XY distinct from valid zero coordinates. Explicit P1 region hints still filter.
- Valantis raw `attack` was executed live on 2026-09-03 through the client's
  `EventDispatcher::addEvent`. The dispatcher callback re-resolved the creature and ran
  on the client dispatch thread; the pipe returned `ok:true` and the process remained
  stable. Direct WndProc invocation remains blocked. Raw `follow` is still unvalidated.
- CTest and eight historical JSON round trips passed. Karma live and another-machine
  portability remain external validation gaps, not green results.

- P3 position candidates must reproduce the independent P1 LocalPlayer position when available. Reject the OTClient `0xffff` coordinate sentinel and keep P1 as the runtime viewport anchor so a bad P3 offset cannot hide valid creatures.
- Treat creature ids as lifecycle-scoped. Discard them on `creatureDisappear`;
  never retarget another same-name creature silently. Resolve a fresh id from an
  exact, unambiguous position when a test must survive target replacement.
- MSVC shared_ptr strong uses follow the native-width control-block vptr; balance
  by-value calls at `_Rep+sizeof(void*)`. Returning without an exception is not
  sufficient: validate the action's observable client state before `ok:true`.
- Recover x64 CreaturePtr action arity from call sites. An attack method that
  consumes `R8B` may use it as a local-only/suppress-protocol flag. Follow the
  body branches: an empty CreaturePtr can encode cancellation while the boolean
  must remain false to reach the server. Do not reuse that arity for `follow`.
- Mark attack/cancel green only after the target chases or takes damage and the
  cancel stops server-side combat, not from local selection state alone.
- Inventory hint slots use the OTClient enum: head, necklace, backpack, armor,
  right hand, left hand, legs, feet, ring, ammo (1–10). Verify the UI slot; a
  correct item id paired with the wrong slot can persist a rotated array anchor.
