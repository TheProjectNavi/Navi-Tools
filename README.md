# Navi Tools

The build tools Navi's builder downloads, so that Navi never has to reach Longshot's servers. Each file is the exact
archive Navi's engine pins in its `tools.lock` (TheProjectNavi/Navi: `Navi/Navi-v4/tools.lock`), checked there by its
size and SHA-256 before it is unpacked: a file here that differs is refused.

These are open-source tools, copied unchanged from the Longshot project's package store, where they are built from pinned
upstream sources by `builder/tools/make.sh` (in Navi's engine: `Navi/Navi-v4/builder/tools/`). Nothing here is from the
game. Rust and glslang are not copied: Navi downloads them from their own projects (static.rust-lang.org, GitHub).

## The files (in `tools/`)

| Tool | System | What it is | Licence | Source |
|---|---|---|---|---|
| llvm-mingw | Windows | Clang/LLD toolchain for x86-64 Windows (UCRT), trimmed | Apache-2.0 with LLVM exception; mingw-w64 (ZPL and others) | github.com/mstorsjo/llvm-mingw, release 20261104 |
| ffmpeg | Windows, Linux | FFmpeg 9.0.2 with dav1d 1.5.4, static | LGPL-2.1+ (FFmpeg), BSD-2 (dav1d) | ffmpeg.org, code.videolan.org/videolan/dav1d |
| sdl | Windows, Linux | SDL 3.4.20 with sdl2-compat 2.32.74 (Windows); SDL 2.32.10 (Linux) | zlib | github.com/libsdl-org |
| headers | both | Vulkan, SPIR-V and VMA headers | Apache-2.0, MIT | github.com/KhronosGroup, GPUOpen VMA |
| shaderc | Windows, Linux | shaderc 0.10.1 as a static library | Apache-2.0 | github.com/google/shaderc |
| llvm, llvm-ar | Linux | LLVM 23.1.5 built for x86 | Apache-2.0 with LLVM exception | github.com/llvm/llvm-project |
| sysroot | Linux | Ubuntu 22.04 glibc 2.35 and GCC 13 runtime pieces | LGPL-2.1+ (glibc), GPL-3 with the GCC Runtime Library Exception | ubuntu.com, gcc.gnu.org |

Each archive carries its tools' own licence files. The names are `<sha256>-<tool>.tar.zst`, as in `tools.lock`; each is at `https://raw.githubusercontent.com/TheProjectNavi/Navi-Tools/main/tools/<name>`.

When Navi's engine changes a tool in `tools.lock`, the new archive is added to `tools/` (old ones stay, so older Navi versions still build) and `tools.lock` names it.
