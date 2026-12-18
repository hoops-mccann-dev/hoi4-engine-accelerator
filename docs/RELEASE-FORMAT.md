# Release format

HOI4 Agentic Setup installs a release only when it has this form.

1. A tag `vX.Y.Z` (three numeric parts) and a GitHub release that is not a draft. A pre-release is accepted.
2. An asset `hoi4-engine-accelerator-X.Y.Z-windows-x64.zip`. Its files sit at the root of the zip: no top folder, no absolute paths, no `..` and no links. It holds the proxy `version.dll`, the plugin files, `LICENSE`, `NOTICE` and `accelerator.json`.
3. `accelerator.json`:

   ```json
   {"name":"hoi4-engine-accelerator","version":"X.Y.Z","platform":"windows-x64",
    "commit":"<40 hex>","game_builds":["1.20.3.0"],
    "files":[{"path":"version.dll","sha256":"<64 hex>"}]}
   ```

   The `files` list covers every file in the zip except `accelerator.json` itself.
4. An asset `SHA256SUMS` in the `sha256sum` format: one line per release asset, `<64 hex>  <asset name>`.
5. Assets for other systems use the same name with `-linux-x64` or `-macos-arm64`.

## What Setup does with it

Setup pins the version and the zip's SHA-256 in its catalogue, checks both, and checks every file against `accelerator.json`. It runs nothing from the zip. It extracts the zip into `%LOCALAPPDATA%\hoi4-engine-accelerator\X.Y.Z\` and writes `%LOCALAPPDATA%\hoi4-engine-accelerator\current.json`:

```json
{"version":"X.Y.Z","path":"<that folder>"}
```

Setup never touches the game folder. Removing the component deletes that folder only.

## What HOI4 Live Tools does with it

Live Tools finds the installed accelerator by reading `current.json`, then checks the files against `accelerator.json` and the game build against `game_builds` and the build table. It copies the files into the game folder for one session and removes them afterwards ([architecture](../ARCHITECTURE.md)). With no `current.json`, or a failed check, it runs the plain game.
