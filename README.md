# lcvgc-mic

A CLI tool that generates lcvgc DSL note text from microphone input.

## Overview

`lcvgc-mic` detects pitch in real-time from audio input devices (microphone), converts it to lcvgc DSL format note text, and outputs it to standard output. It's a tool for live coding and real-time music input.

## Architecture

```
Microphone input → cpal (audio capture)
    → McLeod pitch detection (NSDF + parabolic interpolation)
    → MIDI note conversion
    → Scale filter (optional)
    → Duration quantization
    → DSL text output
```

### Module Organization

| Module | Role |
|--------|------|
| `pitch` | McLeod pitch detection algorithm (NSDF + parabolic interpolation) |
| `quantize` | Frequency to MIDI conversion, MIDI note naming, duration quantization |
| `scale` | Scale filter (Major, Minor, Dorian, Mixolydian, Pentatonic) |

## Installation

```bash
cargo install --path .
```

## Usage

```bash
# Run with default settings
lcvgc-mic

# Run with specific device
lcvgc-mic --device "USB Microphone"

# Run with scale filter
lcvgc-mic --scale "C major" --bpm 140 --grid "1/16"

# List available audio input devices
lcvgc-mic --list-devices
```

## Command Line Options

| Option | Default | Description |
|--------|---------|-------------|
| `--device <NAME>` | System default | Audio input device name (partial match) |
| `--sample-rate <HZ>` | 44100 | Sample rate (Hz) |
| `--buffer-size <SAMPLES>` | 1024 | Audio buffer size (sample count) |
| `--grid <GRID>` | 1/8 | Quantization grid: "1/4", "1/8", "1/16" |
| `--bpm <BPM>` | 120.0 | Tempo (BPM) |
| `--scale <SCALE>` | None | Scale filter (e.g., "C major", "A minor") |
| `--list-devices` | - | List available input devices |

## Output Format

DSL note format: `<note-name>:<octave>:<duration>`

Examples:
- `c:4:8` — C4, eighth note
- `a:4:4` — A4, quarter note
- `d#:5:16` — D#5, sixteenth note

## Supported Scales

- Major
- Minor
- Dorian
- Mixolydian
- Pentatonic

## License

BSD 3-Clause License. See [LICENSE](LICENSE) for details.
