# Wasteland 2 (Classic) — Static Recompilation

Static recompilation of **Wasteland 2** (inXile Entertainment, 2014), the
Steam "Classic" build (`WL2.exe`, Unity 4.5.5f1, 32-bit). All of the game's C#,
Unity's managed side and the class library are compiled ahead of time to C, and
Unity's player runs it through a drop-in `mono.dll` instead of mono's JIT: the
game's own code, recompiled, with nothing JIT-compiled at run time. The
Director's Cut is a separate Unity 5 build and isn't supported.

Built on [netrecomp](https://github.com/sp00nznet/netrecomp), branch
`wasteland2`, the .NET sibling of the [pcrecomp](https://github.com/sp00nznet/pcrecomp)
toolchain, and following the house style the two share. pcrecomp's x86 lifter
isn't used: a Unity game's own code is IL, and the IL is what gets compiled.
The other Unity games on netrecomp are
[Despotism 3k](https://github.com/sp00nznet/despotism3k-recomp),
[BATTLETECH](https://github.com/sp00nznet/battletech-recomp),
[Shadowrun Returns](https://github.com/sp00nznet/shadowrun-returns-recomp),
[Dragonfall](https://github.com/sp00nznet/shadowrun-dragonfall-recomp),
[Hong Kong](https://github.com/sp00nznet/shadowrun-hongkong-recomp) and
[Chronicles](https://github.com/sp00nznet/shadowrun-chronicles-recomp).

![Ranger Citadel](docs/screenshots/first-area.png)

## Getting Started

You need **your own copy**: the Steam build of *Wasteland 2*, with the Classic
build installed. Nothing from the game is in this repository or downloaded for
you; everything is built on your machine from your copy, into gitignored
folders.

### The installer (easiest)

1. Download `Wasteland2-Recomp-Installer-windows-x64.exe` from the
   **[latest release](https://github.com/sp00nznet/wasteland2-recomp/releases)**.
2. Open it. It finds Wasteland 2 in your Steam library (the Classic build in
   `Wasteland 2\Build`), or you point it at the folder.
3. Press **Build my recomp**, and when it's done, **Play** (with the Steam
   client running).

It runs the setup script below for you: the same tools and the same copy into
`game\<version>\`. Windows only.

### The setup scripts

1. Download this repository (the green **Code** button, then **Download ZIP**)
   and unzip it anywhere.
2. Double-click **`Setup.cmd`**. It checks for Python, the .NET 8 SDK, the
   Visual Studio C++ build tools, LLVM and Git, and asks before installing any
   of them. It then finds the game in your Steam library, copies
   `Wasteland 2\Build` into `game\<version>\`, recompiles it and installs the
   result into that copy; your install is never changed.
3. Run **`Play Wasteland 2 (steam-classic).cmd`** with the Steam client running.

`Setup.cmd --game <folder>` names the copy, and `--yes` installs what is
missing without asking. Rerun `Setup.cmd` after a failure: finished steps
are skipped.

### Building by hand

Building by hand, the environment switches, and test runs on a hidden desktop
that leave your saves and settings alone are in
**[docs/building.md](docs/building.md)**.

## Status

**v0.1.0, pre-alpha.** In game: New Game, squad recruitment, custom
character creation, the intro movie and the first area (Ranger Citadel).
Combat, saving and the rest of the game have not been tried.

| | Steam (Classic) |
|---|---|
| Methods lifted to C | 158,278 of 158,289 (4,824 icalls, 1,180 of 1,191 P/Invokes) |
| Generated C | compiles, about 240 MB |
| How far it plays | New Game to Ace's funeral at Ranger Citadel (`AZ00_Ranger_Citadel`) |

The 11 methods that don't lift are P/Invokes whose parameters netrecomp doesn't
marshal. Unity logs a serialization-layout warning for five behaviors; the
game carries on. The runtime work it needed is in
[docs/building.md](docs/building.md#runtime-notes), and
[ROADMAP.md](ROADMAP.md) is what comes next.

## Screenshots

Steam (Classic), 1280x720 windowed, recompiled `mono.dll`, taken by the game
itself on a hidden desktop.

| | |
|---|---|
| ![Main menu](docs/screenshots/main-menu.png) | ![Recruit your squad](docs/screenshots/squad.png) |
| ![Character creation](docs/screenshots/character-creation.png) | ![Intro](docs/screenshots/intro.png) |

## Documentation

- [docs/building.md](docs/building.md): building by hand, usage, hidden-desktop test runs, runtime notes
- [ROADMAP.md](ROADMAP.md), [CHANGELOG.md](CHANGELOG.md)

## License

MIT for this repository's own code ([LICENSE](LICENSE)). Wasteland 2 is ©
inXile Entertainment; none of its files, and nothing generated from them, is in
this repository.
