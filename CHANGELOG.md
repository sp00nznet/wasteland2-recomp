# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[SemVer](https://semver.org/).

## [Unreleased]

## [0.1.0] - 2026-12-04

### Added
- `launcher/launcher.json` and the installer workflow for recomp-launcher:
  an installer artifact on every push to `master`, a release file on a `v*`
  tag.
- Wasteland 2, the Steam Classic build (Unity 4.5.5f1, 32-bit), on netrecomp's
  `wasteland2` branch: 158,278 of 158,289 methods lift and the generated C
  compiles.
- `Setup.cmd` and `tools/setup.py`: checks the prerequisites and asks before
  installing any, finds the game in the Steam library, copies it to
  `game\<version>\`, recompiles it, installs the built `mono.dll` into the copy
  and writes a launcher.
- `tools/versions.json`: the known copies, keyed by the SHA-256 of
  `Assembly-CSharp.dll`.
- `tools/hiddenrun.py`: test runs on a hidden desktop, muted, with scripted
  input and in-game screenshots, with saves and the PlayerPrefs key isolated;
  `tools/newgame-input.txt` and `tools/custom-input.txt`, the scripted New Game
  and custom character.
- In game: New Game, squad recruitment, character creation, the intro movie
  and Ranger Citadel.
- `docs/building.md`: building by hand, usage, test runs and runtime notes.

### Changed
- README in the house order; CHANGELOG and ROADMAP added.

### Fixed
- `Setup.cmd` returns `tools\setup.py`'s exit code, and under recomp-launcher
  (`RECOMP_LAUNCHER=1`) it waits for no key and installs Python without
  asking: it always paused at the end and always exited 0, so a failed setup
  looked like a finished one.
- `tools/setup.py` no longer takes `../netrecomp` for the toolkit: that is often
  `main` or another game's branch. It uses `NETRECOMP`, `../netrecomp-wl2` or
  its own clone of the `wasteland2` branch.
- LICENSE names the same copyright holder as the other repos.
