# Installation and boot

These instructions cover installing KytyPS5 and starting a legally obtained **Demon’s Souls PS5** game dump on Windows. The recorded test copy is `PPSA01341`, version `01.007.000`. Other game versions have not been verified by these tests.

**Availability, 2026-10-10:** this fork has no custom binary release yet. Its public source is the upstream snapshot [`1cfb9522`](https://github.com/modhollow/KytyPS5/tree/1cfb9522a338661bb72e45af40792688522485ba). Building that source does not reproduce the unreleased experimental integration documented on the [game page](Game-Demons-Souls). The instructions below describe the public source’s supported launch procedure; they do not promise that it reaches character creation or gameplay.

## 1. Choose an installation method

### Published package, when available

Check [this fork’s Releases](https://github.com/modhollow/KytyPS5/releases) for a verified package for your platform. Read the version’s game-status notes, download the complete archive, compare its SHA-256 with the published checksum, and extract the whole package into a writable folder. Keep the launcher, emulator, libraries and Qt plugins together. Run the extracted `launcher.exe` rather than trying to launch from inside the archive.

For example, in PowerShell, replace the example filename with the downloaded archive:

```powershell
Get-FileHash ".\downloaded-package.zip" -Algorithm SHA256
```

Until a custom release is published, use the source-build instructions below. There is no custom download filename or installation package to obtain from this fork yet.

### Build the available Windows source

Install Git, CMake 3.22.1 or newer, Ninja and Python 3. Install Visual Studio 2022 or Build Tools 2022 with **Desktop development with C++** and **C++ Clang tools for Windows**. Install Qt 6 for **MSVC 2022 64-bit**, including Concurrent, Network and Widgets, and put [glslang or glslangValidator](https://github.com/KhronosGroup/glslang/releases) on `PATH`. Use a current graphics driver and a Vulkan 1.3-capable GPU. These general requirements come from the [pinned public README](https://github.com/modhollow/KytyPS5/blob/1cfb9522a338661bb72e45af40792688522485ba/README.md#building); the [tested hardware](Game-Demons-Souls#tested-configuration) is a separate record.

Open **Developer PowerShell for VS 2022** with an x64 developer environment. Clone the fork and select the documented source snapshot:

```powershell
git clone https://github.com/modhollow/KytyPS5.git
Set-Location .\KytyPS5
git checkout --detach 1cfb9522a338661bb72e45af40792688522485ba
git submodule update --init --recursive
```

Enter the path to your Qt MSVC 2022 64-bit installation when prompted. This is the Qt prefix containing its `bin`, `include` and `lib` directories:

```powershell
$qtPrefix = Read-Host "Qt MSVC 2022 64-bit installation directory"
cmake -S . -B _Build/windows -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_COMPILER=clang-cl -DCMAKE_CXX_COMPILER=clang-cl -DCMAKE_PREFIX_PATH="$qtPrefix"
cmake --build _Build/windows --target launcher
cmake --install _Build/windows --prefix _Build/windows/install
```

Continue only after each command succeeds. The supported Windows compiler is **clang-cl**; `cl.exe` is rejected. Dependency initialization and configuration require network access. The installed application and runtime dependencies are placed in `_Build/windows/install`.

Linux and macOS build instructions are in the same [public README](https://github.com/modhollow/KytyPS5/blob/1cfb9522a338661bb72e45af40792688522485ba/README.md#building-on-linux). For macOS, see its [macOS section](https://github.com/modhollow/KytyPS5/blob/1cfb9522a338661bb72e45af40792688522485ba/README.md#building-on-macos), including Rosetta 2 and MoltenVK. Demon’s Souls results on those platforms remain unverified here.

## 2. Prepare your game directory

Start from an existing legally obtained game dump. KytyPS5 and this wiki do not supply the game, a game installer, keys or system software. Keep the complete game tree together and store it outside the source checkout and application installation.

The game directory supplied to the emulator must directly contain `eboot.bin`, alongside the dump’s remaining original files and directories. For example:

```text
DemonsSouls/
    eboot.bin
    ... remaining original game files and directories ...
```

Choose `DemonsSouls` as the game path, rather than its parent or a directory containing only a copied executable. The documented inputs are a game directory, an ELF file or a ZArchive `.zar` dump. A `.zar` game archive must contain `eboot.bin` at its archive root; it is mounted read-only and does not need to be extracted. An ordinary ZIP download of the emulator is different from a `.zar` game dump.

## 3. Boot through the launcher

1. For a source build, from the checkout run ` .\_Build\windows\install\launcher.exe `; for a published package, open its extracted `launcher.exe`.
2. Add the folder containing your game dumps in the launcher’s global settings. It scans recursively for game directories and supported `.zar` dumps.
3. Select Demon’s Souls in the detected game list. Confirm the title, serial and version against your copy.
4. Choose your game settings and output dimensions. **Early testing now uses 1280×720**. Earlier opening/play runs used 1280×720; later Nexus-fog and Outpost replays used 1920×1080. Output/window dimensions do not establish the game’s internal rendering resolution or guarantee a lower guest rendering workload.
5. Start the selected game using the launcher’s run control. Record the application version and furthest visible progress if it fails or stalls.

The [launcher source](https://github.com/modhollow/KytyPS5/blob/1cfb9522a338661bb72e45af40792688522485ba/src/launcher/src/mainDialog.cpp) forwards the selected game path and screen dimensions to the emulator. Keep your original saves backed up before experimenting with another build or an area-testing copy.

## 4. Boot from PowerShell

From the source checkout, enter the path to the complete game directory or supported `.zar` dump:

```powershell
$gamePath = Read-Host "Demon's Souls game directory or .zar path"
.\_Build\windows\install\kyty_emulator.exe --game "$gamePath" --screen-width 1280 --screen-height 720
```

For an extracted release package, open PowerShell in that package’s folder and use:

```powershell
$gamePath = Read-Host "Demon's Souls game directory or .zar path"
.\kyty_emulator.exe --game "$gamePath" --screen-width 1280 --screen-height 720
```

To inspect the options supported by your particular binary:

```powershell
.\kyty_emulator.exe --help
```

For a source build, use the executable under `_Build/windows/install` for that help command. The [pinned command-line parser](https://github.com/modhollow/KytyPS5/blob/1cfb9522a338661bb72e45af40792688522485ba/src/main.cpp) defines `--game`, `--screen-width` and `--screen-height`; the public source’s default window dimensions are 1280×720. Use the actual binary’s help when testing a different version.

## 5. Diagnose a failed first launch

| Symptom | Check |
| --- | --- |
| Game is absent from the launcher | Rescan the selected parent folder; check that the game directory or archive root directly contains `eboot.bin` |
| Missing DLL or Qt platform plugin | Extract the complete package, or run the CMake install step and launch from its installed directory |
| Qt or compiler configure error | Check the x64 developer environment, `clang-cl`, Qt MSVC 2022 64-bit prefix and required Qt modules |
| Invalid or missing game path | Enter an existing full game-directory or `.zar` path; retain quotes around paths containing spaces |
| Graphics initialization fails | Check the GPU’s Vulkan support and installed driver; include both in a report |
| Long stalls during shader compilation | Consult the [cache observations](Game-Demons-Souls#shader-preparation-and-cache-observations); full preloading and a measured warm-cache improvement remain unverified |
| Black screen after cutscenes | This is an unresolved result in the recorded experiment; the guide does not contain a verified workaround |

Record your build/version, game serial/version, hardware, settings and reproduction steps in [GitHub Issues](https://github.com/modhollow/KytyPS5/issues). Follow the [reporting guide](Testing-and-Known-Issues#reporting-a-problem), and review diagnostic excerpts for personal paths or credentials before attaching them.

## Updating later

Close the emulator before updating. Back up settings and saves, keep the old complete package for comparisons, and replace the complete application package together. Read the new version's release notes and checksums. Source and fork builds do not automatically replace themselves with official upstream releases. Follow this fork's release instructions when a verified custom package becomes available.

### Cache compatibility between versions

The [documented public source snapshot](https://github.com/modhollow/KytyPS5/blob/1cfb9522a338661bb72e45af40792688522485ba/src/graphics/host_gpu/renderer/pipeline/pipelineCache.cpp#L74) includes the source revision and GPU/driver identity in its driver-cache signature. Moving to another revision can invalidate that data. Keeping or copying a cache folder does not guarantee that a new build will reuse it, and there is no verified fixed preparation time for every update.

Driver pipeline caches, recorded shader inputs and compiled shader output have different compatibility requirements. Some experimental builds provide additional preparation tools; their options and reuse behavior must not be assumed for the current public source or another binary. Use only preparation commands documented for the executable you actually have. Full preparation of known inputs would still not cover every specialization first encountered during play. Compatible-update persistence and complete offline preparation remain unverified in a published custom build here.

On Windows, prefer a short, writable installation and working directory. Deeply nested folders can prevent some builds from saving cache files. Use a short stable cache location only when your build documents that option, and preserve the previous files when preparing a fresh location. Windows long-path support also depends on the application's file handling; enabling a system setting alone does not make every application support long paths. See [Microsoft's path-length documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation).

If graphics problems appear after copied caches are loaded, preserve the originals. Where the build supports an isolated cache location, compare the same scene, save and settings with an empty cache and record both results. Record the old and new build versions, executable checksums, game serial/version, GPU/driver, copied folder names and relevant cache-loading messages. A copied-cache report alone does not establish that the cache caused the fault. Do not attach game, shader or driver-cache payloads. See [reporting a problem](Testing-and-Known-Issues#reporting-a-problem).

The [game's cache observations](Game-Demons-Souls#shader-preparation-and-cache-observations) distinguish completed encounter-cache results from the newer, incomplete experimental preparation attempt. No full-preparation, fullscreen-performance or warm-restart improvement is established for that newer executable.

The [later experimental attempt](Game-Demons-Souls#later-experimental-preparation-stopped--2026-10-10) was stopped before full preparation finished. Both local on-demand attempts ended normally. The later replay reached Nexus, confirmed by the tester, in a maximized window with borders and preserved partial data, but remained laggy after warming. Actual client/render dimensions and any performance or warm-restart improvement remain unverified. Further live testing awaits implemented and verified improvements. These observations are not a new public-source feature; follow the options documented for your actual build.

## Understanding shader preparation

### Comparing preparation times

Chen's release notes give the following approximate preparation times. These are reports from another fork, not measurements of this fork's public source or the unfinished local evaluation:

| External release | Reported at 22 CPU threads | Reported at 8 CPU threads |
| --- | --- | --- |
| [v20261010](https://github.com/chenxiao07/KytyPS5/releases/tag/v20261010) | 45 minutes | 2 hours |
| [v20261010b](https://github.com/chenxiao07/KytyPS5/releases/tag/v20261010b) | 55 minutes | 2.5 hours |

The later release also reports broader indirect-draw vertex and recorded-specialization preparation. Different coverage, source versions, graphics drivers and existing caches can change the amount of work. The release notes' CPU-thread counts do not specify a complete worker configuration. These figures therefore do not establish a matched comparison, a local completion estimate or a measured scheduling improvement.

### Shader inputs and complete pipelines

Preparing shader inputs does not finish every GPU-specific pipeline. As a general engine example, Unity documents [build-time shader compilation](https://docs.unity3d.com/Manual/shader-compilation.html) separately from [driver preparation at runtime](https://docs.unity3d.com/Manual/shader-loading.html), which can still cause a first-use stall. This does not describe Demon's Souls' proprietary engine.

Full preparation moves known work before gameplay. Preparing only a recorded scene or some inputs can shorten the initial wait while leaving compilation for later encounters. Background work also consumes resources: [Epic's pipeline precaching documentation](https://dev.epicgames.com/documentation/unreal-engine/pso-precaching-for-unreal-engine) distinguishes complete pipeline readiness from shader-only readiness and tracks work that finishes too late. These are explanatory examples, not additional features established in this fork.

For a useful timing report, record the exact release, game version, GPU/driver, preparation scope, worker settings, cache reuse and completed wall time. Preserve compatible caches according to that build's documented identity checks. New states can still require compilation; no fixed duration, complete unseen-state coverage or gameplay frame rate is established here.
