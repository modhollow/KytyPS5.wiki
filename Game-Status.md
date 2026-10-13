# Game status

Last updated: **2026-10-13**. Results apply to the listed build and hardware.

| Game | Tested release/game | Verified progress | Remaining limitation |
| --- | --- | --- | --- |
| [Demon’s Souls (PS5)](Game-Demons-Souls) | KytyPS5-v20261013; PPSA01341 version 01.007.000 | 1280×720 windowed with a 15-minute precompile: Continue, fog load and a scripted walk in six areas (Nexus, Boletarian Palace, Shrine of Storms, Tower of Latria, Valley of Defilement, Stonefang Tunnel); 5–11 slow frames per area, worst 0.3–0.5 s (Palace 1.9 s); no crash | First visits outside the precompiled part still compile; fullscreen not re-tested in this release; black windowed 1080p; combat/campaign unverified |

The [KytyPS5-v20261013 run record](Game-Demons-Souls#kytyps5-v20261013-test--2026-10-13) identifies the source, hardware and settings; the [preview 2](Game-Demons-Souls#preview-2-test--2026-10-11) and [preview 1](Game-Demons-Souls#preview-1-test--2026-10-11) records are kept. [Testing and Known Issues](Testing-and-Known-Issues) centralizes release availability, performance and platform limits. Historical local runs are preserved in [recorded runs](Game-Demons-Souls#recorded-runs); their observations do not certify another build or every game area. Introductory-screen FPS is separate from gameplay.

## Separate local development checkpoint — 2026-10-11

An unreleased local candidate reached Nexus character/world/HUD in a measured 1920×1080 borderless fullscreen client after an on-demand restart with the same application caches. The fresh-cache run stayed at Bluepoint; both closed normally without reported device loss. First-use hitches and the earlier stall cause remained unresolved. Boletarian Palace 1-1 was prepared but not launched in that checkpoint. See [the historical scope and limitations](Testing-and-Known-Issues#local-fullscreen-test--2026-10-11). Published-release results remain separate in the table above.

## Parallel loading development checkpoint — 2026-10-12

A newer unreleased 1280×720 windowed candidate reached Gates of Boletaria and Nexus, with movement/camera, Boletaria combat/healing/death/reload, and a fresh-cache Nexus replay of about 29 minutes of mixed play and observation. Normal closes, including one during loading, succeeded without a detected device-loss report. A controlled comparison observed a shorter loading interval with parallel pipeline creation, with driver-cache isolation and capture-cadence limits. First-use pauses, full rendering correctness, stable FPS and campaign coverage remain unresolved. These results do not update the published previews or source; see [the separate development record](Game-Demons-Souls#parallel-loading-development-checkpoint--2026-10-12).
