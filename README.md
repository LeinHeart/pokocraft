<div align="center">

# PokoCraft

**Craft anything in Pokopia without spending materials,<br>and, if you want, without having them at all.**

[![Latest release](https://img.shields.io/github/v/release/LeinHeart/pokocraft?style=flat-square&color=f2a30f)](https://github.com/LeinHeart/pokocraft/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/LeinHeart/pokocraft/total?style=flat-square&color=3a3fb5)](https://github.com/LeinHeart/pokocraft/releases)
![Pokopia 3.0.0](https://img.shields.io/badge/Pokopia-3.0.0-5aa02c?style=flat-square)
![Windows x64 only](https://img.shields.io/badge/Windows%20x64-only-555555?style=flat-square)
[![MIT licence](https://img.shields.io/badge/licence-MIT-777777?style=flat-square)](LICENSE)

[**Download**](https://github.com/LeinHeart/pokocraft/releases/latest) ·
[Install guide](docs/INSTALL.md) ·
[Changelog](CHANGELOG.md) ·
[Build from source](docs/BUILD.md)

<img src="docs/images/craft-without-materials.webp" alt="Crafting a Berry basket in Pokopia while four of its five berries are missing, ending with the message: You made 1 berry basket!" width="800">

<sub>A Berry basket crafted with four of its five berries missing.</sub>

</div>

> [!WARNING]
> **Windows x64 only for now.** The current release ships the Windows
> `bin/windows-x64/mod.dll` only. There is no Linux / Steam Deck build in this
> repository's releases yet, so Recompia on Linux will not load it. Build it
> from source if you need it (see [docs/BUILD.md](docs/BUILD.md)).

## About this fork

PokoCraft was created by [**MelianLuthien**](https://github.com/MelianLuthien/pokocraft),
who wrote the code, the hooks and the documentation. This repository is a fork
maintained by [**LeinHeart**](https://github.com/LeinHeart) that keeps the mod
working on newer Pokopia builds and publishes its own builds. All credit for the
original mod goes to MelianLuthien.

Download builds from this fork's
[releases page](https://github.com/LeinHeart/pokocraft/releases/latest). The
original, unmodified project lives at
[MelianLuthien/pokocraft](https://github.com/MelianLuthien/pokocraft).

## What it changes

With PokoCraft, a craft **never uses up materials**. One setting decides whether
you need to own them:

| Bypass Requirements | What happens |
|---|---|
| **On** (default) | Crafting ignores whether you have the materials. The quantity selector goes up to 99 per craft. |
| **Off** | The game checks your bag before crafting, as it normally would. |

PokoCraft changes crafting only. It does not add items to your bag, touch your
storage or edit recipe data, so recipes still list their usual ingredients.

## Install

You need **Recompia 0.25.4 or later** with **Modtopia**, and **Pokopia 3.0.0**
(build `24b7f2793553d9d274609fdd0db4b90f`), on **Windows x64**. The 2.0.1 build
(`76a489f3bd3642fa5e18bd83d32c98ba`) is still covered by the same package, on a
Recompia old enough to run it. **No Linux / Steam Deck build is published yet.**

1. Download `pokocraft-1.0.3a.pkmod` from this fork's
   [releases page](https://github.com/LeinHeart/pokocraft/releases/latest).
2. Copy it into Recompia's `mods` folder.
3. Start the game and set **Bypass Requirements** in the mod's settings.

No RomFS patch and no `pkp.ini` change are needed. The
[full guide](docs/INSTALL.md) covers checking the download's SHA-256,
uninstalling and troubleshooting.

## Good to know

> [!IMPORTANT]
> **PokoCraft is a cheat**, and says so (`tags = ["cheat"]` in `mod.toml`).
> Modtopia keeps shared achievements off while it is enabled.

- **Single-player only.** It runs on your machine, does not connect to the
  internet and does not touch online or shared features.
- **Game build 3.0.0 (and 2.0.1).** A game update moves the hook addresses and
  needs a new release.
- **Construction and building costs** are not covered yet.
- **The Expansion Pass (DLC)** should work, because the mod changes the game's
  crafting code rather than recipe data. It has **not been tested** with the DLC.
- **No game files** are included, copied or patched by the mod.

## Credits

- **Original author:** [MelianLuthien](https://github.com/MelianLuthien/pokocraft)
  — the mod, the hook addresses for 2.0.1, the documentation and the gameplay
  clip are theirs.
- **Fork maintainer:** [LeinHeart](https://github.com/LeinHeart) — update to
  Pokopia 3.0.0, Windows x64 builds and this fork's releases.

## Licence

The code and documentation are under the [MIT licence](LICENSE). The original
copyright notice is kept, as the MIT licence requires.

The clip in `docs/images` shows Pokémon Pokopia. The game and its artwork
belong to their respective owners and are **not** covered by the MIT licence.
This is an unofficial fan project, not affiliated with or endorsed by Nintendo
or The Pokémon Company.
