# Building Viblivion

Install Python 3 and Git (Git for Windows on Windows). Run the build commands from the repository root.

```sh
git clone https://github.com/new-coke/viblivion.git
cd viblivion
```

Viblivion requires Oblivion 1.2.0416 game data from the Steam or GOG Game of the Year Deluxe edition to run. Set `OBLIVION_DIR` to the folder containing `Data`. If the desktop build finds `Data/Shaders`, it precompiles shaders. Otherwise, the game compiles them at run time.

## Windows

1. Install Visual Studio 2022 or its Build Tools with **Desktop development with C++**. For editions other than Community, set the installation path in `toolchain/vcvars64-dump.cmd`, then delete the cached `build/x64/env.json` or build with `--clean`.
2. Install the [Vulkan SDK](https://vulkan.lunarg.com/) for `shaderc_shared.dll`.
3. For FFmpeg, install `curl`, `xz-utils`, `make`, `nasm`, `build-essential` and `mingw-w64` in WSL. If your distribution has a name other than `Ubuntu`, set `FFMPEG_WSL_DISTRO` to that name.

Build from PowerShell.

```powershell
$env:OBLIVION_DIR = 'C:\Games\Oblivion'
python -I toolchain/tools/get_deps.py
python -I toolchain/tools/build_ffmpeg.py
python -I toolchain/build_x64.py --link
```

`-f <name>` builds files whose paths contain `<name>`. Omit it for a full link since it also filters linker inputs. Use `--clean` for a fresh build.

### Run from a checkout

Create a separate run folder for development saves and settings. Copy the files below into it.

| Source | Destination in the run folder |
| --- | --- |
| Game installation's `Data` directory | `Data/` (copy or link) |
| `build/x64/Oblivion.exe` | `Oblivion64.exe` |
| `build/x64/viblivion` | `viblivion/` |
| `build/x64/VkShaders` (if shaders were precompiled) | `VkShaders/` |
| `toolchain/glyphs` | `Glyphs/` |
| FFmpeg DLLs from `toolchain/ffmpeg/bin` | `viblivion/` |
| `shaderc_shared.dll` from the Vulkan SDK | `viblivion/` |
| Game installation's `Oblivion_default.ini` | `Oblivion.ini` |
| `Plugins.txt` from `%LOCALAPPDATA%\Oblivion` | Run folder root |

Under `[General]` in the copied `Oblivion.ini`, set `bUseMyGamesDirectory=0` to keep saves, settings and `Plugins.txt` local. Launch `Oblivion64.exe` from the run folder. It loads DLLs only from `viblivion/` and System32. `shaderc_shared.dll` needs the Visual C++ runtime, which release archives include.

## Linux

Install Clang, LLD, CMake, Ninja, pkg-config and shaderc. Install development packages for SDL2, OpenAL Soft 1.23 or newer and the system FFmpeg libraries (`libavformat`, `libavcodec`, `libavutil`, `libswscale`).

The default build includes shader precompilation.

```sh
export OBLIVION_DIR="/path/to/Oblivion"
python3 -I toolchain/tools/get_deps.py
cmake -G Ninja -B build/linux-dev -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
cmake --build build/linux-dev
```

## macOS (Apple silicon)

Install the Xcode Command Line Tools and the Homebrew dependencies.

```sh
xcode-select --install
```

```sh
brew install cmake ninja sdl2 openal-soft molten-vk vulkan-loader shaderc
```

Build FFmpeg with `build_ffmpeg.sh`. `CMAKE_PREFIX_PATH` selects Homebrew's OpenAL Soft. The default build precompiles shaders and copies `libshaderc_shared` beside the executable.

```sh
export OBLIVION_DIR="/path/to/Oblivion"
bash toolchain/tools/build_ffmpeg.sh macos-arm64 "$PWD/toolchain/ffmpeg-macos-arm64"
python3 -I toolchain/tools/get_deps.py
cmake -G Ninja -B build/macos-dev -DCMAKE_PREFIX_PATH="$(brew --prefix openal-soft)"
cmake --build build/macos-dev
```

## Nintendo Switch 

Desktop builds skip the Switch toolchain and dependencies.

Install Docker (or Podman), Clang, CMake, Ninja, Python 3, `curl`, `zip` and devkitPro with devkitA64, libnx, `switch-sdl2` and `switch-tools`. Set `DEVKITPRO` if devkitPro is not in `/opt/devkitpro`.

```sh
sh toolchain/switch/build-nvk.sh
sh toolchain/switch/build-glslang.sh
sh toolchain/switch/build-openal.sh
bash toolchain/tools/build_ffmpeg.sh switch "$PWD/build/ffmpeg-switch"
```

Build only the `nro` target.

```sh
python3 -I toolchain/tools/get_deps.py
cmake --preset switch && ninja -C build/switch nro
```

Run `sh toolchain/switch/package.sh` and extract `dist/oblivion-switch.zip` at the SD card root. To skip packaging, copy `build/switch/Oblivion.nro` to `/switch/oblivion/`. Only the zip includes the pipeline prewarm list and licence texts.

In both cases, copy your `Data` folder to `/switch/oblivion/Data` on the SD card. Hold **R** while starting a game to open the Homebrew Menu, then launch Viblivion.

## Release builds

Linux and macOS releases link SDL2, OpenAL Soft and glslang statically. `build_deps.sh` downloads their pinned sources.

### Linux

Build in an `ubuntu:22.04` container to target glibc 2.35.

```sh
docker run --rm -it -v "$PWD:$PWD" -w "$PWD" ubuntu:22.04
```

Run the build inside the container.

```sh
sh toolchain/linux/install-deps.sh
bash toolchain/tools/build_ffmpeg.sh linux-$(uname -m) "$PWD/toolchain/ffmpeg-linux-$(uname -m)"
python3 -I toolchain/tools/get_deps.py
sh toolchain/tools/build_deps.sh linux
cmake -G Ninja -B build/linux -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DVIBLIVION_STATIC_DEPS="$PWD/build/linux-deps"
ninja -C build/linux Oblivion
```

### macOS

Install the Homebrew packages listed above. The release targets Apple silicon on macOS 13.3 or newer.

```sh
bash toolchain/tools/build_ffmpeg.sh macos-arm64 "$PWD/toolchain/ffmpeg-macos-arm64"
python3 -I toolchain/tools/get_deps.py
sh toolchain/tools/build_deps.sh macos
cmake -G Ninja -B build/macos -DVIBLIVION_STATIC_DEPS="$PWD/build/macos-deps" -DCMAKE_OSX_DEPLOYMENT_TARGET=13.3
ninja -C build/macos Oblivion
```
## Debugging

### Renderer diagnostics

Install the Khronos validation layer from the Vulkan SDK or your package manager. If the game cannot find it, it logs a warning and continues. Set `VK_LAYER_PATH` to the installed layer's folder.

| Environment variable | Effect |
| --- | --- |
| `VK_RHI_VALIDATION=<mode>` | Writes `VkValidation.log`. Use one mode per run, either `1` or `core` (core checks), `sync` (synchronisation), `gpuav` (GPU-assisted) or `bp` (best practices). |
| `VK_RHI_PROFILE=1` | Writes GPU time per pass and CPU counters per frame to `VkProfile.csv`. Also available as `bVkProfile=1` under `[Display]`. |
| `VK_RHI_TRACE_FRAME=<n>` | Writes Vulkan calls for frame `<n>` to `VkTrace.log`. Add `VK_RHI_TRACE_DUMP_EVERY=<k>` to dump render targets to `VkTrace_*.png`. |
| `VK_RHI_SHADER_CACHE=<folder>` | Sets the shader and pipeline cache directory. Defaults to `VkShaderCache`. |
| `VK_RHI_NO_PREWARM=1` | Disables background compilation of known pipelines. |
| `VK_RHI_NO_GPL=1` | Disables graphics pipeline libraries. |
| `VK_RHI_NO_PAGEABLE=1` | Disables `VK_EXT_pageable_device_local_memory`. |
| `VK_RHI_WORKERS=0` | Records commands on the engine thread. Overrides `iRHIWorkerThreads`. |
| `RHI_PROFILE=1` | On Windows, samples the render thread and writes `RHIProfile.txt` at exit. Resolve it with `python -I toolchain/tools/rhi_profile.py RHIProfile.txt build/x64/Oblivion.map`. |

See `src/RHI/README.md` for all renderer settings and logs.

### Runtime diagnostics and settings

| Environment variable | Effect |
| --- | --- |
| `VIBLIVION_GUARD_HEAP=<mode>` | `1` enables page heap. Overruns and use-after-free errors fault on access, and invalid frees go to `GuardHeap.log`. `2` uses canaries and a poisoned quarantine to detect and log damage. Mode `1` is unavailable on Switch. |
| `VIBLIVION_USER_DIR=<folder>` | On Linux and macOS, stores `Oblivion.ini` and saves in `<folder>/My Games/Oblivion` and `Plugins.txt` in `<folder>/Local/Oblivion`. This overrides the older macOS Application Support folder. Also accepts `TES4_USER_DIR`. |
| `VIBLIVION_NO_MESSAGEBOX` | On Linux, macOS and Switch, any value dismisses dialogs with their Escape response (Cancel, No, Ignore or OK). Messages still go to stderr. Also accepts `TES4_NO_MESSAGEBOX`. |
| `VIBLIVION_ALLOW_MULTI=1` | Allows multiple game instances to run. |

### Windows crashes and hangs

Set `_NO_DEBUG_HEAP=1` to keep Windows from using its debug heap. On a crash, `crashcatch64.py` prints registers and the stack. At timeout (default 90 seconds), it prints the main thread's stack and terminates the game even if it's responsive.

```text
python -I toolchain/tools/crashcatch64.py <exe> <folder> [seconds]
```

## Testing

On Windows you might find `viblivion-qa` handy. It compares screenshots, saves, audio and stability across identical scenarios in retail Oblivion and Viblivion. For `--shim`, copy `build/x64/Oblivion.pdb` beside the executable as `Oblivion64.pdb`. When fixing a difference from retail, cite the scenario and run IDs in the pull request. [viblivion-qa](https://github.com/gnarlyman/viblivion-qa)

## Contributing

| Source | Convention |
| --- | --- |
| `Oblivion`, `TESShared`, `BSShader`, `BSShared`, `BSHavok`, `Gamebryo2.0`, `Havok`, `SpeedTree` and `SDK` under `src/`, and the files directly under `src/` not listed below | Reconstructed game code from [tes4decomp-public](https://github.com/SurDno/tes4decomp-public). Put changes behind `#ifdef VIBLIVION` and preserve the retail implementation in `#else`. |
| `src/RHI`, `src/Port`, `src/FpsUnlock.*`, `src/BinkFFmpeg.cpp` and `src/LinkFixes.cpp` | Format changed lines with the project's [clang-format configuration](https://github.com/new-coke/viblivion/blob/main/.clang-format). Exclude `src/RHI/D3D9Defs.h` and `src/RHI/D3DXMath.h`. |
| `src/OBSE` and `src/ThirdParty` | Keep the upstream layout. |

### Lint checks

Before pushing, run the pull request's lint checks. They cover changed lines against `origin/main`, including uncommitted changes. On Windows, put Git for Windows first on `PATH` to avoid flagging every file.

```sh
python -I toolchain/tools/lint.py
```

Use clang-format and clang-tidy 18. For each tool, the linter tries the unversioned name on `PATH` (e.g. `clang-format`), then the `-18` name, then Visual Studio 2022 Community's `VC\Tools\Llvm` copy. It skips version checks. To select version 18 explicitly, pass `--clang-format <path>` and `--clang-tidy <path>`. Use `--fix` to apply formatting.

Windows uses the compilation database generated from `build_x64.py`. On Linux and macOS, configure CMake with `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` and pass `--compdb <build folder>`, or skip clang-tidy with `--no-tidy`. On macOS, pass both Homebrew tool paths explicitly.

```sh
brew install llvm@18
python3 -I toolchain/tools/lint.py --compdb build/macos-dev \
  --clang-format "$(brew --prefix llvm@18)/bin/clang-format" \
  --clang-tidy "$(brew --prefix llvm@18)/bin/clang-tidy"
```
