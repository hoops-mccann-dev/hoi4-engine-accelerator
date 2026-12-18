# HOI4 Engine Accelerator

HOI4 Engine Accelerator makes Hearts of Iron IV simulate faster for testing: autonomous play, mod testing, balancing, regression tests and long campaign simulation. It aims at one solution for Windows, macOS and Linux, used by HOI4 Live Tools, the HOI4 Agentic kit and HOI4 Agentic Setup as a separate component.

Status: established on 2026-12-18. There is no code of our own yet. The repository pins the upstream Windows sources it builds on and documents what they change, the two profiles we use and the correctness criteria.

## Direction

- **Adopt before writing.** Use existing implementations, engine findings and SDKs wherever their licence allows. Update outdated signatures. Write our own code only where nothing usable exists. A project without a licence gives ideas only.
- **Targets.** Simulation, engine calculations, loading, AI, supply and the other costly operations of the game.
- **Modules with switches.** Each optimization is a module with its own switch, so a result that changes can be traced to one module and that module turned off.
- **Per game build, with a fallback.** Compatibility is decided per game build. A build that is not verified runs the plain game, and the reason is recorded.
- **Correctness first.** Simulation correctness, stability, fair play and multiplayer compatibility are kept. Fair campaigns and compared or published results stay unaccelerated until equal saves are shown for that build ([criteria](docs/CORRECTNESS-CRITERIA.md)).
- **Shared engine knowledge.** Function fingerprints (with jump targets masked) and struct offsets are shared with HOI4 Live Tools, so both find the same engine functions on a new game build.
- **Installed and used by the tools.** Setup detects the system and offers the fitting installation. Agents use acceleration automatically where it is verified and helps.

## Upstream

The Windows work builds on [HOI4-Perf-Accelerator](https://github.com/nsYW/HOI4-Perf-Accelerator) by nsYW and its four SDKs. They are referenced as Git submodules at pinned commits under `upstream/`, not copied:

| Submodule | Commit | Licence |
|---|---|---|
| `upstream/HOI4-Perf-Accelerator` | `456142f` (tag v1.2.2) | MIT (the HOI4 layer) |
| `upstream/algo_core` | `c71b0f9` | GPL-3.0 |
| `upstream/sig_engine` | `01cf3bf` | GPL-3.0 |
| `upstream/engine_core` | `83490fd` | GPL-3.0 |
| `upstream/clausewitz_kit` | `23a48fd` | GPL-3.0 |

The upstream plugin links the GPL-3.0 SDKs statically, so the built plugin is GPL-3.0 as a whole. This project is published under GPL-3.0 for the same reason, which lets it adopt that code directly. The tools that use it load it as a separate component.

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

An existing macOS approach has no licence, so it gives ideas only. It targets game 1.17 and matches 4 of its 21 places on 1.20.3. macOS work therefore starts from the Live Tools in-game module rather than from that code.

## Documents

- [Architecture](ARCHITECTURE.md)
- [What the upstream plugin changes in the game](docs/CHANGES.md)
- [Profiles](docs/PROFILES.md): the safe profile for agents and the fast profile for throwaway runs
- [Correctness criteria](docs/CORRECTNESS-CRITERIA.md)

## Licence

GPL-3.0. See [LICENSE](LICENSE). The upstream HOI4 layer is MIT and keeps its notice in its own repository.
