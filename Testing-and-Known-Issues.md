# Testing and known issues

Last updated: **2026-10-10**. The current test results concern an unreleased experimental build. No custom binary release is available from this fork yet.

## Known limitations

| Area | Observed result | Verification still needed |
| --- | --- | --- |
| Progression | Black screen with audio after character creation and cutscenes | Cause, corrected transition and sustained controllable gameplay |
| Stutter | Long compute/graphics pipeline compilations in both first and restarted sessions | Same-area cold/warm comparison and measured frame-time improvement |
| Controller feedback | Rumble routing exists in the imported runtime | Physical in-game rumble; separate DualSense haptics, trigger and speaker tests |
| Area testing | Source tooling can alter map/position/checksum in a copied save | Actual loading, control, campaign flags and unlock state per area |
| Regression acceptance | `scalar_provenance`, `resource_materialization` and direct `lane_local_tests` passed; `resource_tracking` failed on indirect-image mapping | Corrected failure and complete build/test/format verification of a release candidate |
| Platform coverage | Windows configuration listed on the [game page](Game-Demons-Souls) | Linux, macOS, other drivers and other GPUs |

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
