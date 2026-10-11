# Testing and known issues

Last updated: **2026-10-11**.

## Available source and releases

[Demon’s Souls preview 1](https://github.com/modhollow/KytyPS5/releases/tag/v0.3.0-demons-souls-preview.1) is this fork’s first custom Windows release. Its [tested source `635289e8`](https://github.com/modhollow/KytyPS5/tree/635289e89b89bb689ecc48779c139b3f4d97748e) includes the complete Chen integration and general controller, cache, memory and build corrections. Windows x64, corresponding source with pinned dependencies and notices, and SHA256SUMS are provided together. Follow [installation and boot](Installation-and-Boot).

The complete [Chen source scope](Sources-and-Credits#chen-implementation-scope) includes the original 75aa4b9e snapshot and eight later commits through e019e72d. The public vibration-intensity slider predates this update. Controller regression tests and intensity 100 in the profile do not establish a new physical-vibration observation in this preview. Earlier local physical feedback is kept in the [historical run record](Game-Demons-Souls#indoor-hub-and-confirmed-controller-feedback--2026-10-10).

## Latest completed gameplay test

This section describes the **published preview 1**. The newer unreleased fullscreen checkpoint is recorded separately below.

The exact preview build reached the title, main menu, Continue/Continue Offline, and **Nexus** with Demon’s Souls **PPSA01341 version 01.007.000** on an **RTX 5080, driver 591.86**. Screenshot comparisons verified **player movement and camera response**. The test ran **604.662 seconds** and ended through a normal close request at its planned limit: exit 0, no device loss, no forced game cleanup.

The measured game client remained a **fixed 1280×720 bordered window**. A maximize request did not enlarge it. This measures the client window, not the guest’s internal raster. The test used fresh matching caches, on-demand recording, prefetch disabled, vibration intensity 100, and the supplied fog/culling overrides. Cold startup and Continue took minutes while pipelines compiled. See the [preview run record](Game-Demons-Souls#preview-1-test--2026-10-11).

## Local fullscreen test — 2026-10-11

A newer **unreleased local candidate** was tested with Demon’s Souls PPSA01341 version 01.007.000 on an RTX 5080, NVIDIA driver 591.86 and Ryzen 7 7800X3D. The captured client was **1920×1080 in borderless desktop fullscreen**. This confirms the window extent; internal rendering resolution remains unverified. These results do not change preview 1’s measured configuration or certify its fullscreen behavior.

The first run, using fresh application caches, remained at the Bluepoint screen and closed normally after 498.290 seconds. A second run with the same executable, initial save and application-cache directory passed that screen and visibly reached Nexus character/world/HUD. It closed normally on request after 557.781 seconds. Both returned exit 0 without reported device loss. Neither used a full precompile; the host-global driver cache was not cleared.

The restart loaded 149 recorded shader inputs, 144 pipeline recipes and both application-managed driver-cache files. On exit it recorded 888 inputs and 803 recipes. These are loaded/saved counts, not counts of successful cache hits. The second run reached more content, so its duration is not a matched loading-speed comparison. New-content pipeline creation still included a synchronous compute creation span of 22.6 seconds and a coarse compile-associated frame pause of 47.4 seconds. Those spans include work and waits; no exclusive driver-compiler time or stable gameplay FPS is established. The earlier Bluepoint stall persisted after compilation stopped, and its cause remains unresolved.

Boletarian Palace 1-1 entry is prepared in a separate test-save copy with a valid checksum. It has **not been launched or verified** in this checkpoint. Original saves are preserved. A repeatable same-area stand/walk/camera test and warmed restart are needed before claiming a performance improvement.

### GPU-assisted shader translation

GPU execution of a new batched guest decoder or translator is a research option. The existing compiler cannot simply be moved by a setting. Vulkan performs native compilation/linking through pipeline creation; device-generated commands bind pipelines or shader objects already available in execution sets. From these API contracts, there is no standard device-side command that invokes the vendor pipeline compiler for arbitrary new guest shaders. See [shader modules](https://docs.vulkan.org/tutorial/latest/03_Drawing_a_triangle/02_Graphics_pipeline_basics/01_Shader_modules.html) and [device-generated commands](https://docs.vulkan.org/features/latest/features/proposals/VK_EXT_device_generated_commands.html).

The useful GPU prototype would compare synthetic CPU/GPU decode results and include upload, synchronization and readback cost. Persistent compatible caches and finer attribution of cache lookup, translation, layout work and driver creation remain necessary. [Shader-module identifiers](https://docs.vulkan.org/features/latest/features/proposals/VK_EXT_shader_module_identifier.html) can avoid regenerating SPIR-V on compatible driver-cache hits, with normal compilation fallback on a miss; support and integration have not been verified in this candidate. No GPU compiler or measured benefit is available in preview 1 from this research.

## Known limitations

The table below describes the published preview 1; the separate local candidate is scoped above.

| Area | Verified result | Remaining limits |
| --- | --- | --- |
| Progression | Title, main menu, Continue Offline and Nexus; movement and camera response | Combat, other areas, campaign progress and sustained traversal unverified |
| Loading and performance | Cold startup and Continue took minutes compiling pipelines | No stable gameplay FPS, complete frame distribution, matched improvement or warm-restart benefit established |
| Rendering | Nexus character, HUD and world visible | Shader-table binding and image-set refusal messages remain; complete rendering correctness, earlier flicker and cutscene-transition failures not proven fixed |
| Display | Fixed1280×720 bordered client confirmed | Maximize did not enlarge the tested client; fullscreen and internal raster dimensions unverified |
| Controller feedback | Controller regression checks pass; intensity 100 configured | No fresh physical feedback observed in the preview; rumble, waveform haptics, adaptive triggers, speaker output and latency need separate testing |
| First use and caches | Matching fresh cache used for direct game test; on-demand profile supplied | Complete script-first-use timing, complete offline coverage, cross-version reuse and measured cache-hit/warm benefit unverified |
| Build/package checks | Windows: 14 targets, 12 tests and installation; Linux: 15 targets and 14 tests; five GPU groups; isolated CLI/Qt startup | Linux gameplay, other drivers/GPUs and normal interactive Qt quit unverified; hidden Qt check used a controlled stop. The hosted macOS build failed at an unsupported memory-test identifier; no macOS package is supplied |
| Reconstruction/frame generation | No verified enabled backend or measured benefit in this preview | No DLSS or frame-generation performance claim |

The [hosted macOS build](https://github.com/modhollow/KytyPS5/actions/runs/38121734437/job/114417695832) configured successfully, then failed compiling PageManagerTests.cpp because MAP_FIXED_NOREPLACE was undeclared. Later test and packaging steps were skipped. This is separate from the completed local Windows and Linux checks; it is a recorded build failure, with no macOS compatibility claim.

The title-screen readings varied from 1–60 FPS; a cinematic 60 FPS sample does not establish gameplay 60 FPS. A newly viewed scene still showed low readings. The direct game launch did not measure the full first-use launcher preparation route. A menu, screenshot, save checksum or subset of tests cannot establish full playability.

Earlier experimental results remain in [recorded runs](Game-Demons-Souls#recorded-runs). The 400.631-second historical Nexus replay remained laggy after warming; its thresholded logs omit faster frames and precise movement timestamps. It is separate from this released preview’s test. Earlier physical vibration belongs to the earlier controller-feedback build, with channel/trigger attribution unverified.

## Understanding cache reuse reports


Successful pipeline reuse and its effect on gameplay still require measurements for the preview build. Existing logs and bounded cache experiments do not establish successful reuse for every requested pipeline or a reduction in Nexus movement stutters.

Loaded entry counts, bytes on disk and saved shader recordings show that data is available or was written. They are not counts of successful in-game cache hits. Repeated shader or program labels also do not establish that the complete requested pipeline state was identical. The current records do not provide that per-request mapping.

Compilation scope durations can include work and waits; they do not isolate the cause of each pause. Separate loading from controllable gameplay and record timestamps for repeated movement or camera actions. Thresholded slow-frame logs omit faster frames, so they cannot supply average FPS or a complete frame-time distribution.

For a reuse report, identify the exact executable/version, game version, GPU/driver, settings and whether the same data was reused on restart. Repeat the same location and actions before comparing results. Distinguish actual reported cache hits, when your build exposes them, from entries loaded or files saved. Follow your build's documented options and preserve original saves and caches.

## Repeating a comparison

Record the executable/version, game serial/version, GPU and driver, output resolution, presentation mode and relevant validation settings. For a cache comparison, repeat the same location and actions, distinguishing first encounter from restart with the same caches. Keep original saves backed up and use separate copies for area tests.

Measure frame times during controllable gameplay. Introductory-screen FPS and cache file size are useful observations, but do not establish performance in a map. Report visual progression, controller input and audio alongside any crash or hang result. When a test is stopped manually or by a deadline, identify that termination separately from an emulator crash.

## Reporting a problem

Use [GitHub Issues in modhollow/KytyPS5](https://github.com/modhollow/KytyPS5/issues) for reports about a published version of this fork. Search for an existing report first and add new reproduction details there when appropriate.

Include:

1. Published version/tag or commit and executable checksum if available.
2. Game title, serial and game version.
3. Operating system, CPU, GPU and driver version.
4. Resolution, relevant settings, cache state and whether the save is new or existing.
5. Steps to reproduce, expected behavior and the furthest point reached.
6. Whether the process crashed, hung, was closed manually or stopped at a test deadline.
7. A short diagnostic excerpt with the relevant failure and preceding messages.

Review diagnostic attachments for personal paths and credentials before posting. Do not upload game files, system modules, extracted shaders, keys, saves or driver caches. A report can describe the save’s progression state without distributing the save itself.

### Copyable report template

Open the [GitHub game report form](https://github.com/modhollow/KytyPS5/issues/new?template=kytyps5-game-emulation.yaml). If the form has no separate field for a detail below, put it in **Extra notes**. Copy this template to keep the information together. For unavailable or irrelevant values, write `Unknown` or `Not applicable` and explain why.

```markdown
### Build and game
- Emulator repository / download link:
- Release tag or source commit:
- Executable SHA-256, if available:
- Game title, serial and installed game version:
- Last working / first broken build, if known:

### Test environment
- OS version and architecture:
- CPU; GPU and driver; RAM / VRAM:
- Output dimensions; window/fullscreen; presentation mode:
- Validation, patches and other changed settings:
- First encounter or warm restart; precompile status and cache origin:
- New Game or Continue; location and progression state:
- Controller model, USB/Bluetooth, intensity and observed feedback, if relevant:

### Reproduction and result
1. Start the listed build with the settings above.
2. Follow these steps:
3. Expected result:
4. Actual result and furthest point reached:
- Frequency and duration:
- How the session ended; exit code / device loss, if known:

### Diagnostics
- First relevant error and preceding messages, with personal data removed:
- Reviewed log / screenshot / video, or why diagnostics are unavailable:
- Related public report links and additional context:
```

Describe what you observed separately from a suspected cause. For controller reports, say what you physically felt; ordinary rumble, waveform haptics, triggers and speaker output need separate descriptions when known. For performance reports, identify introductory screens versus controllable gameplay, and distinguish first-encounter compilation from a warm restart. Preserve original saves and caches; describe their state without uploading them.

For a feature or documentation request, explain the problem or use case, the desired result, alternatives tried and relevant build/game context. Keep each report focused on one problem so its reproduction and resolution can be tracked clearly.

Public reports are tracked on GitHub. Release notes will link public reports when a published change addresses them.
