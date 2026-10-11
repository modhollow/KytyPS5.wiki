# Testing and known issues

Last updated: **2026-10-10**.

## Available source and releases

The public fork contains the parent source at [`1cfb9522`](https://github.com/modhollow/KytyPS5/commit/1cfb9522a338661bb72e45af40792688522485ba). It does not contain the Chen-based integration described in the local test records. No custom source version or binary release has been uploaded yet.

The complete Chen-based Demon’s Souls integration is being prepared for this fork’s first preview release. Its original `75aa4b9e` source and [eight newer commits through `e019e72d`](Sources-and-Credits#chen-implementation-scope) are distinguished from the current public source. The updated integration remains under review and verification; the earlier game results do not establish its gameplay or performance.

The [vibration-intensity setting](https://github.com/modhollow/KytyPS5/blob/1cfb9522a338661bb72e45af40792688522485ba/src/launcher/src/configurationEditDialog.cpp#L150) is already present in the public source. The physical-feedback result below concerns a separate earlier local build, and the newer haptic-sample correction has not been published. An existing slider, observed feedback and a verified correction are different results.

## Latest completed gameplay test

The tester confirmed **Nexus reached** in the latest completed replay on **2026-10-10**. It ran for **400.631 seconds**, ended normally with exit code 0, and reported no device loss. It used a maximized bordered window after requesting 1280×720; the actual client and game-render dimensions were not measured.

Nexus **remained laggy after warming**. The 100-millisecond-thresholded logs contain **76 slow frames**, including a **45.489-second** frame and four slow frames after 300 seconds. Loading and gameplay have no exact movement timestamps, and faster frames are absent from these logs. The figures establish neither average gameplay FPS nor a performance fix. See the [complete Nexus run record](Game-Demons-Souls#nexus-replay-and-unresolved-stutters--2026-10-10).

The earlier indoor-hub identity was uncertain at the time; the later Nexus confirmation is the current progression record. The newer replay supplied no new physical-feedback observation. Further live testing awaits implemented and verified improvements.

## Known limitations

| Area | Observed result | Verification still needed |
| --- | --- | --- |
| Progression | Latest unreleased replay reached Nexus, confirmed by the tester; earlier Outpost movement/camera recorded; post-cutscene black screen remains unresolved | Original transition correction, stable sustained gameplay and campaign progress |
| Stutter | Nexus remained laggy after warming, similar to the previous attempt; compilation-associated slow frames persisted late in the run | Verified improvements and a matched gameplay comparison; thresholded logs are not average FPS or a full frame-time distribution |
| Controller feedback | Tester confirmed vibration working in game on the earlier completed controller-feedback candidate | Full acceptance and release availability; ordinary rumble versus waveform attribution, triggers, speaker output and latency |
| Area testing | Intended Nexus fixture previously reached Outpost; latest replay reached Nexus, confirmed by the tester; earlier hub identity remains historically uncertain | Stable Nexus traversal, other destinations, campaign flags and unlock state; checksum alone does not prove destination |
| Regression acceptance | `scalar_provenance`, `resource_materialization` and direct `lane_local_tests` passed; `resource_tracking` failed on indirect-image mapping | Corrected failure and complete build/test/format verification of a release candidate |
| Cache updates and preparation | A short-folder retry recovered an earlier failed write; a later full preparation attempt was stopped incomplete; both on-demand runs ended normally, but the latest Nexus replay remained laggy after warming | Permanent path correction, complete prepared coverage, compatible-build upgrade and measured rendered-scene/warm-restart comparisons |
| Platform coverage | Windows configuration listed on the [game page](Game-Demons-Souls) | Linux, macOS, other drivers and other GPUs |
| Reconstruction / frame generation | DLSS research is ongoing; no enabled Streamline backend in the tested executable | Matched reconstruction inputs, safe feature integration and measured benefit; display frames and guest FPS kept separate |

The earlier Outpost tester report was below 10 FPS while moving, up to 40 stationary, with black flickering. The earlier 720p controller-feedback run still had movement below 10 FPS, loading lag and random indoor drops, although the tester described it as better than 1080p and improving after warming. Neither report is a controlled performance comparison. That completed run ended normally after approximately 522 seconds when closed manually. Long logged frames demonstrate compilation contributes to some pauses; they do not prove that all low FPS or flicker is compilation. The test supplied `fog_enable=false`, without independent confirmation of its visual effect or a matched fog-related performance result.

Physical sensation was confirmed for that earlier controller-feedback candidate; the newer Nexus replay supplied no new feedback observation. The result does not distinguish ordinary rumble from waveform haptics, and must not be read as verification of adaptive triggers, controller speaker output or a released feature.

A visible opening screen, a valid save checksum or a passing subset of regression tests is insufficient to label the game fully playable. Future version notes will identify the exact build, supported progress and unresolved limits.

## Understanding cache reuse reports

Pipeline reuse remains under investigation in the unreleased local test build. Existing logs and bounded cache experiments do not establish successful reuse for every requested pipeline or a reduction in Nexus movement stutters.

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
