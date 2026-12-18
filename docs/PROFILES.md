# Profiles

Both profiles are full copies of the upstream v1.2.2 `hoi4_perf_accel.ini`, with Windows line endings kept, so they can be placed beside the plugin as they are.

## Fast profile (`profiles/fast.ini`)

For throwaway runs whose results are neither compared nor published. It is the upstream default with six switches changed. `log_bench=1`, which writes the per-day timing file and summary, is already on upstream.

| Switch | Value | Why |
|---|---|---|
| `body_contract_mode` | 2 | A replaced function whose instruction stream changed on a new game build goes to sleep, not only one whose struct offsets moved |
| `fg_speed5_decouple` | 0 | Frame governor off, so tools can read the screen |
| `startup_skip_vsync` | 0 | Same reason |
| `bg_render_interval_ms` | 16 | An unfocused window keeps drawing at about 60 frames per second instead of about 3 |
| `startup_prefetch` | 0 | Keeps start-up file access plain while the attach is being checked |
| `shader_disk_cache` | 0 | Same reason |

## Safe profile (`profiles/safe.ini`)

The default for agents. It is the fast profile with all 60 `[sim_accel]` switches at 0 and the `[threadpool]` tuning off, so it keeps only the groups that are safe by construction (see [the change table](CHANGES.md)): loading, saving, compression, the allocator, drawing and the signature engine.

Open point: the ini shows no switch of its own for the ParallelFor replacement, the flag index or the supply cache. Whether the safe profile really turns those off is checked by rereading the source before the profile is called safe in any tool.

## Use

- Smoke and crash tests: no profile. They run the plain game.
- Fair campaigns and any compared or published result: no profile, until the build is verified by the [criteria](CORRECTNESS-CRITERIA.md).
- Long test runs (soak, balancing, regression): the safe profile.
- Throwaway runs: the fast profile.
- Add `auto_exit_hours=N` for an unattended run of N simulated hours.
