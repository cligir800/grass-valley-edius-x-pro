<h1 align="center">Grass Valley Edius X Pro - Broadcast Timeline Editing Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6f42c1?style=flat" alt="Version 2026"></p>

<p align="center"><i>Grass Valley Edius X Pro - broadcast video editing, timeline workflow, 4K editing, ProRes export, multicam editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Grass Valley Edius X Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://cligir800.github.io/grass-valley-edius-x-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added support for reading and writing 12-bit ProRes 4444 XQ clips on the timeline without a transcode step.
* Improved H.264 export speed by roughly 18 percent on multi-core CPUs with Quick Sync enabled.
* Fixed a crash in the Multicam mode when switching angles past 16 synced sources.
* Reworked the audio mixer panel so per-track fader levels now persist correctly in the project file after reopening.
* Removed the legacy CineForm codec path and consolidated those clips onto the standard native decoder.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 2026.2 | 2026-02-11 | ProRes 4444 XQ, faster H.264 export, multicam fix |
| 2026.1 | 2026-01-14 | Timeline scrubbing rewrite, color picker persistence, GPU queue fix |
| 2025.4 | 2025-11-19 | 8K proxy generation, XML round-trip fixes, loudness meter |
| 2025.3 | 2025-09-30 | Titler layout presets, AAF conformance fixes, audio sync repair |
| 2025.2 | 2025-08-05 | Cold start tuning, nested sequence UI, codec bump |

## Core features

* Cut and assemble broadcast footage on a multi-track Windows timeline.
* Synced multicam editing with angle switching and audio alignment.
* Native codec support for ProRes, DNxHD, XAVC, and AVC-Intra media.
* Color correction tools including scopes, waveform, and vectorscope views.
* Audio mixes with per-track faders, loudness metering, and ducking.
* Export paths for ProRes, H.264, and AAF for inter-app conformance.
* Project archive and restore for moving edits between workstations.

## Migration from previous versions

Edius X Pro 2026 introduces a new project container format, so projects saved in 2025.x open in read-only mode until converted. Timeline effects and the titler now store their settings under the new project XML rather than the old per-user registry keys, which means custom titler presets from 2025.x must be re-exported before they appear in the preset list. The legacy CineForm decoder is gone, so projects referencing those clips will prompt for a clip-level conversion on first open.

Before upgrading, open your current version and use File, Back Up Project to export each active project and preset set to an external drive. Install 2026.2, then run Tools, Import Legacy Presets pointing at that backup folder. Old project files are converted automatically the first time you save them, and the originals remain untouched alongside the new copies.

## FAQ

### What happens to my 2025.x projects the first time I open them in 2026.2?

They open in read-only mode with a Convert and Save prompt. Once converted, the file is written in the new container format and the original remains on disk unchanged.

### Can I keep running 2025.x alongside 2026.2 on the same workstation?
​
Yes, both versions install to separate program folders. Do not point them at the same project folder, because 2026.2 will attempt conversion on any 2025.x project it opens.

### Which codecs were dropped and what replaces them?
​
CineForm is removed. Existing clips are converted to an intermediate format during project conversion, or you can re-link to the original camera media if it is still available.
​
### Does the 2026 release change how exports to AAF handle audio tracks?

AAF exports now write 24-bit grouped audio by default. If your downstream tool expects 16-bit, change the bit depth in the export dialog before sending the file.

## Notes

Grass Valley and Edius are trademarks of Grass Valley Canada Corp. or its affiliates. Windows is a trademark of Microsoft Corporation. Product version details, release dates, and feature availability shown here are for reference only and may differ from the official vendor documentation.

<!-- m:cce88d8082 -->
