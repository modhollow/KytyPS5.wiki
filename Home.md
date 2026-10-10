# KytyPS5 — Demon’s Souls

This wiki documents Demon’s Souls testing and source references for [modhollow/KytyPS5](https://github.com/modhollow/KytyPS5), a fork of [KytyPS5/KytyPS5](https://github.com/KytyPS5/KytyPS5).

**Latest recorded result, 2026-10-10:** an unreleased experimental build rendered Outpost Passage with the character and HUD; the tester confirmed movement and camera control. Performance was reported below 10 FPS while moving and up to 40 while stationary, with black flickering. This is limited controllable gameplay with serious performance/rendering problems. The earlier post-cutscene black screen remains unresolved; stable gameplay and campaign completion are unverified.

The public fork currently contains upstream source at [`1cfb9522`](https://github.com/modhollow/KytyPS5/commit/1cfb9522a338661bb72e45af40792688522485ba). It does **not** contain the experimental integration described in these test results. No custom version or binary release has been uploaded. Updated versions will be published after build, regression and game verification; publication will include source references and checksums.

| Page | Contents |
| --- | --- |
| [Installation and boot](Installation-and-Boot) | Availability, Windows build/install, game layout, launcher and command-line launch |
| [Demon’s Souls](Game-Demons-Souls) | Tested version, hardware, settings, run history and shader/cache observations |
| [Game status](Game-Status) | Compact compatibility summary and limits |
| [Sources and credits](Sources-and-Credits) | Repositories used, pinned source revisions, reference-only projects and license notices |
| [Testing and known issues](Testing-and-Known-Issues) | Progression, stutter, controller feedback, area coverage and useful bug reports |
| [Revision history](Revision-History) | Dated documentation changes and published-version notes |

Report problems with a published version in [this fork’s GitHub Issues](https://github.com/modhollow/KytyPS5/issues). Include its version or commit, game serial/version, hardware, settings and reproduction steps. See the [reporting guide](Testing-and-Known-Issues#reporting-a-problem) before attaching diagnostics.

Start with [installation and boot](Installation-and-Boot) to prepare the emulator and add your own game copy. Game files, system software, shaders extracted from games, saves and driver-cache payloads are not distributed by this wiki. Tests use a legally obtained game copy. For general build instructions, consult the [repository README](https://github.com/modhollow/KytyPS5/blob/main/README.md).
