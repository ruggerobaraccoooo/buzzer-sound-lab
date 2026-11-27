# Buzzer Sound Lab

**Design better alert sounds for tiny buzzers — right in your browser.**

Compose short alert patterns on a piano roll, shape them with an enhanced synth (envelopes, sweeps, FM, samples), and A/B them live against what a plain **RTTTL** buzzer player can do today. A hardware simulation shows how the sound will come out of a real buzzer and enclosure, and what firmware it would need.

**▶ Open it in your browser:** https://ruggerobaraccoooo.github.io/buzzer-sound-lab/

It is a single, self-contained HTML file — no install, no server, no account. Your audio never leaves your computer.

![Piano roll with an alert preset, synth controls and presets](docs/screenshots/overview.png)

| Feasibility & firmware plan | Hardware & enclosure simulation |
|---|---|
| ![Feasibility rows and the software integration ladder from RTTTL to an audio engine](docs/screenshots/feasibility.png) | ![Buzzer profile, ESP32 connection, supply voltage and frequency response chart](docs/screenshots/hardware.png) |

## Download and run offline

1. Download [`buzzer-sound-lab.html`](https://raw.githubusercontent.com/ruggerobaraccoooo/buzzer-sound-lab/main/buzzer-sound-lab.html) (right-click → *Save link as…*).
2. Double-click it to open it in Chrome, Edge, Firefox or Safari.

Only the Noto Sans Mono font is loaded from Google Fonts; offline it falls back to the system monospace font and everything else keeps working.

## What it does

- **Piano roll** (C4–B7, the RTTTL octaves): draw, resize and move notes, rectangle-select, copy/paste, up to 64 bars.
- **RTTTL import / export** compatible with [rtttl-play](https://adamonsoon.github.io/rtttl-play/) semantics, with warnings for anything RTTTL can't express.
- **Enhanced engine**: waveforms and pulse width, ADSR envelope, pitch sweep / glide / vibrato, up to 3 voices, bit depth and sample rate.
- **Advanced mode**: drawn waveforms, FM synthesis, pulse-width sweep, and a sampler with automatic root-note detection, fine tune and a flash-size estimate.
- **Enhanced ⇄ RTTTL today switch** — flip live while playing to compare at the same position; loop, live re-render while you edit.
- **Hardware simulation**:
  - LS-MLT-8530 electromagnetic buzzer (2.7 kHz, 80 dB @ 10 cm), generic piezo, or a profile **measured** from your own device (a 48-note RTTTL sweep + SPL readings).
  - Supply voltage and an estimated loudness at 10 cm / 1 m.
  - Enclosure: tuned chamber with holes (Helmholtz resonator), membrane vent, or a sealed wall (mass law).
- **ESP32 feasibility**: choose how the buzzer is driven (GPIO → transistor, GPIO direct, I/O expander, DAC → amplifier) and see which features work, plus a firmware ladder from today's RTTTL player to an extended tone player and a full audio engine.
- **Export** WAV (enhanced or RTTTL version) and JSON (sound, RTTTL string, required firmware components).

Keyboard: `Space` play/stop · `R` switch Enhanced/RTTTL · `L` loop · `B`/`V` draw/select tools · `⌘Z` undo.

## Disclaimer

Loudness, enclosure and hardware behaviour are simulation estimates from datasheet values and textbook models — measure the real device before relying on them, especially for safety-relevant alerts.

## Licence

[MIT](LICENSE)
