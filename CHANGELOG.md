# Changelog

Fork of [MelianLuthien/pokocraft](https://github.com/MelianLuthien/pokocraft),
maintained by [LeinHeart](https://github.com/LeinHeart). Builds are published on
this repository's [releases page](https://github.com/LeinHeart/pokocraft/releases).

## 1.0.4

- Version bump for the Modtopia listing under the new id
  `pokocraft_updated_by_leinheart1688`.
- No changes to how the mod behaves; same hooks and addresses as 1.0.3a.

## 1.0.3a

- Mod `id` changed to `pokocraft_updated_by_leinheart1688` and the version to
  `1.0.3a`, as the Modtopia moderators requested, so this fork can be listed
  separately from the original mod.
- No changes to how the mod behaves; same hooks and addresses as 1.0.3.

## 1.0.3

- Rebuilt and republished by this fork. Works with **Pokopia 3.0.0** and
  **2.0.1** on Recompia 0.25.4 and later, on **Windows x64**.
- No changes to how the mod behaves; same hooks as 1.0.2.
- Builds ship from this repository's
  [releases page](https://github.com/LeinHeart/pokocraft/releases).

## 1.0.2

- Works with **Pokopia 3.0.0** (build `24b7f2793553d9d274609fdd0db4b90f`) on
  Recompia 0.25.4 and later. The hook addresses moved, so this is a new release.
- The 2.0.1 hooks are still in the package, under the same hook names, so one
  library serves both game versions.
- Windows x64 only. The Linux build is dropped for now because the Zig bundled
  with Recompia ships no Linux libc; rebuild it from source if you need it.
- No changes to how the mod behaves.

## 1.0.1

- Adds a Linux x64 build, for Recompia on Linux and Steam Deck.
- No changes to how the mod behaves.

## 1.0.0

First public release.

- Crafting never consumes materials.
- **Bypass Requirements** setting (default on): craft with an empty bag and pick
  any quantity up to 99. When off, the game checks your bag as usual.
- Nothing is added to the player's bag, and no game files are included.
