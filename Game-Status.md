# Game status

Last updated: **2026-10-10**. These are results from the listed local test build, rather than compatibility claims for every KytyPS5 version.

| Game | Tested version | Furthest observed progress | Current limitation |
| --- | --- | --- | --- |
| [Demon’s Souls (PS5)](Game-Demons-Souls) | `PPSA01341`, `01.007.000` | Outpost movement/camera confirmed; a later 720p indoor-hub replay rendered character/HUD/NPCs and confirmed physical vibration in an unreleased local candidate | Movement below 10 FPS, loading stalls and random indoor drops; exact hub name unconfirmed; earlier black flicker and post-cutscene failure unresolved |

The experimental build has outstanding regression failures and has not been uploaded to this fork. The public `main` branch initially matches upstream [`1cfb9522`](https://github.com/modhollow/KytyPS5/commit/1cfb9522a338661bb72e45af40792688522485ba); it has no recorded local Demon’s Souls result here. A separate earlier local baseline stopped before its first rendered frame. See the [run history](Game-Demons-Souls#recorded-runs) for the distinction.

Introductory-screen telemetry around 55–60 FPS is not a gameplay benchmark. Neither the Outpost report nor the later subjective improvement at 720p is a controlled performance comparison. The indoor hub appeared to be Nexus, but its exact identity and traversal coverage remain unconfirmed. Five-world access, stable performance, other GPUs, Linux and macOS remain unverified. Earlier opening/play sessions used 1280×720; subsequent Nexus-fog and Outpost replays used 1920×1080; the latest controller-feedback replay returned to 1280×720. **Early testing now uses 1280×720**. Historical runs retain their actual settings.

Confirmed sensation establishes physical feedback for the last completed gameplay configuration. It does not identify ordinary rumble versus waveform haptics or verify adaptive triggers and speaker output. The candidate still requires complete acceptance and publication verification; no corresponding custom build has been released.

A newer unreleased candidate has a partial [shader-preparation result](Game-Demons-Souls#shader-preparation-and-cache-observations): a short-folder retry recovered one failed cache-writing batch, while full preparation and permanent Windows long-path handling remain unverified. There is no new fullscreen, gameplay or warm-restart performance result for that candidate.

The later experimental known-input preparation was [stopped before completion](Game-Demons-Souls#later-experimental-preparation-stopped--2026-10-10). Its approximately 49-minute elapsed time is an interrupted attempt, not a complete preparation benchmark. The first on-demand attempt ended normally but logged long first-use stalls; a replay is running in a maximized window with borders. Visible area, controls, physical feedback, gameplay performance and warm-restart improvement remain unverified at the replay checkpoint.
