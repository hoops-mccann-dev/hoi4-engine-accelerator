# HOI4 Engine Accelerator

Website: [hoi4factory.app](https://hoi4factory.app) · Docs: [docs.hoi4factory.app](https://docs.hoi4factory.app)

HOI4 Engine Accelerator makes Hearts of Iron IV simulate faster for testing: autonomous play, mod testing, balancing, regression tests and long campaign simulation. It aims at one solution for Windows, macOS and Linux, used by HOI4 Live Tools, the HOI4 Agentic kit and HOI4 Agentic Setup as a separate component.

Status: established on 2026-12-18. There is no code of our own yet. The repository pins the upstream Windows sources it builds on and documents what they change, the two profiles we use and the correctness criteria.

## Direction

- **Adopt before writing.** Copy and adapt code from both upstream projects wherever that is the shortest way, and use other existing implementations, engine findings and SDKs wherever their licence allows. Update outdated signatures. Write our own code only where nothing usable exists.
- **Built in Rust.** Our own code is Rust: the loader, the module registry with its classes and switches, the per-build signature and fingerprint tables, the profiler and new optimizations from our reverse engineering. Engine knowledge and its types are shared with the Rust native module of HOI4 Live Tools as a crate. The upstream C++ is adopted, not retyped for its own sake: the first Windows release uses it as it is behind a C interface, and a module is ported to Rust when we change or extend it ([architecture](ARCHITECTURE.md#language)).
- **Our own reverse engineering.** Extensive reverse engineering of the HOI4 executable and the Clausewitz engine, going beyond what the existing accelerator projects found, to identify further optimizations. It builds on what exists: reverse-engineering tools, decompiled functions, the signatures and SDKs of both upstream projects, and the engine knowledge HOI4 Live Tools holds on Windows and macOS (its offset maps, its fingerprint method and its in-game module).
- **Profile first, then targets.** Where a game day spends its time is measured before anything is optimized: the Windows plugin's own stopwatch and the per-read timings of the Live Tools in-game module on macOS. The first reverse-engineering targets are the hot spots the upstream projects do not cover on game 1.20.3, ranked by their measured share of a game day.
- **Targets.** Simulation, engine calculations, loading, AI, supply and the other costly operations of the game.
- **Two modes.** Singleplayer mode gives maximum acceleration. Multiplayer-compatible mode uses only the optimizations shown to keep synchronization and simulation results. If multiplayer acceleration proves impractical, the project says so with the evidence and drops it. Singleplayer speed is never reduced, and no complexity is added only for multiplayer.
- **Modules with switches.** Each optimization is a module with its own switch, so a result that changes can be traced to one module and that module turned off.
- **Per game build, with a fallback.** Compatibility is decided per game build. A build that is not verified runs the plain game, and the reason is recorded.
- **Correctness first.** Simulation correctness, stability, fair play and multiplayer compatibility are kept. Fair campaigns and compared or published results stay unaccelerated until equal saves are shown for that build ([criteria](docs/CORRECTNESS-CRITERIA.md)).
- **Shared engine knowledge.** Function fingerprints (with jump targets masked) and struct offsets are shared with HOI4 Live Tools, so both find the same engine functions on a new game build.
- **Installed and used by the tools, never required.** The goal is a comprehensive engine accelerator for Windows, macOS and Linux, closely integrated with HOI4 Live Tools, HOI4 Agent Tools, the HOI4 Agentic kit and HOI4 Agentic Setup. Setup detects the system and offers the fitting installation. Agents use acceleration automatically where it is verified and helps. It stays optional everywhere: Live Tools keeps working fully without it, and no Live Tools function depends on it.

## Upstream

This project builds on two upstream projects:

- [HOI4-Perf-Accelerator](https://github.com/nsYW/HOI4-Perf-Accelerator), the Windows plugin, and its four SDKs: [algo_core](https://github.com/nsYW/algo_core), [sig_engine](https://github.com/nsYW/sig_engine), [engine_core](https://github.com/nsYW/engine_core) and [clausewitz_kit](https://github.com/nsYW/clausewitz_kit).
- The macOS shim, a fork of HOI4-Perf-Accelerator.

The Windows sources are referenced as Git submodules at pinned commits under `upstream/`:

| Submodule | Commit |
|---|---|
| `upstream/HOI4-Perf-Accelerator` | `456142f` (tag v1.2.2) |
| `upstream/algo_core` | `c71b0f9` |
| `upstream/sig_engine` | `01cf3bf` |
| `upstream/engine_core` | `83490fd` |
| `upstream/clausewitz_kit` | `23a48fd` |

Fetch the sources with `git submodule update --init`. The SDKs are submodules of the upstream repository as well, so `upstream/HOI4-Perf-Accelerator` needs no recursive update.

## Game licence

The accelerator changes the code of the running game in memory. Hearts of Iron IV is used under the Paradox end user licence agreement. Whether that agreement permits such a plugin has not been assessed by this project. Each user decides whether to use it.

## Milestones

Dates are targets.

| Milestone | Scope | Target |
|---|---|---|
| M1 Windows | The upstream plugin as it is, on game 1.20.3.0: one attach run that shows which subsystems resolve on this build, then updated signatures where they fail | Attach run 2026-12-18. Signatures by 2026-12-23 |
| M2 One setting in Live Tools | One setting shared by Windows and macOS: `acceleration` = `off`, `testing` or `all`, default `testing`. `all` is refused in a fair campaign. Placement, removal and the refusal check follow [the architecture](ARCHITECTURE.md) | 2026-12-23 |
| M3 Kit and Setup | The kit chooses acceleration automatically for long test runs. Setup offers it as an optional component in its first release after 1.0.0 | With that Setup release |
| M4 Linux | See [Linux](#linux). The first step runs the upstream plugin under Proton | Decision by 2026-12-28 |
| M5 macOS | Built inside the Live Tools in-game module on macOS, starting from that module's runtime work, where the measured cost lies in its own reads and orders | Planned in January 2027 |

### Linux

The upstream plugin is a Windows x64 DLL. It is loaded through a `version.dll` proxy and finds about 300 hook sites by byte patterns in the Windows `hoi4.exe`. The native Linux game is a different binary from a different compiler, so none of those patterns, call graphs or calling conventions carry over, and a native preload library would mean finding every site again. Under Proton the Windows `hoi4.exe` runs, and the same DLL loads with a DLL override (`WINEDLLOVERRIDES="version=n,b"`). Upstream names Proton as its Linux route, and reports that its custom allocator crashed under Wine (switch `mimalloc_slab=0`). So Proton is the shorter way. A native library comes only after that, for the operations Proton cannot reach.

### macOS

The macOS shim is a fork of the Windows project, so its code may be adopted as well. It targets game 1.17 and matches 4 of its 21 places on 1.20.3, so its signatures need updating before it helps. macOS work starts from the Live Tools in-game module and adopts the shim's code where it fits.

## Documents

- [Architecture](ARCHITECTURE.md)
- [What the upstream plugin changes in the game](docs/CHANGES.md)
- [Profiles](docs/PROFILES.md): the safe profile for agents and the fast profile for throwaway runs
- [Correctness criteria](docs/CORRECTNESS-CRITERIA.md)
- [Release format](docs/RELEASE-FORMAT.md): what Setup installs and where Live Tools finds it

## Licence

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
