# KEYLINE

Stem isolation & harmonic engine workstation for Windows - 6-stem separation, chord/key/BPM detection, interactive chord sheets, PDF/JPG export.

KEYLINE is a Windows desktop workstation for musicians, producers and students. Load a track and it separates it into six stems (vocals, drums, bass, guitar, piano, other), recognizes the chords with either a BTC transformer or the built-in DSP engine, detects key and tempo, and turns the result into an interactive, tempo-synced chord sheet. Add lyrics in any language to generate a lyrical chart, then export everything as PDF or high-resolution JPG.

## Download

- **Installer** - `KEYLINE_Setup.exe` from the Releases page. Installs to Program Files with a Start Menu shortcut and a proper uninstaller.
- **Portable** - `KEYLINE_portable_1.0.0.zip` from Releases. Unzip anywhere and run `KEYLINE.exe`.

Requires Windows 10/11 (64-bit).

## Features

- Six-stem separation via Demucs
- Chord recognition (BTC AI + DSP fallback)
- Key, BPM and bar detection
- Interactive chord sheet with playback sync, tempo and lyric support
- PDF / JPG export

## Notes

- Stem extraction uses the external `demucs` command; `ffmpeg` is also required for non-MP3 input.
- The BTC chord engine uses a local BTC-ISMIR19 model checkout when available and otherwise falls back to the built-in DSP engine.

## Release history

### KEYLINE 1.0.0

First public Windows release.
