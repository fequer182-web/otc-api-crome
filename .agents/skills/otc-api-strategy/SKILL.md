---
name: otc-api-strategy
description: Develop, calibrate, and review otc-api while preserving its injected-DLL, memory-first named-pipe architecture and every green OTClient build, including KarmaOT_GL. Use for C++, injector, pipe contracts, readers, actions, scans, calibration profiles, new executables such as DeusOT, builds, or live validation; do not use for the separate player app.
---

# OTC API strategy

Keep this repository a stable API adapter between OTClient and a separate player application.

## Mandatory repository rules

Before planning or changing this repository, read the complete canonical Cursor skill at [`../../../.cursor/skills/otc-api-strategy/SKILL.md`](../../../.cursor/skills/otc-api-strategy/SKILL.md). Its prohibitions, compatibility policy, calibration invariants, build discipline, and definition of done are mandatory in Codex too.

When work touches a new executable, a failed scan/refine, LocalPlayer, inventory, or DeusOT, also read the complete evidence log at [`../../../.cursor/skills/otc-api-strategy/reference.md`](../../../.cursor/skills/otc-api-strategy/reference.md). Treat historical observations as evidence, not as server-specific constants.

Use the complete operational runbook in [`../../../configs/calibrations/README.md`](../../../configs/calibrations/README.md#fluxo-completo-para-um-exe-novo). It defines phase order, success gates, profile precedence, Windows privilege requirements, restart validation, Monitor handoff, and the current DeusOT support matrix.

The `.cursor` skill is the maintained source of project policy. This Codex skill adds navigation and execution guidance; if details differ, follow the stricter compatibility-preserving rule and reconcile the files as part of an intentional documentation update.

## Establish current truth

Before planning or editing, read:

- [`../../../PLAN.md`](../../../PLAN.md) for project status and feature scope.
- [`../../../docs/API.md`](../../../docs/API.md) for the public JSON-lines contract.
- [`../../../configs/calibrations/README.md`](../../../configs/calibrations/README.md) when work touches memory layout, scanning, readers, actions, ABI, or a new executable.

Treat P0-P5 as a closed, green baseline. Do not invent a new phase or backlog.

## Gate the request

A product feature belongs here only if it delivers either:

- a new field/event/state through `\\.\pipe\OTCApi`; or
- an action that the live client actually obeys.

Supporting documentation, build work, tests, and calibration are valid when they serve that delivery. UI, scripts, healer, targeting, looter, cavebot, and other player-product behavior belong in the separate app repository.

Stop or redirect work that would:

- read the world from network traffic;
- hook Winsock, handle XTEA, or encode/decode Tibia opcodes;
- copy, port, or merge code from `new-poc`, POC2, or `tibia-henrique-poc`;
- expose offsets or RVAs through the public pipe;
- add C++ branches for a server name, executable name, or `buildId`.

Implement this repository's code from scratch.

## Preserve compatibility

Existing green builds, especially KarmaOT_GL, are regression baselines.

- Put layout differences in a new `configs/calibrations/{buildId}.json` profile. A profile identifies the PE build on disk, not a server or character.
- Prefer additive fallback paths. The existing successful path must run first and keep winning when it matches.
- Do not globally loosen validation or retune scan scores/windows to make a new executable pass.
- Before changing a scan/read/action path, study logs and layout evidence rather than patching the first hypothesis.
- After changing scan/read/action C++, re-inject a green KarmaOT_GL build and verify its affected fields/actions live. Do not claim completion without this live regression check.
- Track support per surface. Read-ready does not imply every action ABI is green. Leave unresolved RVAs at zero and fail closed; record an unavailable green client as a validation gap rather than a successful regression.

For implementation landmarks and fragile ABI facts, read [`references/architecture.md`](references/architecture.md).

## Implement one feature

1. Define the new public request/response or event in `docs/API.md` before implementation.
2. For reads, anchor on one client object and keep relative layout data in the build profile. Restore by pointer chain first; use heap scanning only as fallback.
3. For actions, use window input or invoke a client function on the UI thread so the client performs and sends the action.
4. Update command routing, runtime implementation, profile serialization/calibration, and focused tools/tests only as required by that contract.
5. Verify the observable outcome: the field appears on the pipe or the character/client obeys the action. Parsing/building data alone is not completion.
6. Re-run focused automated checks plus the required live checks for affected green builds.

For a new executable, execute this calibration sequence: P1 exact hints with `chainSteps>0`; P1 refine for position/states/inventory; P2 open/update/close; P3 appear/update/disappear; safe P4 actions and map-anchor resolution; P5 plus one-SQM movement; process restart without hints; promote `{buildId}.json`; rebuild; then connect the Monitor. The pipe supports one client, so calibrator and Monitor run separately.

Pointer ownership is profile/ABI data. Preserve the established 8-byte shared-pointer path before additive 4-byte raw/intrusive fallbacks. Do not call a non-null raw `attack`/`follow` target directly from WndProc: the current implementation intentionally fails closed until a dispatcher-backed route is live-validated.

P3 has no implicit HP hint. Pass `--hpperc` only for the exact visible value. Preserve Win32 position discovery before x64 mirror checks; an exact target HP may skip a mismatched LocalPlayer field only as a fallback after the stronger mirrored check fails.

Re-running full P1 for the same buildId must keep previously calibrated position, states, inventory, containers, creatures, actions, and map while replacing the P1 chain/stat layout. Never preserve those surfaces across buildIds.

For P2 chain failures with duplicate container names, verify membership in the open
collection; Lua can retain closed objects with readable items. See the canonical
P2 rule and runbook before changing discovery. Preserve successful legacy discovery
and the runtime handling of empty or closed windows.

Use this compact preflight when evaluating a feature:

```text
Delivery: pipe field/event/state | client-obeyed action | neither (stop)
Wire/XTEA/opcode work: no
Copied from old POC: no
Belongs in player app: no
Contract documented first: yes
Breaks a green buildId: no
C++ branch on server/exe/buildId: no
```

## Build discipline

This is a Windows C++20 CMake project. Build internally in `build/` (Win32) or
`build-x64/` (x64). Final DLLs and injectors are published together in `dist/`
with `-Win32`/`-x64` suffixes. Never create `ReleaseNew*` output folders.

Injector, DLL, and target process must have the same architecture. Add x64
discovery after the established profile-first path: a native x64 pointer is 8
bytes, while an MSVC x64 `shared_ptr` value is two pointers (16 bytes). Preserve
the existing Win32 8/4-byte discovery order and validations. Store the observed
width in the new build profile; process architecture alone never selects pointer
ownership or ABI.

For the normal Win32 build:

```powershell
cmake --build build --config Release --target OTCApi OTCInjector
```

If the DLL is locked, identify and terminate the game process that loaded the exact DLL being rebuilt, then rebuild into the same directory. The user explicitly granted standing authorization on 2026-09-07 to do this whenever the loaded DLL blocks a rebuild; do not ask for confirmation again. Before each termination, confirm the current PID and the absolute path of its loaded DLL against the intended build output. Terminate only that confirmed PID, never by executable name or for unrelated processes. Tell the user the client must be restarted and injected again afterward.

Run game, injector, Node calibrator, and Monitor at compatible Windows integrity levels. `OpenProcess` error 5 and pipe `EPERM` usually indicate privilege mismatch. An `already loaded` injector result means the process must be restarted before a newly built DLL can be tested. Runtime calibration writes beside the injected DLL in `calibrations/`; a valid file overrides the exact buildId profile compiled from `configs/calibrations/`. If that file is absent or invalid, the DLL loads its embedded copy. Game-side profiles are ignored. Finish P1-P5 with `tools/embed-calibration.ps1` and distribute the rebuilt DLL without external profiles.
