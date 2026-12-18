# Architecture

## Parts

1. **Engine modules.** Each optimization is a module with its own switch. On Windows the modules are the upstream plugin's subsystems, each with its own ini switch, which fail closed when their hook sites are not found. Later modules for Linux and macOS follow the same rule.
2. **Build table.** One list of verified pairs: a game build key (the PE timestamp and image size of `hoi4.exe`, or the platform's equivalent) and the SHA-256 of the accelerator binary. A pair enters the list only when criteria C0, C1, C2 and C4 pass on it ([criteria](docs/CORRECTNESS-CRITERIA.md)). An unlisted pair runs the plain game.
3. **Engine knowledge.** Function fingerprints, with jump and call targets masked, plus struct offsets per game build. They are shared with HOI4 Live Tools, so a new game build is mapped once for both.
4. **Profiles.** The safe profile turns off every module that can change game state and is the default for agents. The fast profile is for throwaway runs ([profiles](docs/PROFILES.md)).

## How the tools use it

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

The project is GPL-3.0 because it builds on GPL-3.0 SDKs. HOI4 Live Tools, the kit and Setup keep their own licences: they install and start the accelerator as a separate program and do not link it.
