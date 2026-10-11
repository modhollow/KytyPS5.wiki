# KytyPS5 — Demon’s Souls

KytyPS5 is a PS5 emulator. This fork focuses on Demon’s Souls, with Windows build and launch instructions, controller configuration, and shader/cache documentation.

**Development and testing focus: Demon’s Souls only.**

[Source code](https://github.com/modhollow/KytyPS5) · [Releases](https://github.com/modhollow/KytyPS5/releases) · [Report a bug](https://github.com/modhollow/KytyPS5/issues/new/choose)

## Build and boot

1. **Install the Windows emulator:** follow the [package installation steps](Installation-and-Boot#published-windows-package), or [build from source](Installation-and-Boot#build-the-available-windows-source).
2. **Add your game copy:** use the [Demon’s Souls game-directory layout](Installation-and-Boot#2-prepare-your-game-directory).
3. **Launch the game:** follow the [launcher steps](Installation-and-Boot#3-boot-through-the-launcher) or the [PowerShell launch command](Installation-and-Boot#4-boot-from-powershell).

## Project and source credits

[modhollow/KytyPS5](https://github.com/modhollow/KytyPS5) is a fork of [KytyPS5/KytyPS5](https://github.com/KytyPS5/KytyPS5), based on the original [InoriRus/Kyty](https://github.com/InoriRus/Kyty) project. [Chen’s KytyPS5 fork](https://github.com/chenxiao07/KytyPS5) is the primary implementation reference for this project’s Demon’s Souls work.

The [sources and credits inventory](Sources-and-Credits) identifies the source snapshots used, inherited shadPS4 code, additional reference repositories, dependencies and license notices.

## Wiki guides

| Page | What it contains |
| --- | --- |
| [Installation and boot](Installation-and-Boot) | Windows requirements, build/install commands, game files, launcher and PowerShell setup |
| [Demon’s Souls](Game-Demons-Souls) | Game version, hardware/configuration and dated run records |
| [Game status](Game-Status) | Recorded game progression and compatibility summary |
| [Testing and known issues](Testing-and-Known-Issues) | Test results, unresolved problems, source/release status and the issue-report template |
| [Sources and credits](Sources-and-Credits) | Chen, Kyty and shadPS4 provenance, reference projects, pinned revisions and licenses |
| [Revision history](Revision-History) | Documentation changes and published-version notes |

## Report a problem

Use [this fork’s GitHub issue form](https://github.com/modhollow/KytyPS5/issues/new/choose). Include the version or commit, game version, CPU/GPU/driver, settings and steps to reproduce. The [reporting guide](Testing-and-Known-Issues#reporting-a-problem) provides the full checklist and a copyable template.
