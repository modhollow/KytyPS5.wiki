# Demon’s Souls

Last updated: **2026-10-10**.

For setup and launch commands, see [installation and boot](Installation-and-Boot).

The latest recorded unreleased experimental replay rendered **Outpost Passage**, with the character and HUD. The tester confirmed movement and camera control, but reported below 10 FPS while moving, up to 40 while stationary, and black flickering. The session ended normally when closed. This proves a controllable scene was reached, while stable gameplay, other areas and campaign completion remain unverified. The earlier post-cutscene black-screen reproduction has not been proven fixed.

## Tested configuration

| Item | Recorded value |
| --- | --- |
| Game | Demon’s Souls, PS5 |
| Serial / version | `PPSA01341` / `01.007.000` |
| Test platform | Windows 11 |
| CPU | AMD Ryzen 7 7800X3D |
| GPU / driver | NVIDIA RTX 5080 / 591.86 (`32.0.15.9186`) |
| Compiler / configuration | clang-cl 19.1.5, Release with interprocedural optimization |
| Recorded output | 1280×720 for earlier opening/play sessions; 1920×1080 for later Nexus-fog and Outpost replays; Mailbox presentation |
| Other recorded settings | English US, AMD CPU compatibility patches, Windows red-zone protection, shader validation enabled |
| Data isolation | Separate test save, configuration and cache directories |
| Experimental source basis | [Chen snapshot `75aa4b9e`](https://github.com/chenxiao07/KytyPS5/tree/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9); see [source provenance](Sources-and-Credits) |

**Early tests now use 1280×720**, following the latest testing preference. The run history identifies each session’s actual output dimensions. Window dimensions do not establish the game’s internal raster resolution or guarantee a reduction in GPU workload. This hardware identifies the tested configuration; it does not establish minimum system requirements.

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

This is an unresolved progression failure. A normal process exit does not demonstrate successful gameplay, and the available observations do not establish whether shader compilation, guest logic, rendering or another subsystem caused the black screen. The later copied-save replay below follows a different entry path and does not prove that this original transition was corrected.

### Experimental Nexus-fog replay — 2026-10-10

A copied-save replay at **1920×1080** displayed a fog-loading screen, without verified controllable area access. The session lasted approximately 207 seconds and was closed manually, with exit code 0 and no recorded device loss. Long frames were heavily attributed to compilation, including synchronous pipeline creation lasting approximately 30 seconds. Its displayed FPS could remain stale during long frames.

The replay used the same experimental executable digest above, warm caches and an isolated save copy. Cache coverage grew from 893 inputs/796 recipes to 960 inputs/859 recipes. This is additional encounter coverage, rather than a complete preload or a solution to the prior progression failure.

### Controllable Outpost Passage replay — 2026-10-10

The same locally compiled experimental executable was replayed at **1920×1080**, reusing the 960-input/859-recipe encounter set in a fresh save/configuration/cache directory. Outpost Passage rendered with the character and HUD. The tester confirmed movement and camera control, reporting **below 10 FPS while moving**, **up to 40 while stationary**, and **black flickering**. The approximately 269-second session ended when closed manually: exit code 0, no automated cutoff and no recorded device loss.

The intended Nexus save fixture led to Outpost Passage. A valid save checksum therefore did not prove the selected destination or story flags. Nexus traversal and the other world-entry copies remain unverified. The moving and stationary intervals were not marked for a controlled comparison; the reported rates should not be read as a repeatable performance benchmark.

Pipeline compilation continued in the world scene. One approximately 9.397-second logged frame attributed 9.364 seconds to compilation; a later 6.362-second frame attributed 6.156 seconds to compilation. The cache grew to 1,338 inputs and 1,182 recipes. These observations show compilation contributes to some pauses; they do not establish the cause of every frame-rate drop or flicker.

## Shader preparation and cache observations

| Stage | Observation | What it establishes |
| --- | --- | --- |
| Seed discovery | 20,141 programs and 53,522 pipeline recipes discovered in 79 seconds | Discovery completed; full static-input validation was interrupted |
| Restart after the first run | 160 shader inputs and 156 recipes loaded | A previously encountered subset persisted across restart |
| End of the play session | 893 inputs and 796 pipelines saved | More encountered inputs were recorded |
| Driver-cache output | 54,854,232 cache bytes and 28,010,599 table-cache bytes saved | Cache output was written; successful reuse for every pipeline is unverified |
| Later Outpost replay | Started with 960 inputs/859 recipes; ended with 1,338 inputs/1,182 recipes | New world-scene encounters still required compilation; full preload remains unverified |

One cold compute-pipeline compilation took approximately 2,361 ms. A later play-session compute compilation still took approximately 1,044 ms. Long shader and driver-pipeline compilations therefore remain an observed source of stalls. Persistence alone does not prove a measured cold-versus-warm improvement or explain the progression failure.

The discovery counts do not imply full shader coverage across every map, effect or game state. Cache behavior depends on GPU, driver, build and shader inputs. Full offline driver-pipeline preloading has not been verified. No extracted shaders or cache files are attached to this wiki.

## Remaining coverage

Stable sustained gameplay, Nexus traversal, other areas, campaign progression and completion remain unverified. A separate controller-feedback candidate has focused regression evidence, but actual guest-driven physical feedback, complete acceptance and release availability remain pending. Standard rumble, DualSense waveform haptics, adaptive triggers and speaker output require separate verification; a software pass alone cannot prove sensation in-game. Save-copy tools can prepare a map position, but a valid checksum does not establish story flags, unlocks or actual playability.

DLSS reconstruction and frame generation are being investigated separately. The tested executable does not have an enabled Streamline backend, and no DLSS performance benefit has been verified. Generated display frames must not be presented as guest gameplay/simulation FPS. Reduced-fog testing is prepared but has no completed result in this record, so no fog-related performance improvement is claimed.

See [testing and known issues](Testing-and-Known-Issues) for current limitations and [sources and credits](Sources-and-Credits) for the code and tooling used. These results describe an unreleased experiment; consult [GitHub Releases](https://github.com/modhollow/KytyPS5/releases) for any subsequently published and verified version.
