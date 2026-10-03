**English** · [[Türkçe|Derleme]]

## Requirements

- CMake ≥ 3.21, Ninja (or Visual Studio 2022), a C++17 compiler
- Git (dependencies are built from source via `FetchContent`)
- First build pulls ~2 GB and takes 10–25 min (llama.cpp + whisper.cpp +
  sherpa-onnx). Later builds take seconds.

Platform specific:

- **Windows:** Visual Studio 2022 Build Tools. The window needs the **WebView2
  Runtime** (preinstalled on Windows 11; on Windows 10 install Microsoft's
  Evergreen runtime).
- **macOS:** Xcode Command Line Tools. No extra runtime.
- **Linux:** `libgtk-3-dev` + `libwebkit2gtk-4.1-dev` for the native window,
  and PipeWire or PulseAudio.

## Building

```bash
# Linux
cmake --preset linux        && cmake --build --preset linux
cmake --preset linux-cuda   && cmake --build --preset linux-cuda     # NVIDIA
cmake --preset linux-vulkan && cmake --build --preset linux-vulkan   # AMD/Intel

# macOS (Apple Silicon — Metal on)
cmake --preset mac-arm64    && cmake --build --preset mac-arm64
# macOS (Intel)
cmake --preset mac-x64      && cmake --build --preset mac-x64

# Windows
cmake --preset win-msvc     && cmake --build --preset win-msvc
cmake --preset win-cuda     && cmake --build --preset win-cuda       # NVIDIA
cmake --preset win-vulkan   && cmake --build --preset win-vulkan     # AMD/Intel
```

Both commands on each line are needed: the first (`cmake --preset …`) only
configures, the second (`cmake --build --preset …`) compiles. Every preset
writes to its own `build/<preset>/`, so a binary in another folder is not
updated.

The web UI (`web/`) is compiled into the binary — changes to
`index.html`/`app.js`/`style.css` do not show up without a rebuild.

Output:

- Linux: `build/<preset>/transcriptor`
- macOS: `build/<preset>/transcriptor.app`
- Windows: `build/<preset>/transcriptor.exe`

For a distributable package: `cd build/<preset> && cpack`
(Windows → `.zip`, macOS → `.dmg`, Linux → `.tar.gz`).

### Prebuilt (CI)

Every preset builds in its own workflow on its own OS. Click a badge to reach
that target's runs; packages download from each run's **Artifacts** section.

| Preset | Runner | Status |
|---|---|---|
| `linux` | ubuntu-latest | [![linux](https://github.com/shimadachi/transcriptor/actions/workflows/linux.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/linux.yml) |
| `linux-cuda` | ubuntu-latest | [![linux-cuda](https://github.com/shimadachi/transcriptor/actions/workflows/linux-cuda.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/linux-cuda.yml) |
| `linux-vulkan` | ubuntu-latest | [![linux-vulkan](https://github.com/shimadachi/transcriptor/actions/workflows/linux-vulkan.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/linux-vulkan.yml) |
| `mac-arm64` | macos-14 | [![mac-arm64](https://github.com/shimadachi/transcriptor/actions/workflows/mac-arm64.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/mac-arm64.yml) |
| `mac-x64` | macos-15-intel | [![mac-x64](https://github.com/shimadachi/transcriptor/actions/workflows/mac-x64.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/mac-x64.yml) |
| `win-msvc` | windows-2022 | [![win-msvc](https://github.com/shimadachi/transcriptor/actions/workflows/win-msvc.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/win-msvc.yml) |
| `win-cuda` | windows-2022 | [![win-cuda](https://github.com/shimadachi/transcriptor/actions/workflows/win-cuda.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/win-cuda.yml) |
| `win-vulkan` | windows-2022 | [![win-vulkan](https://github.com/shimadachi/transcriptor/actions/workflows/win-vulkan.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/win-vulkan.yml) |

CI only compiles; it never runs the GPU builds. Those need a machine with the
matching CUDA or Vulkan driver.

**Building** a CUDA preset needs `nvcc` on `PATH` (or
`-DCMAKE_CUDA_COMPILER=/path/to/nvcc`).

**Running** a CUDA build needs the [CUDA
Toolkit](https://developer.nvidia.com/cuda-downloads) installed, version 13.x,
an NVIDIA driver 580 or newer, and a Turing card or newer (RTX 20xx, GTX 16xx
and up). The package does not carry `cudart` / `cublas` / `cublasLt`: those
come with the toolkit rather than with the driver, and cuBLAS alone is most of
a gigabyte, which made the CUDA download about ten times the size of every
other one. Without the toolkit the binary does not start, and says which
library it wanted: `libcudart.so.13: cannot open shared object file`, or
`cudart64_13.dll was not found`. A 12.x toolkit reports the same thing — its
libraries carry a different major version, and 12.x is no longer supported.

Worth knowing before you pick a download: the Vulkan build also runs on NVIDIA
cards, since the driver ships a Vulkan implementation, and it needs nothing
installed beyond that driver. CUDA is faster. Vulkan asks less of you.

#### Which NVIDIA GPUs the CUDA builds cover

`cmake/dependencies.cmake` pins `CMAKE_CUDA_ARCHITECTURES` rather than letting
ggml choose. nvcc compiles every kernel once per architecture, so the length of
that list is very nearly the whole build time — about 31s per architecture per
large kernel, across 126 CUDA files.

| Architecture | Cards | Shipped as |
|---|---|---|
| Turing | RTX 20xx, GTX 16xx | native SASS + PTX |
| Ampere | RTX 30xx | native SASS |
| Ada | RTX 40xx | native SASS |
| Blackwell | RTX 50xx | native SASS |
| anything else | A100, H100, future GPUs | PTX, JIT-compiled on first run |

Every consumer card in that table runs code compiled ahead of time, so there is
no first-launch JIT stall. The Turing entry also carries PTX, which the driver
can JIT for any newer GPU that is not listed explicitly — that is what keeps
datacenter parts and future hardware working.

CI builds with CUDA **13.3.1**, and CUDA 13 is what sets the floor: it removed
Maxwell, Pascal and Volta outright, so GTX 9xx and 10xx, Titan V and V100 have
no CUDA build — the Vulkan build runs on them. The cards with native code need
a 580+ driver; the ones that JIT the PTX need a driver at least as new as the
13.3 toolkit.

Building with `TRANSCRIPTOR_NATIVE=ON` replaces the list with `native` — one
architecture, the build machine's. Much faster to build, unusable elsewhere.

### Build options

| Option | Default | Effect |
|---|---|---|
| `TRANSCRIPTOR_DIARIZE` | ON | Speaker separation (sherpa-onnx + ONNX Runtime). OFF builds faster and produces unlabelled transcripts. |
| `TRANSCRIPTOR_WEBVIEW` | ON | Native window. OFF → opens in the browser. |
| `TRANSCRIPTOR_CUDA` / `TRANSCRIPTOR_VULKAN` / `TRANSCRIPTOR_METAL` | OFF / OFF / ON on macOS | GPU acceleration. STT and the summarizer share the setting. |
| `TRANSCRIPTOR_NATIVE` | OFF | x86 only. ON compiles the CPU backend with `-march=native`, which is faster but runs *only* on a CPU like the one that built it. Off by default so a build is portable; never turn it on for a binary you hand to someone else. |
