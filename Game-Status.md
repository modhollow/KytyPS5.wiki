# Game status

Last updated: **2026-10-10**. These are results from the listed local test build, rather than compatibility claims for every KytyPS5 version.

| Game | Tested version | Furthest observed progress | Current limitation |
| --- | --- | --- | --- |
| [Demon’s Souls (PS5)](Game-Demons-Souls) | `PPSA01341`, `01.007.000` | Outpost Passage rendered with character/HUD; movement and camera confirmed in an unreleased experimental integration | Below 10 FPS while moving and up to 40 stationary by tester report, black flickering; earlier post-cutscene failure unresolved |

The experimental build has outstanding regression failures and has not been uploaded to this fork. The public `main` branch initially matches upstream [`1cfb9522`](https://github.com/modhollow/KytyPS5/commit/1cfb9522a338661bb72e45af40792688522485ba); it has no recorded local Demon’s Souls result here. A separate earlier local baseline stopped before its first rendered frame. See the [run history](Game-Demons-Souls#recorded-runs) for the distinction.

Introductory-screen telemetry around 55–60 FPS is not a gameplay benchmark. The Outpost report is also not a controlled moving-versus-stationary benchmark. Nexus traversal, five-world access, stable performance, other GPUs, Linux and macOS remain unverified. Earlier opening/play sessions used 1280×720; later Nexus-fog and Outpost replays used 1920×1080. **Early testing now uses 1280×720**. Historical runs retain their actual settings.
