# Architecture

## Parts

1. **Engine modules.** Each optimization is a module with its own switch. On Windows the modules are the upstream plugin's subsystems, each with its own ini switch, which fail closed when their hook sites are not found. Later modules for Linux and macOS follow the same rule.
2. **Build table.** One list of verified pairs: a game build key (the PE timestamp and image size of `hoi4.exe`, or the platform's equivalent) and the SHA-256 of the accelerator binary. A pair enters the list only when criteria C0, C1, C2 and C4 pass on it ([criteria](docs/CORRECTNESS-CRITERIA.md)). An unlisted pair runs the plain game.
3. **Engine knowledge.** Function fingerprints, with jump and call targets masked, plus struct offsets per game build. They are shared with HOI4 Live Tools, so a new game build is mapped once for both.
4. **Module classes and modes.** Every module declares one class:
   - `timing`: it changes only timing, input and output, or drawing, never game state.
   - `order-preserving`: it changes how game state is computed, and is shown to give the same results in the same order, so synchronization holds.
   - `can-change-results`: it can change game state or the random number stream.

   A mode is a set of classes. Singleplayer mode allows all three for maximum speed. Multiplayer-compatible mode allows `timing` and `order-preserving` only. A module enters `order-preserving` only on evidence (criteria C0 and C1 on its own), and until then it counts as `can-change-results`. If no module reaches `order-preserving`, multiplayer-compatible mode is `timing` alone, or is dropped with its evidence. Singleplayer mode never loses speed for its sake. The same sets give the tools' profiles: a fair campaign allows `timing` only, and the safe testing profile allows `timing` and `order-preserving` ([profiles](docs/PROFILES.md)).
5. **Profiler.** The Windows plugin's own stopwatch and the per-read timings of the Live Tools in-game module on macOS measure where a game day spends its time. New modules are chosen by measured share of a game day, not by guess.
6. **Reverse-engineering notes.** Decompiled functions, signatures and struct layouts found by our own work on the HOI4 executable and the Clausewitz engine, kept per game build beside the upstream projects' findings and the Live Tools offset maps.

## Language

The project is built in Rust. Our own code is Rust. HOI4 Live Tools' native module is Rust already, so engine knowledge and its types are shared with it as a crate. The upstream C++ is adopted, not retyped for its own sake. For the first Windows release it is used as it is, behind a C interface. A module is ported to Rust when we change or extend it.

| Part | Language |
|---|---|
| Loader (the proxy that starts the accelerator inside the game) | Rust, our own. The upstream `version.dll` proxy is used as it is until ours replaces it |
| Module registry with classes, switches and modes | Rust, our own |
| Build table, signature and fingerprint tables per game build | Rust, our own, in the crate shared with Live Tools |
| Profiler | Rust, our own. It reads the upstream stopwatch through the C interface until the timed modules are ported |
| New optimizations from our reverse engineering | Rust, our own |
| Signature engine, hook pool and memory slabs (`sig_engine`, `engine_core`) | Adopted C++ behind the C interface. Ported when the Rust tables replace its pattern lists |
| Start-up loading, file and shader caches, save spool, compression bridge, allocator (`[loading]`, `[saving]`, `[compression]`, `[memory]`) | Adopted C++ behind the C interface |
| Thread pool and ParallelFor (`[threadpool]`) | Adopted C++ behind the C interface |
| Frame governor, render sort and culling | Adopted C++ behind the C interface |
| Exact-math rewrites, heap and pathfinding rewrites, caches of game state, reimplemented game functions, script JIT, peace and collapse batching (`[sim_accel]` and related) | Adopted C++ behind the C interface. Each is ported to Rust when its signatures are updated for a new game build or it is changed or extended |
| macOS modules | Rust, built in the Live Tools in-game module. Shim code is adopted where it fits |
| Linux | Under Proton, the Windows build as it is. A native library later is Rust |

## How the tools use it

- **Optional everywhere.** Every tool works fully without the accelerator. No HOI4 Live Tools function depends on it. A missing, unverified or failing accelerator means the plain game, never a lost feature.
- **HOI4 Live Tools** owns the setting `acceleration` = `off`, `testing` or `all`, default `testing`. `all` is refused in a fair campaign. A fair campaign also refuses to start while accelerator files are present in the game folder, so a crashed session cannot leave a later fair campaign accelerated.
- **Placement is per session.** The accelerator package lives in a folder the tools manage. For one session its files are copied into the game folder with a hash-checked backup, and removed after the game exits. The plugin's own logs are kept as session evidence.
- **Every record says whether a run was accelerated.** A comparison of an accelerated run with a plain one is refused unless the pair is verified.
- **The kit** chooses `testing` for long runs (soak, balancing and regression runs). Smoke and crash tests run plain.
- **Setup** detects the system and offers the fitting installation as an optional component. It fetches the official release at a pinned version and SHA-256 and shows the licence and the source link.

## Rules, each with a test

- Crash and smoke tests run plain. The upstream plugin has a shield in the game's GUI cleanup that turns a crash into no crash, so a crash test with it on can pass where the plain game crashes.
- The frame governor is off whenever Live Tools reads the screen. It drops an unfocused window to about 3 frames per second.
- `body_contract_mode=2` is always set. Mode 1 notices only moved struct offsets, while mode 2 also compares the instruction stream of each replaced function, so a changed function on a new build is put to sleep.
- Saves are compared as plain text. The plugin's zlib replacement compresses to different bytes than the game's zlib, and its save spool writes the file later, so a reader waits for the final file.
- An unverified game build or binary falls back to the plain game, and the reason is recorded.

## Licence boundary

The project is MIT. Code from HOI4-Perf-Accelerator, its SDKs and the macOS shim, a fork of that project, is copied and adapted where that is the shortest way ([NOTICE](NOTICE)). HOI4 Live Tools, the kit and Setup install and start the accelerator as a separate program and do not link it, so it stays optional.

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
