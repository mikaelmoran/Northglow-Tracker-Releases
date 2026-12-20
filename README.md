# Aurora Tracker

![Aurora Tracker](docs/images/keyart.jpg)

**Aurora Tracker** is a modern music tracker for the Mac, built in the spirit of the Amiga and PC trackers of the '90s. It's a fast keyboard-driven pattern editor with a contemporary sound engine, a synth, a sampler, MIDI and a song generator. Your old **MOD, XM, IT and S3M** files open straight away.

It is a native Mac app written in Swift, and not a port or an emulator.

**[⬇ Download the latest version](../../releases/latest)** · macOS 14 or later · Apple Silicon and Intel

**Free to try:** everything works for **60 minutes** of use. **[Buy a license key](https://buy.polar.sh/polar_cl_jmw52PnZwQ05vyy59dhzl0Mb4k57hJYZ3suST0tkgCK)** to keep saving and exporting. It costs **$9.99** (€9.99 · 99 kr), one-time, and works on up to 3 Macs.

🎧 **Hear it:** [Aurora Borealis](docs/aurora-borealis-demo.mp3), the demo song that ships with the app, rendered by Aurora's own engine.

> This repository hosts the app downloads, screenshots and documentation. The source code is private.

## What it does

### A tracker that feels at home on a modern Mac
- **Pattern editor:**
  - Write notes on the computer keyboard (two octaves, by physical key position).
  - Deep undo and redo (300 steps).
  - Block selection with copy, cut, paste and mix-paste.
  - Transpose, volume scaling, fades and **interpolation** of volume or effect values.
- **The classic effect set:** arpeggio, portamento, vibrato, tremolo, retrigger, note delay, pattern loops and the rest. Every XM volume-column command works too, so songs written in the old tools play back correctly.
- **Channels:** up to 32. Each channel card has a live oscilloscope, mute and solo.
- **Per-channel effects:** low-pass or high-pass filter with resonance, drive, bitcrusher and a tempo-synced ping-pong delay.
- **Mixer:** master volume, reverb, stereo width and **swing** (straight to triplet shuffle). Interpolation can be Amiga, Linear or Cubic.
- **Paula A500 mode:** emulates the Amiga's 8-bit output, its RC and "LED" filters (E00/E01) and hard left/right panning. MOD files open in this mode automatically.

### Song generator
![Song generator](docs/images/song-generator.png)

**File ▸ Generate Song…** composes a complete chip tune with intro, verses, a break, a final and an ending.
- **Settings:** choose a mood (Happy, Dark, Epic or Calm), a tempo, a length and a song number. The same number always gives the same song.
- **Editable result:** the song arrives as ordinary patterns and instruments, so you can rewrite the melody, swap the sounds, add your own parts and export it. It is a starting point, not a finished audio file.
- **Undo:** generating replaces the current song, and ⌘Z brings it back.

![A generated song in the pattern editor](docs/images/song-generator-result.png)

### Make your own sounds
- **Synth:**
  - Sine, triangle, saw, square with PWM, and noise.
  - Unison with up to 7 voices, FM, drive, a resonant filter with its own envelope, and ADSR.
  - 10 presets, from Supersaw and Acid Drive to FM Bell and Chip Tri.
  - Loops are seamless, so the sounds work as tracker instruments.
- **Sampler:**
  - Record from a microphone, an audio interface or **Aurora's own output** (resampling).
  - "Wait for sound" starts the recording when the level rises.
  - Silence is trimmed and the level normalized automatically.
- **Instrument editor:**
  - Drag the loop points in the waveform (forward or ping-pong). Crop, trim, normalize and reverse.
  - Draw volume and pan envelopes with sustain and loops.
  - Fadeout and auto-vibrato.
- **Multi-sample instruments:** up to 16 samples per instrument. Paint on the keyboard which keys play which sample.

![Synth](docs/images/synth.png)

### MIDI
- **Keyboard input:**
  - Your keyboard connects automatically, also when you plug it in while the app is running.
  - Record step by step or live while the song plays. Chords spread across channels, and velocity becomes note volume.
- **MIDI out:** Aurora appears as a MIDI source in other apps. You can also send to a hardware port. Choose per channel which MIDI channel its notes go to.
- **MIDI clock:** send it (24 ppqn plus Start/Stop), or sync Aurora's tempo to an incoming clock.

### Files in, music out
| Opens | Saves and exports |
|---|---|
| **MOD** (ProTracker and multi-channel variants, Amiga `mod.*` names) | Aurora's own format (.atrk), which keeps everything |
| **XM** (envelopes, multi-sample instruments, 16-bit) | **XM** |
| **IT** (Impulse Tracker, including compressed samples) | **MOD**: samples are resampled and notes folded into the Amiga's range |
| **S3M** (Scream Tracker 3) | **WAV**, **M4A** and **MP3** |
| | **Stems**: one WAV per channel, equal length, ready for your DAW |

When a format can't hold everything, Aurora tells you what changed. That happens when an IT file uses features the engine doesn't have, or when you save to MOD.

### Looks and feel
- **Visualizer** (⇧⌘F): a demoscene-style full-screen show with copper bars, a starfield, a sine scroller, a spectrum and per-channel VU meters.
- **Themes:** **Aurora**, **Workbench** and **Retro DOS**.
- **Remappable keys:** every key for transport, editing, octave and instrument can be changed in Settings.
- **Audio settings:** choose the output device and buffer size, with the latency shown.
- **Autosave:** your song is saved every 30 seconds. After a crash, Aurora offers to restore it.

## Screenshots

![Main window](docs/images/main-window.png)
*The main window: channels with live scopes, the pattern editor, the mixer and the instruments.*

![Per-channel effects](docs/images/channel-fx.png)
*Per-channel filter, drive, bitcrusher and ping-pong delay.*

![Sampler](docs/images/sampler.png)
*The sampler and instrument editor: loop points, envelopes and recording.*

![Keymap](docs/images/keymap.png)
*Multi-sample instruments: paint samples onto the keyboard.*

![Paula A500 mode and swing](docs/images/paula-a500.png)
*Paula A500 mode and swing in the mixer.*

![Visualizer](docs/images/visualizer.png)
*The full-screen visualizer.*

| Workbench theme | Retro DOS theme |
|---|---|
| ![Workbench theme](docs/images/theme-workbench.png) | ![Retro DOS theme](docs/images/theme-retro-dos.png) |

![MIDI settings](docs/images/settings-midi.png)
*MIDI input, output and clock.*

## Install

1. Download `Aurora-Tracker-<version>-macOS.zip` from [Releases](../../releases/latest) and unzip it.
2. Move **Aurora Tracker.app** to your Applications folder.
3. The app is not notarized by Apple yet, so the first time:
   - Right-click (or Control-click) the app, choose **Open**, then **Open** again.
   - On recent macOS versions, you may instead have to go to **System Settings ▸ Privacy & Security**, scroll down and click **Open Anyway**.
4. The demo song "Aurora Borealis" starts the app. Press **Return** to play it. To start your own song, choose **File ▸ New Song**, or try **File ▸ Generate Song…**.

## Free trial and license key

- **Trial:**
  - Every feature works for **60 minutes** of use. Time only counts while Aurora is the active app or is playing music.
  - The **TRIAL** badge in the top bar shows how much time is left.
- **After the trial:** playing, editing, sampling and the synth keep working. **Saving and exporting** need a license key.
- **License key:**
  - **$9.99**, one-time, on up to **3 Macs**.
  - Checkout shows the price in US dollars, euros or Swedish kronor, depending on where you are. Payment is handled by Polar.
  - [Buy it here](https://buy.polar.sh/polar_cl_jmw52PnZwQ05vyy59dhzl0Mb4k57hJYZ3suST0tkgCK).
- **Activate:**
  - Get your key (`AURORA-…`) from the order confirmation email, or sign in to the [Polar customer portal](https://polar.sh/moran-software/portal) with your email.
  - In the app, choose **Aurora Tracker ▸ Enter License Key…** (or click the TRIAL badge), paste the key and click **Activate**.
  - This needs an internet connection once. After that the app also works offline.
- **Move to another Mac:** go to **Settings ▸ License ▸ Deactivate This Mac**, or free a Mac in the [Polar customer portal](https://polar.sh/moran-software/portal).

## Good to know

- **MP3 export** uses the free LAME encoder (or ffmpeg) if it is installed, for example with `brew install lame`. WAV, M4A and stems need nothing extra.
- **MOD export** is for Amiga and ProTracker compatibility, so envelopes, auto-vibrato and channel effects can't be stored there. Use .atrk (or XM) to keep everything.
- **Command line:** the app can render a song without its window: `"Aurora Tracker.app/Contents/MacOS/AuroraTracker" --render song.xm out.wav`.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues).

© 2026 Mikael Moran. All rights reserved.
