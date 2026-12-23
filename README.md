# OpenAM-01

Clean-room polysynth plugin modeled on the Roland SH-01A (Boutique SH-101) mounted on a rack faceplate with an amber backlit dot-matrix LCD. It comes pre-loaded with Alan Marcero's 64-patch SH-01A bank, requires no proprietary firmware or ROM files, and loads and writes native SH-01A `.PRM` patch files.

Unofficial project: not made, endorsed, or supported by Roland Corporation.

![OpenAM-01 front panel](docs/screenshots/preview.png)

[Download the latest release](https://github.com/alanmarcero/OpenAM-01-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins at alanmarcero.com/plugins](https://alanmarcero.com/plugins)

## Beta status

All plugins in this collection are in beta. The Windows build is the main release target for now; macOS and Linux builds may lag behind. Behavior and layout can change between releases as the engine improves.

## Features

- SH-01A voice engine per note: VCO (64' to 2', LFO MOD, manual/LFO/ENV pulse width), Source Mixer (pulse, sawtooth, sub-oscillator, noise), self-oscillating 4-pole VCF, per-voice 12 dB/oct Butterworth high-pass filter (20 Hz to 4 kHz), VCA on envelope or gate, ADSR (`GATE+TRIG`, `GATE`, `LFO`), and 6-waveform LFO.
- Assign modes: MONO, UNISON, POLY (4 to 24 voices in steps of 4), and CHORD (up to 4 voices).
- Dedicated UNISON section with 2 to 24 voices, live detune (0 to 50 cents), MONO/POLY unison mode, constant-power stereo pan spread (0 to 100%), and selectable Classic or Analog (`Analog 60%` / `Analog full detune`) Unison Models in Extended Settings.
- Portamento, dual pitch/mod ribbons, 32-key onscreen keyboard (F2-C5) with spring-return PITCH and latching MOD wheels, arpeggiator, 100-step sequencer (host sync or internal tempo), grey/red/blue panel themes in MENU, and right-click Lock Param, MIDI CC Assignment, and Value submenus.
- Pre-loaded with Alan Marcero's 64-patch SH-01A factory bank (slots 1-1 through 8-8), plus `.PRM` and SH-01A backup `.zip` import/export.

## Screenshots

Illuminated panel with arpeggio, hold, poly mode, and touched VCF FREQ on the dot-matrix LCD:

![OpenAM-01 illuminated front panel](docs/screenshots/lit.png)

## Formats and installation

Install automatically with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest), or download an archive from [Releases](https://github.com/alanmarcero/OpenAM-01-releases/releases/latest) and copy the plugin bundle to your system folder:

| Platform | Formats | Standard plugin location |
|---|---|---|
| Windows | VST3, Standalone | `C:\Program Files\Common Files\VST3\` |
| macOS | VST3, AU, Standalone | `~/Library/Audio/Plug-Ins/VST3/` and `~/Library/Audio/Plug-Ins/Components/` |
| Linux | VST3, LV2, Standalone | `~/.vst3/` and `~/.lv2/` |

User `.PRM` patches save to and load from `Documents/OpenAM-01/Patches`. Source code is available at [alanmarcero/OpenAM-01](https://github.com/alanmarcero/OpenAM-01).

## License and notice

Released under the Mozilla Public License 2.0 (MPL-2.0), continuing from FAKE5. Bundled UI fonts (`Fira Sans` and `Public Sans`) use the SIL Open Font License 1.1. Roland, SH-01A, and SH-101 are trademarks of Roland Corporation and are used only for factual reference.
