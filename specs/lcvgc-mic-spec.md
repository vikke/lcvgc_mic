# lcvgc-mic Specification

## 1. Overview

`lcvgc-mic` is a CLI tool that performs real-time pitch detection from audio input devices and outputs the results as note text in lcvgc DSL format to standard output.

## 2. Input

### 2.1 Audio Input

- Audio capture using the cpal library
- Mono (1 channel)
- Configurable sample rate (default: 44100 Hz)
- Configurable buffer size (default: 1024 samples)
- Bounded channel via crossbeam-channel (capacity 16) for data transfer from audio thread to main thread

### 2.2 Command Line Arguments

CLI argument parsing using clap library (derive macro):

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--device` | `Option<String>` | None | Audio device name (partial match search) |
| `--sample-rate` | `u32` | 44100 | Sample rate |
| `--buffer-size` | `u32` | 1024 | Buffer size |
| `--grid` | `String` | "1/8" | Quantization grid |
| `--bpm` | `f64` | 120.0 | Tempo |
| `--scale` | `Option<String>` | None | Scale filter |
| `--list-devices` | `bool` | false | Display device list |

## 3. Pitch Detection (`pitch` module)

### 3.1 Algorithm

McLeod pitch detection method is adopted. Processing is performed in the following steps:

1. **Power Threshold Check**: If the RMS power of the input signal is below the threshold (0.01), it is considered silence and None is returned
2. **NSDF Calculation**: Compute the Normalized Square Difference Function
3. **Peak Detection**: Extract positive peaks in the NSDF after the first zero crossing
4. **Peak Selection**: Select the first peak with a clarity threshold (0.9) or above. If none match, use the maximum peak
5. **Parabolic Interpolation**: Refine peak position to subsample accuracy
6. **Frequency Calculation**: `sample_rate / refined_lag`
7. **Range Check**: Verify the frequency is within the audible range of 20Hz to 5000Hz

### 3.2 Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `power_threshold` | 0.01 | Silence detection threshold |
| `clarity_threshold` | 0.9 | Peak selection clarity threshold |
| Frequency range | 20Hz to 5000Hz | Valid detection range |

## 4. Note Conversion (`quantize` module)

### 4.1 Frequency to MIDI Conversion

Standard MIDI frequency conversion formula:
```
midi = round(69 + 12 * log2(freq / 440))
```
The result is clamped to the range 0–127.

### 4.2 DSL Note Format

Output in the format `<note_name>:<octave>:<duration>`.

- Note name: lowercase (c, c#, d, d#, e, f, f#, g, g#, a, a#, b)
- Octave: MIDI octave (`midi / 12 - 1`)
- Duration: Quantized note value

### 4.3 Duration Quantization

1. Obtain the grid division number from the grid string ("1/4", "1/8", etc.)
2. Calculate the time width of the grid: `beat_ms * 4 / grid_division`
3. Snap the input time to the nearest grid point
4. Convert to note value and clamp to:
   - 1 (whole note), 2 (half note), 4 (quarter note), 8 (eighth note), 16 (sixteenth note), 32 (thirty-second note)

## 5. Scale Filter (`scale` module)

### 5.1 Supported Scales

| Scale Name | Interval (semitones) |
|-----------|----------------------|
| major | 0, 2, 4, 5, 7, 9, 11 |
| minor | 0, 2, 3, 5, 7, 8, 10 |
| dorian | 0, 2, 3, 5, 7, 9, 10 |
| mixolydian | 0, 2, 4, 5, 7, 9, 10 |
| pentatonic | 0, 2, 4, 7, 9 |

### 5.2 Snap Algorithm

For an input MIDI note, generate candidates for all scale degrees within ±1 octave and round to the closest scale tone.

### 5.3 Scale String Parsing

Format: `"<root_note> <scale_name>"` (example: "C major", "D# minor").
Root notes support sharp (#) and flat (b) accidentals.

## 6. Main Loop

1. CLI parsing → device search → audio stream start
2. Infinite loop receiving audio buffers:
   - Pitch detection → MIDI conversion → scale filter (if enabled)
   - If the same note as before, continue
   - If a new note, output the previous note and record the new onset time
   - On silence detection, output the previous note and reset
3. Exit with Ctrl+C

## 7. Output

- Note sequence is output to standard output space-separated
- Silence is marked by a newline separator
- Diagnostic messages (device name, warnings, etc.) are output to standard error

## 8. Dependencies

| Crate | Version | Purpose |
|-------|---------|---------|
| clap | 4.x (derive) | CLI argument parsing |
| cpal | 0.15 | Audio input/output |
| crossbeam-channel | 0.5 | Inter-thread channel communication |
