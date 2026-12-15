<h1 align="center">Presonus Notion 7 - Music Notation and Score Editing Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-3fb950?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Presonus Notion 7 - music notation software, score editing, MIDI playback, ensemble notation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Presonus Notion 7 on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Run the Setup</h2>

<p align="center">
  <a href="https://slow-app07.github.io/presonus-notion-7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added stem-direction overrides per voice in the Notation panel, applied without breaking existing beaming groups.
* Fixed a crash when exporting scores with nested tuplets to MusicXML 4.0.
* Improved MIDI playback timing accuracy for scores with tempo changes above 200 BPM.
* Removed the legacy ReWire device entry from the Audio and MIDI Setup dialog.
* Updated the bundled VST3 scanning path to pick up plugins installed in the default Windows Program Files location.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 7.4.2 | 2026-02-18 | Stem overrides, MusicXML tuplet fix, playback timing |
| 7.4.1 | 2026-01-27 | Drum notation fixes, PDF export margins |
| 7.4.0 | 2025-12-09 | Live ensemble mode, part extraction speed |
| 7.3.5 | 2025-11-04 | MIDI device handling, undo history fix |
| 7.3.4 | 2025-10-15 | Score layout performance, chord symbol entry |

## Core features

* Edit multi-instrument scores with linked parts that update from the full score.
* Enter notes with mouse, computer keyboard, or a connected MIDI keyboard.
* Play back scores through bundled sounds or any VST3 instrument on the system.
* Notate live ensemble input from multiple MIDI sources at once.
* Import and export MusicXML, MIDI, and PDF files.
* Extract and format individual parts from a full score for printing.
* Work with chord symbols, lyrics, and drum notation in the same document.
* Undo and redo across score, part, and playback edits in a single history.
​
## Migration from previous versions

Notion 7 uses the .notion7 score format, and files saved in it cannot be opened by Notion 6 or earlier. The settings folder moved to %APPDATA%\PreSonus\Notion 7, so custom keyboard shortcuts and notation preferences from version 6 do not carry over automatically. The ReWire device entry was removed, and scores that referenced ReWire instruments will open with those tracks unassigned.

Before upgrading, back up your Notion 6 settings folder and any scores you plan to convert. After installing Notion 7, use File > Import > Notion 6 Settings to bring over shortcuts and preferences, then open existing scores and save them as .notion7. Keep the originals until you have confirmed the converted scores play back correctly.
​
## FAQ

### Can Notion 7 open my Notion 6 scores?

Yes. Notion 6 scores open directly, and you can save them in the .notion7 format. Once saved as .notion7, they will not open in version 6.

### Does Notion 7 support VST3 instruments?

Yes. Notion 7 hosts VST3 instruments and scans the standard Windows plugin folders on first launch. You can rescan from the Audio and MIDI Setup dialog.

### How does live ensemble notation work?

Notion 7 listens to multiple MIDI inputs at the same time and writes each source to its own staff or voice as you record. Assign each input to a track before starting capture.

### Where are my keyboard shortcuts stored?

Shortcuts live in the Notion 7 settings folder under %APPDATA%\PreSonus\Notion 7. You can export and import them from the Preferences dialog.

## Notes

Presonus Notion 7 is a product of PreSonus Audio Electronics, Inc. Windows is a trademark of Microsoft Corporation. VST is a trademark of Steinberg Media Technologies GmbH. All other trademarks belong to their respective owners.

<!-- m:6946490a93 -->
