# Testing and known issues

Last updated: **2026-10-10**. The current test results concern an unreleased experimental build. No custom binary release is available from this fork yet.

## Known limitations

| Area | Observed result | Verification still needed |
| --- | --- | --- |
| Progression | Later copied-save replay reached controllable Outpost Passage; earlier post-cutscene black screen remains unresolved | Original transition correction, stable sustained gameplay and campaign progress |
| Stutter | Long compute/graphics pipeline compilations in both first and restarted sessions | Same-area cold/warm comparison and measured frame-time improvement |
| Controller feedback | A separate unreleased candidate has focused software regression evidence | Actual guest-driven physical feedback, full acceptance and release availability; separate rumble/haptics/trigger/speaker tests |
| Area testing | An intended Nexus copy reached Outpost Passage, with movement/camera confirmed | Nexus and other destinations, campaign flags and unlock state; checksum alone does not prove destination |
| Regression acceptance | `scalar_provenance`, `resource_materialization` and direct `lane_local_tests` passed; `resource_tracking` failed on indirect-image mapping | Corrected failure and complete build/test/format verification of a release candidate |
| Platform coverage | Windows configuration listed on the [game page](Game-Demons-Souls) | Linux, macOS, other drivers and other GPUs |
| Reconstruction / frame generation | DLSS research is ongoing; no enabled Streamline backend in the tested executable | Matched reconstruction inputs, safe feature integration and measured benefit; display frames and guest FPS kept separate |

The latest Outpost tester report is below 10 FPS while moving, up to 40 stationary, with black flickering. It is not a controlled motion benchmark. Long logged frames demonstrate compilation contributes to some pauses; they do not prove that all low FPS or flicker is compilation. Reduced-fog testing is prepared, without a completed result recorded here.

A visible opening screen, a valid save checksum or a passing subset of regression tests is insufficient to label the game fully playable. Future version notes will identify the exact build, supported progress and unresolved limits.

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

Public reports are tracked on GitHub. Release notes will link public reports when a published change addresses them.
