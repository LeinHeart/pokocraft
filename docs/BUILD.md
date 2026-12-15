# Build from source

The mod is a single C file, [`src/pokocraft.c`](../src/pokocraft.c), that uses
the Modtopia SDK header (`<modtopia/modtopia.h>`). The header ships with the
Modtopia SDK and is not part of this repository.

Zig builds the Windows library from any system:

```sh
zig cc -target x86_64-windows-gnu -shared -std=c11 -O2 -Wall -Wextra -Werror \
  -I "path/to/modtopia/include" \
  -o "bin/windows-x64/mod.dll" "src/pokocraft.c"
```

The Linux build needs a full Zig with glibc headers, which the stripped Zig
bundled with Recompia does not carry. Use a standalone Zig for
`-target x86_64-linux-gnu.2.31`, and drop `platforms` from `mod.toml`.

Then package `mod.toml` and `bin/windows-x64/mod.dll` into a `.pkmod`: a zip
with exactly those two paths, using forward slashes.

[Back to the README](../README.md)
