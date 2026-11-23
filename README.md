# Wasteland 2 (Classic) — Static Recompilation

Static recompilation of **Wasteland 2** (inXile Entertainment, 2014), the
Steam "Classic" build (`WL2.exe`, Unity 4.5.5f1, 32-bit). All of the game's C#,
Unity's managed side and the class library are compiled ahead of time to C, and
Unity's player runs it through a drop-in `mono.dll` instead of mono's JIT. It
builds on [netrecomp](https://github.com/sp00nznet/netrecomp), branch
`wasteland2`, not pcrecomp: it runs the game's own code, recompiled. The
Director's Cut is a separate Unity 5 build and isn't supported yet.

![Ranger Citadel](docs/screenshots/first-area.png)

## What it adds

- **A recompiled `mono.dll`**: the game's managed code runs as native code, with no JIT.
- **One-click setup**: `Setup.cmd` finds the game, works on a copy, and never changes your install.
- **Test runs on a hidden desktop** that leave your saves and settings alone ([docs/building.md](docs/building.md)).

## Getting Started

You need **your own copy**: the Steam build of *Wasteland 2*, with the Classic
build installed. Nothing from the game is in this repository; everything is
built on your machine from your copy, into gitignored folders.

1. Download this repository and unzip it anywhere.
2. Double-click **`Setup.cmd`**. It checks for Python, the .NET 8 SDK, the
   Visual Studio C++ build tools, LLVM and Git, and asks before installing any
   of them. It then finds the game in your Steam library, copies
   `Wasteland 2\Build` into `game\<version>\`, recompiles it and installs the
   result into that copy.
3. Run **`Play Wasteland 2 (steam-classic).cmd`** with the Steam client running.

Building by hand, the environment switches and hidden-desktop test runs are in
**[docs/building.md](docs/building.md)**.

## Status

**v0.1.0-dev, pre-alpha. In game:** New Game, squad recruitment, custom
character creation, the intro movie and the first area (Ranger Citadel).
Combat, saving and the rest of the game have not been tried.

| | Steam (Classic) |
|---|---|
| Methods lifted to C | 158,278 of 158,289 (4,824 icalls, 1,180 of 1,191 P/Invokes) |
| Generated C | compiles, about 240 MB |
| How far it plays | New Game to Ace's funeral at Ranger Citadel (`AZ00_Ranger_Citadel`) |

The 11 methods that don't lift are P/Invokes whose parameters netrecomp doesn't
marshal yet. Unity logs a serialization-layout warning for five behaviours; the
game carries on. The runtime work it needed is in [docs/building.md](docs/building.md#runtime-notes).

## Screenshots

Steam (Classic), 1280x720 windowed, recompiled `mono.dll`, taken by the game
itself on a hidden desktop.

| | |
|---|---|
| ![Main menu](docs/screenshots/main-menu.png) | ![Recruit your squad](docs/screenshots/squad.png) |
| ![Character creation](docs/screenshots/character-creation.png) | ![Intro](docs/screenshots/intro.png) |

## Documentation

- [docs/building.md](docs/building.md): building by hand, usage, hidden-desktop test runs, runtime notes

## Related

Other Unity games on netrecomp:
[Shadowrun Returns](https://github.com/sp00nznet/shadowrun-returns-recomp),
[Dragonfall](https://github.com/sp00nznet/shadowrun-dragonfall-recomp),
[Hong Kong](https://github.com/sp00nznet/shadowrun-hongkong-recomp),
[Chronicles](https://github.com/sp00nznet/shadowrun-chronicles-recomp),
[BATTLETECH](https://github.com/sp00nznet/battletech-recomp),
[Despotism 3k](https://github.com/sp00nznet/despotism3k-recomp).

## License

MIT for this repository's own code ([LICENSE](LICENSE)). Wasteland 2 is ©
inXile Entertainment; none of its files, and nothing generated from them, is in
this repository.
