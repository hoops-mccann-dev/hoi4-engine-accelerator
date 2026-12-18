# Correctness criteria

Written on 2026-12-18, before any measured run. A run that changes them says so and why in its report.

## Method

- One target is one game setup: one game build, plain or with one mod. Every run uses the same start, the same settings (`save_as_binary=no`, monthly autosave, the same DLC set, the same user folder), and nobody touches the game after the clock starts. The player country stays idle, so no input differs.
- Four runs per target, in this order: `off-a`, `off-b`, `on-a`, `on-b`. "Off" means the accelerator files are absent from the game folder, not merely disabled. "On" uses the pinned binary with `body_contract_mode=2`, `log_bench=1` and the frame governor off.
- 365 game days at speed 5. The checkpoints are the monthly autosaves, 12 per run, copied out as soon as each is complete (it ends with its checksum line and its braces balance). A live save is never memory-mapped, because a mapped file blocks the game's next write.
- Wall time per game year is measured from the arrival times of the checkpoints, first to last, scaled to 365 days.

## Criteria

| Id | Name | Pass when | If it fails |
|---|---|---|---|
| C0 | The method is deterministic | `off-a` and `off-b` give identical normalized saves at every checkpoint | No equality claim is possible. Acceleration stays out of fair campaigns, balancing and published results. Speed and stability may still be reported, labelled "equality not testable" |
| C1 | The accelerator changes no game state | C0 passed, `on-a` equals `off-a` and `on-b` equals `on-a` at every checkpoint | Bisect by switch group to name the group that changes the state. That group stays off, and the whole check runs again |
| C2 | Stable | Every run reaches day 365. No crash dump appears. No error type in `error.log` appears in an on run and in neither off run. The accelerator log shows no hook that failed to install | Report the crash or the new error. No acceleration on that target |
| C3 | Worth it | The median wall time per game year of the on runs is at most 1 / 1.2 of the median of the off runs | Record the measured factor. Not chosen automatically for that target |
| C4 | Matches this game build | The accelerator log names the build that ran. Its key equals the installed game's. Every subsystem that went to sleep is listed | A subsystem asleep on this build is recorded, and its speed is not claimed |

A target is verified only when C0, C1, C2 and C4 pass. Only then does its build key and binary hash enter the build table that the refusal check reads. C3 decides only whether the tools choose acceleration automatically.

## Normalization

Nothing is ignored by default. A top-level key may be ignored only when C0 shows it differing between the two off runs and the key is metadata, not game state (for example a wall-clock stamp or a session id). A state block (countries, states, provinces, units, characters, the random seed) is never ignored. Every ignored key is listed in the report with its evidence.

Saves are compared as plain text, block by block, by SHA-256 of each top-level block, with the first differing lines shown for each differing block.
