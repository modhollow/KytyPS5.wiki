# Sources and credits

This inventory records source snapshots examined on **2026-10-10** and retained in the **2026-10-11** preview. Pinned links identify the audited version even if a repository’s default branch moves. Credit for a reference project does not mean its complete current source was imported.

## Foundation and direct source inputs

| Repository | Role | Source used |
| --- | --- | --- |
| [KytyPS5/KytyPS5](https://github.com/KytyPS5/KytyPS5) | Public parent and ongoing project | The original [modhollow fork](https://github.com/modhollow/KytyPS5) was created at [`1cfb9522`](https://github.com/KytyPS5/KytyPS5/tree/1cfb9522a338661bb72e45af40792688522485ba). An earlier [`307fdcf7`](https://github.com/KytyPS5/KytyPS5/tree/307fdcf7ad5d9d15b5966288fcc598ac9dbca188) snapshot was also used in the local test lineage. |
| [chenxiao07/KytyPS5](https://github.com/chenxiao07/KytyPS5/tree/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9) | Primary Demon’s Souls implementation and direct runtime/tooling source for preview 1 | Snapshot `75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9`: renderer, shaders, memory paths, shader seeds/precompiler, cache handling and local tools. The complete implementation and eight later commits through e019e72d are included in preview 1. See [source and release status](Testing-and-Known-Issues#available-source-and-releases). |
| [InoriRus/Kyty](https://github.com/InoriRus/Kyty) | Original project foundation | KytyPS5 derives from the original Kyty project. Its MIT copyright/license notice is retained in [LICENSES/Kyty-MIT.txt](https://github.com/modhollow/KytyPS5/blob/635289e89b89bb689ecc48779c139b3f4d97748e/LICENSES/Kyty-MIT.txt). |
| [shadps4-emu/shadPS4](https://github.com/shadps4-emu/shadPS4) | Inherited implementation and reference credit | The Chen [red-zone patcher](https://github.com/chenxiao07/KytyPS5/blob/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9/src/loader/redZonePatcher.cpp) and [fault-processing shader](https://github.com/chenxiao07/KytyPS5/blob/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9/src/graphics/host_gpu/shaders/fault_buffer_process.comp) retain shadPS4 copyright/SPDX headers. Its [README](https://github.com/chenxiao07/KytyPS5/blob/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9/README.md) also credits memory-model and AVPlayer references. |

## Chen implementation scope

The released source is [635289e8](https://github.com/modhollow/KytyPS5/tree/635289e89b89bb689ecc48779c139b3f4d97748e); [preview 1](https://github.com/modhollow/KytyPS5/releases/tag/v0.3.0-demons-souls-preview.1) provides the matching Windows and corresponding-source packages.

Chen’s fork is the primary implementation reference for this project’s Demon’s Souls work. Preview 1 retains its complete runtime, tooling and test sources at the pinned `75aa4b9e` snapshot, plus the eight later commits below and the documented general corrections.

The [newer Chen snapshot `e019e72d`](https://github.com/chenxiao07/KytyPS5/tree/e019e72d051e856031fc5bd0472838116bd2afe1) contains [eight further commits](https://github.com/chenxiao07/KytyPS5/compare/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9...e019e72d051e856031fc5bd0472838116bd2afe1), affecting ten files: scheduling, table and draw prefetch, buffer uploads, deferred table variants, image reuse, profiling controls and scene-node handling.

The source inventory covers the complete coherent Demon’s Souls integration, including runtime/tooling, dependencies and original component notices. [Testing and Known Issues](Testing-and-Known-Issues#available-source-and-releases) records its current verification and publication status separately from these source credits.

## Additional repositories examined

| Repository / pinned revision | Audited subject | Import status |
| --- | --- | --- |
| [Supermedo/KytyPS5-SuperMedo — b5267712](https://github.com/Supermedo/KytyPS5-SuperMedo/tree/b526771225cab6fa904026e888c66e904fb21977) | Portable packaging, game-version compatibility and shader preparation for `PPSA01341` v`01.007.000` | Reference audit; no separate direct import established |
| [Jetsku/KytyPS5 — f9e19582](https://github.com/Jetsku/KytyPS5/tree/f9e19582f0deac0d1226a7ce3faae30a9ab408ab) | U59 shader/renderer, queue and memory work; [change notes](https://github.com/Jetsku/KytyPS5/blob/f9e19582f0deac0d1226a7ce3faae30a9ab408ab/docs/CHANGES-U59.md) | Reference audit; no separate direct import established |
| [TarkusR/KytyPS5 — 8a680492](https://github.com/TarkusR/KytyPS5/tree/8a68049272ff327d3e3d00ef8702b0f9c3c42cc8) | Demon’s Souls shader work, including texture-table indexing using readfirstlane records | Reference audit; no separate direct import established |

These projects can share older source history. The import status records evidence for the particular snapshots above, rather than a claim that no code from a shared ancestor exists. Performance or compatibility reported by another maintainer is not a result measured on the hardware documented in this wiki.

## Identifiable Chen tooling

The preview source includes [static shader seeds](https://github.com/chenxiao07/KytyPS5/blob/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9/src/local/static-seeds.cpp), the [shader precompiler](https://github.com/chenxiao07/KytyPS5/blob/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9/src/local/shader-precompile.cpp), and [pipeline/warmup cache runtime](https://github.com/chenxiao07/KytyPS5/blob/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9/src/graphics/host_gpu/renderer/pipeline/pipelineCache.cpp). Their imported contents were checked against the pinned snapshot.

The [static-precompile documentation](https://github.com/chenxiao07/KytyPS5/blob/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9/tools/local/static-precompile/README.md) describes source-side shader preparation. The [Demon’s Souls save-copy tool](https://github.com/chenxiao07/KytyPS5/blob/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9/tools/local/demons-souls-save.py) validates a source checksum and writes changed map/position/checksum fields to a copied save tree. Those references identify the tooling; they do not certify every prepared shader, save or map as usable.

## Related mechanisms already in upstream source

These upstream implementations were present in the audited `307fdcf7` snapshot. Their presence does not establish byte-for-byte equivalence with the Chen implementation or complete in-game parity.

| Mechanism | Upstream source commit | Chen comparison commit |
| --- | --- | --- |
| APR file-ID collisions: resolved-path identity and monotonically assigned IDs | [e43aadf7](https://github.com/KytyPS5/KytyPS5/commit/e43aadf75f277584074e531704190668e878b287) | [3248e372](https://github.com/chenxiao07/KytyPS5/commit/3248e3726eec950cc270b6d0302e66e225cafd8a) |
| ATRAC9 partial RIFF handling | [e40438f9](https://github.com/KytyPS5/KytyPS5/commit/e40438f95e7a1765d6c37d244c97350701cf4eae) | [f203d0f3](https://github.com/chenxiao07/KytyPS5/commit/f203d0f3aad4c5ca0887a20900a88fdf3d0f7625) |
| First-order ambisonics object mixing and gain validation | [c86c8b4d](https://github.com/KytyPS5/KytyPS5/commit/c86c8b4d9333a766cc8c4495f89f893bf35e6199) | [c2b48aeb](https://github.com/chenxiao07/KytyPS5/commit/c2b48aeb0c851458b9a80990265ed529add2f5da) |
| Indirect draw start-instance SGPR handling | [9f83fd5f](https://github.com/KytyPS5/KytyPS5/commit/9f83fd5f0ca23d1e968340f4f67b3113040158b9) | [3b351932](https://github.com/chenxiao07/KytyPS5/commit/3b351932d9f95446ddb49512be5ec649a5cd1b1d) |

Audio downmix equivalence and rendered-object coverage still need focused verification.

## Dependencies and notices

The preview’s dependency inputs include:

- [SDL2 — 4b69833b](https://github.com/libsdl-org/SDL/tree/4b69833bc54abf3dd3288d4aa7afbba527775e5b).
- [shadPS4 ext-ffmpeg-core — 94dde08c](https://github.com/shadps4-emu/ext-ffmpeg-core/tree/94dde08c8a9e4271a93a2a7e4159e9fb05d30c0a).
- [Tracy — 05cceee0](https://github.com/wolfpld/tracy/tree/05cceee0df3b8d7c6fa87e9638af311dbabc63cb).

The preview uses SDL2. Its corresponding-source asset supplies 23 component archives,19 port inputs and 196 license notices, including FFmpeg7.1.1 and Qt qtbase/qtsvg 6.10.3 sources. Other declarations appear in the pinned [.gitmodules](https://github.com/chenxiao07/KytyPS5/blob/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9/.gitmodules) and component notices.

KytyPS5 retains its [GPL version 2 license](https://github.com/modhollow/KytyPS5/blob/635289e89b89bb689ecc48779c139b3f4d97748e/LICENSE), original Kyty MIT notice and component-specific notices. Chen’s pinned source includes its [license](https://github.com/chenxiao07/KytyPS5/blob/75aa4b9e5efa72d20b825afd93718ccfc1cc4fe9/LICENSE). Existing copyright and SPDX notices remain attached to the respective source files. This credit inventory supplements those notices.

## Preparation documentation references

The [preparation explanation](Installation-and-Boot#understanding-shader-preparation) cites Chen's [v20261010](https://github.com/chenxiao07/KytyPS5/releases/tag/v20261010) and [v20261010b](https://github.com/chenxiao07/KytyPS5/releases/tag/v20261010b) notes for externally reported timings and changed coverage. These release references do not replace the direct-source snapshot recorded above or establish that either release was imported or published here.

[Unity's shader compilation](https://docs.unity3d.com/Manual/shader-compilation.html) and [shader loading](https://docs.unity3d.com/Manual/shader-loading.html), and [Epic's pipeline precaching](https://dev.epicgames.com/documentation/unreal-engine/pso-precaching-for-unreal-engine), provide general explanations of build-time variants, GPU-specific preparation and first-use/background costs. They are documentation references, not additional code imports or evidence of Demon's Souls' proprietary engine implementation.
