# Demon’s Souls

Last updated: **2026-10-10**.

For setup and launch commands, see [installation and boot](Installation-and-Boot).

An unreleased experimental integration renders the opening narration. The tester reached character creation, then encountered a persistent black screen with background audio after cutscenes. The play session ended normally when closed. Progress beyond that transition, sustained controllable gameplay and campaign completion remain unverified.

## Tested configuration

| Item | Recorded value |
| --- | --- |
| Game | Demon’s Souls, PS5 |
| Serial / version | `PPSA01341` / `01.007.000` |
| Test platform | Windows 11 |
| CPU | AMD Ryzen 7 7800X3D |
| GPU / driver | NVIDIA RTX 5080 / 591.86 (`32.0.15.9186`) |
| Compiler / configuration | clang-cl 19.1.5, Release with interprocedural optimization |
| Recorded output | 1280×720, Mailbox presentation |
| Other recorded settings | English US, AMD CPU compatibility patches, Windows red-zone protection, shader validation enabled |
| Data isolation | Separate test save, configuration and cache directories |
| Experimental source basis | [Chen snapshot `75aa4b9e`](https://github.com/chenxiao07/KytyPS5/tree/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9); see [source provenance](Sources-and-Credits) |

Future tests are planned at **1920×1080**. The results below were recorded at **1280×720**. This hardware identifies the tested configuration; it does not establish minimum system requirements.

The experimental integration uses Chen’s coherent runtime, shader tooling and dependency payload. Its results do not establish identical behavior in an unmodified Chen checkout or in the current public fork. The full experimental source has compiled, but a resource-tracking regression remains unresolved and complete release verification is pending.

## Recorded runs

### Earlier local baseline — 2026-10-10

A separate local baseline stopped during startup before its first rendered frame, after approximately 4.56 seconds, with process exit code 321. No device loss was recorded. A failed 2 MiB direct allocation and unresolved NpCppWebApi imports appeared before the exception; neither has been established as the cause.

Executable SHA-256:

```text
F6FABC7374FEA6778B3AD2855F6E950081130C01A12C5633283B81B77B948745
```

This baseline is not the public fork’s current `main`, and its failed boot does not describe that untested public revision.

### Experimental opening run — 2026-10-10

The locally compiled experimental executable rendered the opening narration. The run lasted approximately 307 seconds and ended at a configured test deadline, rather than a recorded crash. No device loss was recorded. Introductory-screen telemetry showed 55 FPS at one capture and approximately 60 FPS earlier; this does not measure sustained gameplay.

Experimental executable SHA-256, also used for the play session below:

```text
2DB7DEB499D32B0F4F21EFFBE399B9D896D1A37CEDD9DAD4DC1C982E9C563041
```

### Experimental play session — 2026-10-10

The same executable was restarted without an automated cutoff, reusing the caches from the opening run. The tester reported completing character creation, with severe and inconsistent frame drops. After cutscenes, the display stayed black while background audio continued; the displayed FPS reached zero. The session lasted approximately 331 seconds and exited with code 0 when closed. No device loss was recorded.

This is an unresolved progression failure. A normal process exit does not demonstrate successful gameplay, and the available observations do not establish whether shader compilation, guest logic, rendering or another subsystem caused the black screen.

## Shader preparation and cache observations

| Stage | Observation | What it establishes |
| --- | --- | --- |
| Seed discovery | 20,141 programs and 53,522 pipeline recipes discovered in 79 seconds | Discovery completed; full static-input validation was interrupted |
| Restart after the first run | 160 shader inputs and 156 recipes loaded | A previously encountered subset persisted across restart |
| End of the play session | 893 inputs and 796 pipelines saved | More encountered inputs were recorded |
| Driver-cache output | 54,854,232 cache bytes and 28,010,599 table-cache bytes saved | Cache output was written; successful reuse for every pipeline is unverified |

One cold compute-pipeline compilation took approximately 2,361 ms. A later play-session compute compilation still took approximately 1,044 ms. Long shader and driver-pipeline compilations therefore remain an observed source of stalls. Persistence alone does not prove a measured cold-versus-warm improvement or explain the progression failure.

The discovery counts do not imply full shader coverage across every map, effect or game state. Cache behavior depends on GPU, driver, build and shader inputs. Full offline driver-pipeline preloading has not been verified. No extracted shaders or cache files are attached to this wiki.

## Remaining coverage

Sustained gameplay, Nexus traversal, other areas, campaign progression and completion remain unverified. Standard controller rumble, DualSense waveform haptics, adaptive triggers and controller speaker output also need separate physical tests. Save-copy tools can prepare a map position, but a valid checksum does not establish story flags, unlocks or actual playability.

See [testing and known issues](Testing-and-Known-Issues) for current limitations and [sources and credits](Sources-and-Credits) for the code and tooling used. These results describe an unreleased experiment; consult [GitHub Releases](https://github.com/modhollow/KytyPS5/releases) for any subsequently published and verified version.
