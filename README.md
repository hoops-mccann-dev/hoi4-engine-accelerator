<p align="center">
  <img src="https://raw.githubusercontent.com/hoopsmc/hoi4-engine-accelerator/main/docs/images/logo.png" width="96" height="96" alt="HOI4 Engine Accelerator">
</p>

<h1 align="center">HOI4 Engine Accelerator</h1>

<p align="center">
  Aims to make <em>Hearts of Iron IV</em> simulate faster for testing mods and long campaigns, on Windows, macOS and Linux.
</p>

<p align="center">
  <a href="https://hoi4factory.app"><img alt="Website" src="https://img.shields.io/badge/Website-hoi4factory.app-1f6feb"></a>
  <a href="https://github.com/hoopsmc/hoi4-engine-accelerator#readme"><img alt="Status" src="https://img.shields.io/badge/Status-in%20testing%2C%20no%20release%20yet-d29922"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/hoopsmc/hoi4-engine-accelerator"></a>
  <a href="https://discord.gg/rAXesGcT2t"><img alt="Discord" src="https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white"></a>
  <a href="https://www.youtube.com/@ChaosRedux"><img alt="YouTube" src="https://img.shields.io/badge/YouTube-Chaos%20Redux-ff0000?logo=youtube&logoColor=white"></a>
  <a href="https://ko-fi.com/hoopsmccann"><img alt="Ko-fi" src="https://img.shields.io/badge/Ko--fi-Support%20the%20Project-ff5e5b?logo=kofi&logoColor=white"></a>
  <a href="https://github.com/hoopsmc/hoi4-engine-accelerator/issues"><img alt="Issues" src="https://img.shields.io/badge/Bugs%20%26%20Ideas-Issues-24292f?logo=github&logoColor=white"></a>
</p>

<p align="center">
  <a href="#what-it-is-for">What it is for</a> ·
  <a href="docs/DIRECTION.md">Direction</a> ·
  <a href="ARCHITECTURE.md">Architecture</a> ·
  <a href="docs/CHANGES.md">Changes in the game</a> ·
  <a href="docs/PROFILES.md">Profiles</a> ·
  <a href="docs/CORRECTNESS-CRITERIA.md">Correctness</a>
</p>

> [!IMPORTANT]
> **In testing. No release yet.** There is nothing to download, and the project's own code is not in this repository yet.

## What it is for

This is what the project is built to do.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Faster test runs</h3>
      Autonomous play, mod testing, balancing, regression tests and long campaign simulation, where waiting for game days is the slow part.
    </td>
    <td width="50%" valign="top">
      <h3>One project, three systems</h3>
      Windows, macOS and Linux, used by HOI4 Live Tools, the Agentic HOI4 Modding kit and HOI4 Agentic Setup as a separate, optional component.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Correct before fast</h3>
      Campaigns and published results stay unaccelerated until equal saves are shown for that game build. <a href="docs/CORRECTNESS-CRITERIA.md">Criteria</a>.
    </td>
    <td width="50%" valign="top">
      <h3>A switch for every part</h3>
      Each optimization is a module of its own, so a changed result can be traced to one module and that module turned off.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Per game build</h3>
      A game build that is not verified runs the plain game, and the reason is recorded.
    </td>
    <td width="50%" valign="top">
      <h3>Built on existing work</h3>
      The Windows side starts from <a href="https://github.com/nsYW/HOI4-Perf-Accelerator">HOI4-Perf-Accelerator</a> and its SDKs, the macOS side from a fork of it.
    </td>
  </tr>
</table>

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

## Documents

- [Direction and milestones](docs/DIRECTION.md)
- [Architecture](ARCHITECTURE.md)
- [What the upstream plugin changes in the game](docs/CHANGES.md)
- [Profiles](docs/PROFILES.md): the safe profile for agents and the fast profile for throwaway runs
- [Correctness criteria](docs/CORRECTNESS-CRITERIA.md)
- [Release format](docs/RELEASE-FORMAT.md): what Setup installs and where Live Tools finds it
- [Contributing](CONTRIBUTING.md) and [security](SECURITY.md)

## Part of the Agentic HOI4 Modding workflow

Downloads and docs for all HOI4 Factory tools are on [hoi4factory.app](https://hoi4factory.app) ([docs.hoi4factory.app](https://docs.hoi4factory.app)).

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/hoopsmc/HOI4-Mod-Setup">HOI4 Agentic Setup</a></h3>
      The desktop app that prepares your mod for a coding agent and installs the tools.
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/hoopsmc/Agentic-HOI4-Modding">Agentic HOI4 Modding</a></h3>
      Skills, specialist agents and an offline wiki for building mods with a coding agent.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/hoopsmc/hoi4-agent-tools">HOI4 Agent Tools</a></h3>
      Builds and previews focus trees, events, interfaces and maps, and checks script.
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/hoopsmc/HOI4-Live-Tools">HOI4 Live Tools</a></h3>
      Lets your agent test the mod in the running game.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/hoopsmc/hoi4-script-extender">HOI4 Script Extender</a></h3>
      New things for mod script: react to battles, close borders and change the ground.
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/hoopsmc/hoi4-blender-tools">HOI4 Blender Tools</a></h3>
      Open, edit, check and export the game's models and animations in Blender.
    </td>
  </tr>
</table>

## License

[MIT](LICENSE). See [NOTICE](NOTICE). Hearts of Iron IV is a trademark of Paradox Interactive AB. This is an independent project, not affiliated with or endorsed by Paradox Interactive.
