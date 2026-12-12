**Follow the style of the surrounding code. If it conflicts with this guide, raise the question in the pull request.**

## Scope

| Code | Location under `src` |
| --- | --- |
| Game (reconstructed 1.2.0416 code) | `Oblivion`, `TESShared`, `BSShader`, `BSShared`, `BSHavok`, `Gamebryo2.0`, `Havok`, `SpeedTree`, `SDK` |
| Port | `RHI`, `Port`, files directly under `src`, and code inside a `VIBLIVION` gate |

Preserve the upstream layout of `OBSE` and `ThirdParty`.

## Formatting

Use clang-format with the repository's `.clang-format` on new and changed lines in port code. Formatting is disabled in game and vendored directories. Leave unrelated lines as they are so changes are easy to review and trace with `git blame`.

## Types and names

Use C++17 throughout the project except in `src/OBSE`, which uses C++20. In game code, prefer the existing types (such as `UInt32` and `NiBool`) and `NULL`. Port code may use `nullptr`, `auto` and the STL.

Use PascalCase for types and functions. In `src/RHI`, use `namespace rhi` and follow Vulkan's field names.

### Variables

In game code and `src/Port`, follow the Bethesda and Gamebryo prefixes used by nearby declarations.

| Type | Prefix | Example |
| --- | --- | --- |
| Boolean | `b` | `bForceRun` |
| Signed integer | `i` | `iVisFlags` |
| Unsigned integer | `ui` | `uiAudioRate` |
| Float | `f` | `fFrameTime` |
| Pointer | `p` | `pActor` |
| Object by value | `k` | `kVideoPackets` |
| Enum | `e` | `eLifeState` |
| Reference | `r` | `rPoint` |

For parameters, place `a` before the type prefix, as in `apActor`. Use `s_` for statics, `g_` for globals, `k` for constants and `m_` for Gamebryo members.

### Macros and settings

Start new macro names, CMake variables and environment variables with `VIBLIVION`. Give INI keys a type prefix, as in `iMaxFPS`, and document them in the README's Settings section.

## Comments

Keep comments to one line of ASCII. Explain the reason for a decision. For a fix that restores retail behaviour, use the phrase "to match 1.2.0416". Begin each new port file with a one-line comment describing its purpose.

## Changes to game code

Put each change to reconstructed game code behind the appropriate gate. Keep the retail implementation in the `#else` branch.

```cpp
#ifdef VIBLIVION  // the pointer spans adwInfo[0..1]
    BSFile* pFile;
    memcpy(&pFile, pInfo->adwInfo, sizeof(pFile));
#else
    BSFile* pFile = (BSFile*)(uintptr_t)pInfo->adwInfo[0];
#endif
```

| Gate | Purpose |
| --- | --- |
| `VIBLIVION` | 64-bit fixes, timing changes, raised limits and fixes for bugs in the game itself |
| `VIBLIVION_OBSE` | Built-in OBSE commands |
| `VIBLIVION_SDL` | SDL platform layer and controller UI |

When adding a gate, register it in both `EXTRA_DEFINES` in `toolchain/build_x64.py` and `VIBLIVION_DEFINES` in `CMakeLists.txt` so all platforms see it.

Keep `// FUNCTION`, `// GLOBAL` and `// Name src:` annotations with their function. They map reconstructed code to retail addresses.

## Platform compatibility

- **Win32.** In game code, call only the Win32 APIs provided by `src/Port/Posix`. Put other platform calls in `src/Port` so the game builds on Linux, macOS and Switch.
- **Vulkan.** Target Vulkan 1.2. Access newer features through extensions and supply a fallback for targets that lack them, including MoltenVK and Switch.
- **Windows DLLs.** Place new DLLs in `viblivion\` and configure them for delay loading. The link fails otherwise.

## Threading and memory

On loader and worker threads, use file scope for statics with non-trivial constructors. The build uses `/Zc:threadSafeInit-`, so concurrent initialization of a function-local static can race.

Allocate over-aligned types explicitly. The build disables aligned `new` to route allocations through the game heap, which ignores `alignas`.

Account for handheld CPU and memory limits. Give every cache an upper bound.

## Lint checks

Before pushing, run the same checks as the pull request. By default, the script checks changes against `origin/main`.

```sh
python -I toolchain/tools/lint.py
```

The script runs clang-format and clang-tidy's bug and performance checks on port code. It checks whitespace and flags obsolete `TES4_` names across the tree. Use `--fix` to apply formatting changes.

```sh
python -I toolchain/tools/lint.py --fix
```

On Windows, the script uses the clang tools from Visual Studio 2022. On other platforms, pass `--compdb <cmake build>` to use a compilation database or `--no-tidy` to skip clang-tidy. Suppress a false positive with `// NOLINT(check-name)` and explain the exception in the pull request.
