# What the upstream plugin changes in the game

Source: HOI4-Perf-Accelerator at `456142f` (v1.2.2). Read from its README catalogue (17 groups), `config/hoi4_perf_accel.ini` (about 90 switches) and spot reads of `hoi4_frame_gov.cpp`, `hoi4_unit_ai_accel.cpp` and `plugin_main.cpp` on 2026-12-18. Upstream targets game 1.20.1 and 1.20.2.1. Game 1.20.3.0 is not named. Every hook site is found at start-up by byte patterns and call graphs, each subsystem fails closed, and the found addresses are cached per PE timestamp.

"Safe by construction" means a group cannot change game state, only timing, input and output, or drawing, provided the plain game is deterministic under its own scheduler. Criterion C0 tests that.

| Group (ini section or switches) | Where it hooks | Can it change results? | What breaks on a game update | Safe by construction |
|---|---|---|---|---|
| Start-up file caches, prefetch, shader and texture caches, PhysFS buffer, buffered logger (`[loading]`) | Import table: file APIs, D3DCompile, PhysFS | No game state. Detached at the first hourly tick. A negative cache could hide a file created during loading (assumption: harmless for tests) | Little, mostly API hooks | Yes |
| Async save spool (`[saving]`) | PhysFS writes of saves | No game state, but the save appears on disk later. A reader that opens a save at once can read an old or partial file | PhysFS function patterns | Yes, if the reader waits for the final rename |
| zlib-ng bridge, MurmurHash, MD5 (`[compression]`, `hash_and_mp_accel`) | zlib and hash functions | No game state. Compressed bytes can differ from the game's zlib, so compare plain-text saves, never compressed bytes | Function patterns | Yes |
| mimalloc allocator (`[memory]`) | Four CRT heap imports plus an ntdll shield | Only if the game orders anything by pointer address. Address layout already varies between runs, so a deterministic game cannot (assumption) | Import table only. Crashes under Wine were reported upstream, switch `mimalloc_slab=0` | Yes (assumption) |
| Thread pool: worker caps, core pinning, spin and wake fixes, LPT ParallelFor on 15 barriers (`[threadpool]`, `lpt_static_shadow_steal`) | CTaskManager, CTask::Wait, 15 ParallelFor sites | Changes which worker runs which chunk. Safe only if the game's parallel passes are order independent, which multiplayer lockstep suggests (assumption) | 15 barrier sites and their lambda ABI | Only once criteria C0 and C1 pass |
| Frame governor, VSync skip, ScriptedGUI throttle, background 3 frames per second (`[frame_governor]`) | Present, map update, CScriptedWindowManager::Update | No game state. The screen updates less often, and an unfocused window drops to about 3 frames per second, which breaks tools that read the screen. Whether AI scripted-GUI choices run inside the throttled update is not proven (assumption: no) | Map and GUI update functions | Yes for headless runs. Off whenever a tool reads the screen (`fg_speed5_decouple=0`, `startup_skip_vsync=0`, `bg_render_interval_ms=16`) |
| Render sort and frustum culling (`parallel_render_sort`, `frustum_cull_simd`) | MapGraph, SortRenderKeys16 | Drawing only | Patterns | Yes |
| Multiplayer file transfer (`[mp_transfer]`) | CSendFileTransfer | Single player is not touched | Patterns | Yes |
| Exact-math rewrites: fixed-point square root memo, Gauss closed form, SSE2 scans, memcmp, weather without integer division, distance table | Leaf functions | Only if a rewrite is wrong. Claimed bit exact, tested by upstream unit tests only | Patterns plus fixed offsets | No, verify by results |
| Heap and pathfinding rewrites: Floyd sift, 4-ary indexed heap, A* workspaces, Dijkstra for supply, naval and state paths | Supply and path functions | Yes if ties of equal cost are broken in a different order, because a different heap can pick a different route of equal cost | Patterns plus struct offsets | No |
| Caches of game state: supply cache, naval path memo per hour, flag index, modifier shadow (8,192 ids), trade pre-filter, CanTrade cache, decision category index, localisation table | Supply, flags, modifiers, trade, GUI | Yes when an invalidation misses a write path, for example a script effect that changes a flag or modifier in the middle of a tick | Struct offsets | No |
| Reimplemented game functions: army attrition with its random number step, hourly reinforcement, sub-unit stat sum, tech-sharing count, stubs for naval spotting and task force weather judged dead | Whole functions replaced by hand-written copies that read fixed struct offsets | Yes. A copy that drifts from the game changes results and can shift the random number stream | The highest update risk. Mode 1 of `body_contract_mode` puts a hook to sleep only when its struct offsets move. Mode 2 also compares the instruction stream | No. Use `body_contract_mode=2` always |
| Script JIT: formula and AND/OR/NOR trigger compilation, scripted-trigger flattening, variable map fast paths (`formula_micro_jit`, `bool_trigger_micro_jit`, `varmap_*`, `script_*`) | Formula evaluation, trigger classes, variable maps | Yes if evaluation order, short-circuiting or a variable lookup differs. Depends on the mod, so a large total conversion mod is the real test | Trigger class layouts and vtables | No |
| Peace conference and country collapse batching (`peace_and_area_accel`) | Treaty, occupation and controller changes, wraps scripted events in the game's bundle calls | Yes. Inside a batched event, a trigger that reads areas or theatres sees them before the rebuild | Event execution and theatre functions | No |
| Late-game null shield in the GUI cleanup | GUI cleanup | Turns a crash into no crash, so a crash test with it on can pass where the plain game crashes | Pattern | No. Crash and smoke tests run plain |
| Signature engine, hook pool, W^X slabs, session bus (`[general]`) | Whole process | Not by itself | Upstream says the resolver follows updates. Unverified on 1.20.3.0 | Not applicable |

## Upstream evidence of equal results

Upstream's README reports one 60-day save audit of one mod, on a compressed binary save, with 22 of 34 top-level blocks identical and differences in characters, provinces, states and countries. Without two plain runs to compare, that audit cannot say whether the differences come from the game or from the plugin. Bit-exact results are therefore not shown. Criteria C0 and C1 answer that question.

## Switches useful for testing

- `[general] enabled=0` returns before any hook is installed.
- `auto_exit_hours=N` closes the game after N simulated hours.
- `log_bench=1` writes a per-day timing file and a summary.
- Every group above has its own switch, so a failing equality can be bisected by switch.

## Release binaries

The upstream repository's committed `release/` folder holds the v1.2.1 plugin DLL. The GitHub release v1.2.2 asset holds a different DLL built from v1.2.2. The `version.dll` proxy and the ini are the same in both. Neither binary has a reproducible-build link to the source, so the build table records the SHA-256 of the binary that was verified.

| File (release v1.2.2 asset) | SHA-256 |
|---|---|
| Release zip | `d44e2caa504d105d02e871a5be107b98bc08724308bc96b449ee2a13d2efefef` |
| `plugins/hoi4_perf_accel.dll` | `244a797874447f20a7c9fabae024e2b1af0f3f2cad37e5312ce595604465f409` |
| `version.dll` | `8a450eee6cc76a43848689f18a22abfdfccc53d0bd2f5aa7cfe6e2122e1784f0` |
