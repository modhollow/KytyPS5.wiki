# Game status

Last updated: **2026-10-10**. These are results from the listed local test build, rather than compatibility claims for every KytyPS5 version.

| Game | Tested version | Furthest observed progress | Current limitation |
| --- | --- | --- | --- |
| [Demon’s Souls (PS5)](Game-Demons-Souls) | `PPSA01341`, `01.007.000` | Opening narration rendered; character creation reached by tester report in an unreleased experimental integration | Black screen with background audio after cutscenes; sustained gameplay unverified |

The experimental build has outstanding regression failures and has not been uploaded to this fork. The public `main` branch initially matches upstream [`1cfb9522`](https://github.com/modhollow/KytyPS5/commit/1cfb9522a338661bb72e45af40792688522485ba); it has no recorded local Demon’s Souls result here. A separate earlier local baseline stopped before its first rendered frame. See the [run history](Game-Demons-Souls#recorded-runs) for the distinction.

Introductory-screen telemetry around 55–60 FPS is not a gameplay benchmark. No verified performance claim is made for the Nexus, other areas, another GPU, Linux or macOS. Planned 1920×1080 testing does not change the resolution of the recorded 1280×720 runs.
