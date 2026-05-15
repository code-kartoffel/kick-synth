# Modular Kick Synth

A browser-based modular kick drum synthesizer designed as a compact rack-style patch.

The synth runs entirely in the browser using HTML, CSS, JavaScript, Canvas, and the Web Audio API. It does not require a backend, build system, package manager, or external libraries.

## Live Use

Open the HTML file directly in a modern browser, or host it through GitHub Pages.

If deployed to GitHub Pages, the project can be opened at:

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY_NAME/
```

## Overview

This version presents the kick synth as a small modular rack with only the devices needed to build the sound:

```text
Gate Source
  ├──> Pitch Envelope ──> VCO pitch CV
  └──> Amp Envelope ────> VCA CV

VCO ──> Drive / Click ──> VCA ──> Output ──> Scope
```

The patch is fixed and pre-wired. The user edits the sound by turning module knobs rather than drawing or moving cables.

## Modules

### Gate

Manual trigger source for the kick patch.

Outputs:

- `GATE OUT` to the pitch envelope
- `MULT` to the amp envelope

Controls:

- `TRIG` button to fire the kick

### Pitch Env

Envelope generator used as the VCO pitch control voltage.

Controls:

| Control | Description |
|---|---|
| Amount | Pitch modulation depth in semitones |
| Attack | Time to reach maximum pitch |
| Decay | Time to fall from maximum pitch toward sustain |
| Sustain | Held pitch envelope level while the gate is active |
| Release | Time to return toward base pitch after gate-off |

Patch points:

| Jack | Direction | Destination |
|---|---:|---|
| Gate | Input | Gate module |
| CV Out | Output | VCO 1V/OCT input |

### VCO

Oscillator used as the main kick body.

Controls:

| Control | Description |
|---|---|
| Wave | Oscillator shape: sine, triangle, square, or sawtooth |
| Base Freq | Final/root frequency of the kick body |

Patch points:

| Jack | Direction | Destination |
|---|---:|---|
| 1V/OCT | Input | Pitch Env CV Out |
| Out | Output | Drive input |

### Drive

Soft saturation and transient module.

Controls:

| Control | Description |
|---|---|
| Drive | Tanh saturation amount |
| Click | Short decaying noise transient mixed into the start of the kick |

Patch points:

| Jack | Direction | Destination |
|---|---:|---|
| In | Input | VCO output |
| Out | Output | VCA input |

### Amp Env

Envelope generator used as the VCA control voltage.

Controls:

| Control | Description |
|---|---|
| Attack | Amplitude fade-in time |
| Decay | Time to fall toward sustain level |
| Sustain | Held amplitude level while the gate is active |
| Release | Fade-out time after gate-off |

Patch points:

| Jack | Direction | Destination |
|---|---:|---|
| Gate | Input | Gate module |
| CV Out | Output | VCA CV input |

### VCA

Voltage-controlled amplifier for the audio signal.

Controls:

| Control | Description |
|---|---|
| Gate | Gate duration before envelope release |
| CV Level | Visual meter for the current envelope level |

Patch points:

| Jack | Direction | Destination |
|---|---:|---|
| In | Input | Drive output |
| CV | Input | Amp Env CV Out |
| Out | Output | Output input |

### Output

Master output stage.

Controls:

| Control | Description |
|---|---|
| Gain | Final output gain |
| TRIG | Triggers the kick from the output module |

Patch points:

| Jack | Direction | Destination |
|---|---:|---|
| In L | Input | VCA output |
| Main | Output | Scope audio input |

### Scope

Signal monitor.

Displays:

- Audio waveform
- Amp CV envelope
- Pitch CV envelope
- Peak
- RMS
- Body length
- Pitch drop

The scope updates automatically when a parameter changes. There is no manual render button.

## Controls

Knobs are controlled by vertical dragging:

```text
Drag up   -> increase value
Drag down -> decrease value
```

Buttons:

| Button | Action |
|---|---|
| Play Kick | Plays the current kick patch |
| Randomize Patch | Generates a useful randomized kick patch |
| TRIG | Triggers the kick from inside the rack |

Keyboard shortcut:

| Key | Action |
|---|---|
| Space | Play kick |

The spacebar shortcut is ignored when a form control or button is focused.

## Visual Design

The interface uses a rack-style modular layout:

- Narrow rack modules
- Front-facing patch cables
- Sagging rope-like cable curves
- Plug collars at jack endpoints
- Oscilloscope-style waveform display
- Separate envelope/CV monitor
- No external images or proprietary UI assets

The visual style is inspired by modular synthesizer workflows, but it does not use VCV Rack branding, graphics, or copied assets.

## Signal Flow

The audio path is:

```text
VCO -> Drive -> VCA -> Output -> Scope
```

The control-voltage path is:

```text
Gate -> Pitch Env -> VCO pitch
Gate -> Amp Env -> VCA level
```

The pitch envelope bends the oscillator frequency downward to create the kick attack and body. The amp envelope controls the loudness contour.

## Synthesis Details

### Pitch Modulation

Pitch modulation is expressed in semitones and converted to frequency with:

```js
frequency = baseFreq * Math.pow(2, semitones / 12)
```

This produces musically meaningful pitch drops.

### Saturation

Drive uses a tanh waveshaper:

```js
Math.tanh(x * amount) / Math.tanh(amount)
```

This adds harmonic density and soft clipping.

### Click Transient

The click is a short decaying noise burst at the beginning of the sound. It is useful for adding attack and making the kick cut through a mix.

### Envelopes

Both pitch and amplitude envelopes use ADSR-style shapes with exponential easing.

The envelope monitor displays the amp CV and pitch CV without text labels inside the plot area.

## Output Metrics

| Metric | Meaning |
|---|---|
| Peak | Maximum absolute sample amplitude |
| RMS | Root mean square level |
| Body | Approximate audible body duration |
| Drop | Approximate initial pitch drop in Hz |

## Running Locally

No build step is required.

1. Save the synth as `index.html`.
2. Open `index.html` in a modern browser.
3. Click **Play Kick**, **TRIG**, or press **Space**.

## GitHub Pages Deployment

Use this repository structure:

```text
repository-root/
├── index.html
├── README.md
└── .nojekyll
```

Then enable GitHub Pages:

1. Open the repository on GitHub.
2. Go to **Settings**.
3. Open **Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose:
   - Branch: `main`
   - Folder: `/ root`
6. Save.

The site will be available at:

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY_NAME/
```

## Browser Requirements

The synth uses:

- HTML5
- CSS custom properties
- CSS grid layout
- Canvas 2D rendering
- Web Audio API
- `OscillatorNode`
- `GainNode`
- `WaveShaperNode`
- `AudioBufferSourceNode`

Recommended browsers:

- Chrome
- Edge
- Firefox
- Safari

## Suggested Kick Ranges

| Parameter | Suggested Range |
|---|---|
| Base Freq | 36-62 Hz |
| Pitch Amount | 24-76 st |
| Pitch Decay | 35-180 ms |
| Amp Decay | 120-560 ms |
| Click | 0.00-0.22 |
| Drive | 0.00-0.55 |

Lower base frequencies produce deeper sub kicks. Higher pitch amounts and shorter pitch decays produce harder attacks.

## Current Limitations

- No WAV export
- No MIDI input
- No preset save/load
- Fixed patch routing
- No draggable cables
- Scope is a simulated render of the current patch, not a live capture from the Web Audio output
- Random click noise varies between triggers

## Possible Future Improvements

- WAV export
- Preset browser
- MIDI trigger support
- Velocity sensitivity
- Drag-and-drop cable patching
- Filter module
- Compressor or limiter module
- Additional transient models
- Module collapse or zoom mode
- Mobile-specific layout

## File

Main application file:

```text
index.html
```

Optional documentation file:

```text
README.md
```

## License

Add your chosen license here.

MIT License

Copyright (c) Wiesław Šoltés

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

```text
MIT License
```
