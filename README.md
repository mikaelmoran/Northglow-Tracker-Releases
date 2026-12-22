# Northglow Tracker

![Northglow Tracker](docs/images/keyart.jpg)

**Northglow Tracker** is a modern music tracker for the Mac, built in the spirit of the Amiga and PC trackers of the '90s. It's a fast keyboard-driven pattern editor with a contemporary sound engine, a synth, a modular synth, a sampler, vocal effects, a melody assistant, a mixer, a piano roll, a chord track, mastering, an arrangement view, a live mode, MIDI, a song generator and a visual lab that turns your song into a music video. Your old **MOD, XM, IT and S3M** files open straight away.

It is a native Mac app written in Swift, and not a port or an emulator.

**[⬇ Download the latest version](../../releases/latest)** · macOS 14 or later · Apple Silicon and Intel

**Free to try:** everything works for **60 minutes** of use. **[Buy a license key](https://buy.polar.sh/polar_cl_jmw52PnZwQ05vyy59dhzl0Mb4k57hJYZ3suST0tkgCK)** to keep saving and exporting. It costs **$9.99** (€9.99 · 99 kr), one-time, and works on up to 3 Macs.

🎧 **Hear it:** [Aurora Borealis](docs/aurora-borealis-demo.mp3) and [Glass Horizon](docs/glass-horizon-demo.mp3), the two demo songs that ship with the app, rendered and mastered by Northglow's own engine.

> **New name:** Northglow Tracker was called *Aurora Tracker* until version 1.4. It was renamed in 1.4.1 because another music tracker already used that name. License keys, songs and settings carry over.

> This repository hosts the app downloads, screenshots and documentation. The source code is private.

## What it does

### A tracker that feels at home on a modern Mac
- **Pattern editor:**
  - Write notes on the computer keyboard (two octaves, by physical key position).
  - Deep undo and redo (300 steps), tempo changes included, with a **History** window that names every step. Click one to jump straight back to it.
  - Block selection with copy, cut, paste and mix-paste.
  - Transpose, volume scaling, fades and **interpolation** of volume or effect values.
- **The classic effect set:** arpeggio, portamento, vibrato, tremolo, retrigger, note delay, pattern loops and the rest. Every XM volume-column command works too, so songs written in the old tools play back correctly.
- **Channels:** up to 32. Each channel card has a live oscilloscope, mute and solo.
- **Per-channel effects:** low-pass or high-pass filter with resonance, drive, bitcrusher and a tempo-synced ping-pong delay.
- **Master section:** master volume, reverb and stereo width. Interpolation can be Amiga, Linear or Cubic.
- **Sidechain ducking:** let pads and bass dip on every kick and swell back, the classic pump. Choose the channel to duck under, the depth and the release, and watch the dip live.
- **Key and scale:** set the song's key (major, minor, the modes, pentatonics or blues). Notes outside it show in amber, the piano dims them, and a lock keeps new notes in key. **Detect** finds the key of a song and **Fit Notes** moves stray notes into it.
- **Groove:** swing on 16ths or 8ths, humanized timing and velocity, and groove presets from Light swing to Hard swing. Keep single channels straight, so the bass stays on the grid while the hats swing.
- **Paula A500 mode:** emulates the Amiga's 8-bit output, its RC and "LED" filters (E00/E01) and hard left/right panning. MOD files open in this mode automatically.

### Voice and space, on every channel
![Voice effects](docs/images/voice-fx.png)

The channel effects panel has tabs for **Tone**, **Voice**, **Dynamics**, **Space** and **MIDI**. Everything runs in real time and is saved with the song.
- **Autotune:** pulls the pitch to the nearest note of a key and scale (chromatic, major, minor, pentatonic or blues). *From song* finds the key for you. The retune speed goes from hard robot to natural, and a tuner shows the note it hears.
- **Formant filter:** shapes any sound into the vowels A, E, I, O and U, with a throat control that moves the formants up or down.
- **Vocoder:** 16 bands. The channel is the carrier (a synth or pad works best), and another channel is the voice that shapes it. The voice channel can be hidden from the mix.
- **Voice carver:** dips a channel's vocal range only while a chosen voice channel is singing, so the vocal cuts through.
- **Multiband compressor:** three bands with their own gain and gain-reduction meters. The **MB** button puts one on the whole mix too.
- **3D positioning:** drag the sound around the listener's head to set its direction and distance, raise or lower it, or let it orbit in time with the song. Built for headphones, with time and level differences between the ears, head shadow and air absorption.

![3D positioning](docs/images/space-fx.png)

### Your own effects: Audio Units and scripts
![Plug-ins on a channel](docs/images/plugins.png)

The **Plug-ins** tab in each channel's effects holds up to four effects of your own, and the **FX** button next to MB holds up to eight on the whole mix. They run after the built-in effects and are saved in the song.
- **Audio Units:** **Add Plug-in ▸ Audio Unit** lists the effects installed on your Mac, by maker. Open the plug-in's own window to tweak it; its settings are saved with the song. Plug-ins get the song's tempo and position, so tempo-synced delays and the like follow along. If a plug-in is missing on another Mac, the sound passes through unchanged and the panel says what's missing.
- **Scripts:** write an effect in a few lines of a small, built-in language (`.adsp` files). `slider` lines become knobs in the panel, the editor compiles as you type and shows errors by line, and six examples come with it: Warm Drive, Tempo Tremolo, Ring Modulator, Tape Echo, Lo-Fi Sampler and Auto Pan.

```
desc: Warm Drive
slider drive = 4 [1, 20] Drive
@sample
  l = tanh(l * drive)
  r = tanh(r * drive)
```

![An Audio Unit EQ and delay on a channel, with the EQ's own window open](docs/images/audio-unit.png)
*External Audio Units on channel 2: Apple's N-Band EQ, with its own window, and a delay mixed in at 35 %.*

![Script editor](docs/images/script-editor.png)
*The script editor: the code on the left, its sliders on the right, and a status line that shows errors by line.*

### Audio tracks, takes and automation
![Audio tracks under the pattern](docs/images/audio-tracks.png)

A panel under the pattern (⌥⌘1–4) adds things a tracker usually doesn't have:
- **Audio tracks:** up to 16 tracks of recorded or imported audio (vocals, guitar, loops) under your patterns. Clips sit on song rows and play in time, also when you start mid-song, jump or loop a pattern. Each track has mute, solo, record arm, input choice and volume.
- **Recording:** arm a track and press **Record** (⇧⌘R). What you play lands where you heard it. **Loop Rec** loops the pattern and keeps every pass as a take.
- **Takes:** pick the take that plays, audition it in the song, keep the best, and set the clip's gain and fades.
- **Automation:** draw curves for channel volume, pan, filter, drive, vowel, echo and 3D direction, the master's volume, reverb and width, audio track volume and pan, and the knobs of your modular synths.
- **Record knob moves:** turn on **Rec Knobs** (⌥⌘R) and move a channel's filter, drive, echo, vowel or 3D knobs, or a modular synth's knobs, while the song plays. Your moves become automation, and a new pass replaces the old one where you played over it.

![Automation lanes](docs/images/automation.png)

### On-screen keyboard
![Keyboard and piano](docs/images/keyboard.png)

Your own keyboard layout with the note keys, shortcuts and key-off keys marked. Keys light up as you press them. Below it, an eight-octave piano lights up with the song's notes in each channel's colour; click it to play or to write notes in edit mode.

### Mic Tools: hum, beatbox and chop
![Hum a melody](docs/images/mic-hum.png)

**Pattern ▸ Mic Tools…** (⌥⌘M) turns your voice and your loops into patterns. Press **Record One Pass**: the pattern plays a bar of count-in with a click, and you record one pass in time. Or open an audio file you already have.
- **Hum:** hum or sing a melody, and it is written as notes in time, with the instrument you choose. Notes can snap to the song's key, to a pentatonic scale or to any note, and the key is found from your melody if it doesn't fit the song. You can also move the octave, set the timing and add key-offs and dynamics. The notes are shown in a piano roll before you write them.
- **Beatbox:** say "boots", "k" and "ts", and you get kick, snare and hi-hat on their own channels with the drums you choose. Click a hit to change its drum, and set how sensitive it listens.
- **Chop:** open a drum loop or any audio. It is cut at every hit into one instrument with a slice per key from C-4, its tempo is found, and the beat is written back into the pattern, so it plays as before and you can rearrange the slices. Click a slice to hear it.

Everything lands as ordinary notes, and ⌘Z undoes it.

![Beatbox to drums](docs/images/mic-beatbox.png)

![Chop a loop](docs/images/mic-chop.png)

### Melody Assistant
![Melody Assistant](docs/images/melody-assistant.png)

**Pattern ▸ Melody Assistant…** (⇧⌘A) listens to the key and chords in a pattern and writes notes for you: a **melody**, a **bassline**, an **arpeggio**, a **harmony** a third, fourth, fifth or octave above another channel, or **Fix to key**, which moves stray notes into the key. It respects your selection, *Try Another* gives a new idea, and ⌘Z undoes it.

### Visual Lab
![Visual Lab analyzer](docs/images/visual-lab-analyzer.png)

**View ▸ Visual Lab** (⇧⌘K) opens its own window.
- **Analyzer:** a scrolling spectrogram (the master or any channel), a spectrum with peak hold, a goniometer with a correlation meter, **EBU R128 loudness** (momentary, short-term and integrated LUFS, plus peak) and per-channel meters that show which effects are on.
- **Visualizer:** five modes with live previews: *Classic* copper bars and sine scroller, a neon *Tunnel*, *Particles* fired by each channel, a 3D spectrum *Ridgeline* and a *Kaleidoscope*. Keys 1 to 5 switch modes in full screen.
- **Export Video…:** renders the song as a music video (H.264 and AAC; 720p, 1080p or square 1080; 30 or 60 fps). It renders offline, so picture and sound stay in sync, and faster than real time.

![Visual Lab visualizer](docs/images/visual-lab-visualizer.png)

### Arrangement
![Arrangement view](docs/images/arrangement.png)

The **Arrange** tab (⌥⌘0) shows the whole song as blocks, each with a picture of its notes. Drag blocks to reorder them, repeat a part, make a copy unique, or add a new pattern after one. A playhead follows the song.

### Mixer
![Mixer](docs/images/mixer.png)

The **Mixer** tab (⌥⌘6) gives every channel a strip:
- **Strips:** a fader with a level meter, pan, mute and solo. Double-click a fader for 0 dB.
- **Sends:** each channel sends to a shared reverb and a tempo-synced echo, with the echo's time, feedback and tone set once for the song.
- **Groups:** put channels in groups such as *Drums* or *Synths*, each with its own fader and mute.
- **Master:** the master volume and the mastering button sit at the end.

### Piano roll
![Piano roll and chord track](docs/images/piano-roll.png)

Switch the pattern between **Grid** and **Piano Roll** (⌥⌘P). The piano roll shows every channel's notes as bars, and the selected channel's notes are the ones you edit:
- Click to draw a note, drag it to move it, and drag its end to change its length.
- Double-click or ⌥-click to delete a note. Click another channel's note to edit that channel.
- The chords from the chord track run along the top, and the notes play as you place them.

Everything is written back as ordinary tracker notes and key-offs, and ⌘Z undoes it.

### Chord track
The **Chords** tab (⌥⌘7) puts a chord on each bar:
- **Choosing chords:** click a bar to pick a chord. The chords in the song's key come first. **Detect** reads the chords from the notes you already have.
- **Following the chords:** choose what each channel does when a chord changes: *Bass*, *Chords* or *Melody*. Change a chord, and those channels' notes move to the new chord. ⌘Z brings the old one back.
- **Writing parts:** **Write** adds a bass, pad chords, stabs or an arpeggio that follows the chords, on the channel and with the instrument you choose.
- **Melody Assistant:** it follows the chord track too.

### Mastering
![Mastering](docs/images/mastering.png)

**File ▸ Mastering…** makes your export as loud as streaming services expect:
- **Style:** *Warm*, *Clear* or *Punchy* tone, then a compressor and a look-ahead limiter.
- **Loudness:** −14 LUFS for Spotify, YouTube and Tidal, −16 LUFS for Apple Music, or louder for clubs.
- **Peak limit:** keeps the peaks under −1 dB.

Measure the song to hear the mastered sound while you play. WAV, M4A and MP3 exports are mastered; stems are not.

### Instrument plug-ins
The piano button above the instrument list loads an **Audio Unit instrument** (a synth or sampler installed on your Mac) into an instrument slot. The tracker's notes, volumes and pitch slides play it, **Plug-in** opens its own window, and its sound is saved with the song. A recording of it is kept as the instrument's sample, so the waveform shows and XM and MOD exports still have the sound.

### Welcome tour
New users get a five-step tour of notes, playing, the piano roll, the mixer and exporting. **Help ▸ Welcome Tour** shows it again.

### Key and sidechain
![Song key](docs/images/song-key.png)

![Sidechain ducking](docs/images/sidechain.png)

The key button next to the groove control sets the song's key. The melody assistant, autotune and the modular synth's **In key** chords follow it. Sidechain ducking sits on each channel's **Dynamics** page.

### Live mode
![Live mode](docs/images/live-mode.png)

**Pattern ▸ Live Mode…** (⌥⌘L) turns the song into a grid of clips: each channel loops its own pattern. Launch clips or whole rows, and choose whether they start right away, on the next beat, bar, two bars or pattern.

### Song templates
![Song templates](docs/images/song-templates.png)

Start a new song from **Synthwave, Drum & Bass, Chiptune, Lo-fi Beats, House** or **Ambient**. Each one comes with its own tempo and groove, plus drums, bass, chords and a melody to build on. ⌘Z brings back the song you had.

### History
![History](docs/images/history.png)

Every edit gets a name, such as "Pattern 00 · 3 cells", "Groove" or "Chord Minor". Click a step to go back to it. Steps you undo stay in the list until you make a new edit.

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
  - Record from a microphone, an audio interface or **Northglow's own output** (resampling).
  - "Wait for sound" starts the recording when the level rises.
  - Silence is trimmed and the level normalized automatically.
- **Instrument editor:**
  - Drag the loop points in the waveform (forward or ping-pong). Crop, trim, normalize and reverse.
  - Draw volume and pan envelopes with sustain and loops.
  - Fadeout and auto-vibrato.
- **Multi-sample instruments:** up to 16 samples per instrument. Paint on the keyboard which keys play which sample.

![Synth](docs/images/synth.png)

### Modular synth
![Modular synth](docs/images/modular-synth.png)

- **Patch your own instruments:** drag cables between blocks, and the sound plays live in your patterns.
- **Blocks:**
  - Sources: oscillators, wavetables, noise, and a **Sampler** that plays any instrument in the song.
  - Shaping: filters, amp and mixer.
  - Modulation: envelopes with a gate input, LFOs, a step sequencer that can lock to the song's rows, drift, and sample & hold.
  - Effects: drive, crusher, delay and chorus.
- **Voices and chords:** up to 8 voices per channel, so notes ring out under each other. One note can also play a whole chord (major, minor, sus, sevenths…).
- **Live scopes** in every block, and cables that light up as the sound flows.
- **MIDI Learn:** right-click a knob, choose MIDI Learn and turn a controller.
- **Presets and My Patches:** 12 built-in sounds and "Surprise Me". Save your own, and share them as `.ngpatch` files.
- **To Sample** turns a patch into a normal instrument. Patches are also rendered automatically when you export to XM or MOD.

### MIDI
- **Keyboard input:**
  - Your keyboard connects automatically, also when you plug it in while the app is running.
  - Record step by step or live while the song plays. Chords spread across channels, and velocity becomes note volume.
- **MIDI out:** Northglow appears as a MIDI source in other apps. You can also send to a hardware port. Choose per channel which MIDI channel its notes go to.
- **MIDI clock:** send it (24 ppqn plus Start/Stop), or sync Northglow's tempo to an incoming clock.

### Files in, music out
| Opens | Saves and exports |
|---|---|
| **MOD** (ProTracker and multi-channel variants, Amiga `mod.*` names) | Northglow's own format (.atrk), which keeps everything |
| **XM** (envelopes, multi-sample instruments, 16-bit) | **XM** |
| **IT** (Impulse Tracker, including compressed samples) | **MOD**: samples are resampled and notes folded into the Amiga's range |
| **S3M** (Scream Tracker 3) | **WAV**, **M4A** and **MP3** |
| **MIDI files** (.mid), with drums mapped to the kit | **Stems**: one WAV per channel or per instrument, dry or with reverb, 16 or 24 bit |
| | **MIDI files**: drums on channel 10 with General MIDI notes |

![Export Stems](docs/images/stems.png)

When a format can't hold everything, Northglow tells you what changed. That happens when an IT file uses features the engine doesn't have, or when you save to MOD.

### Looks and feel
- **Visualizer** (⇧⌘F): a demoscene-style full-screen show in five modes, from copper bars and a sine scroller to a neon tunnel and a kaleidoscope.
- **Themes:** **Aurora**, **Workbench** and **Retro DOS**.
- **Remappable keys:** every key for transport, editing, octave and instrument can be changed in Settings.
- **Audio settings:** choose the output device and buffer size, with the latency shown.
- **Autosave:** your song is saved every 30 seconds. After a crash, Northglow offers to restore it.
- **Never lose an edit:** quitting, closing the window or opening another song asks whether to save your changes first.
- **Sound Library** (⌥⌘5): add your sample folders, search them by name or folder, preview a sound and load it into an instrument.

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

1. Download `Northglow-Tracker-<version>-macOS.zip` from [Releases](../../releases/latest) and unzip it.
2. Move **Northglow Tracker.app** to your Applications folder.
3. The app is not notarized by Apple yet, so the first time:
   - Right-click (or Control-click) the app, choose **Open**, then **Open** again.
   - On recent macOS versions, you may instead have to go to **System Settings ▸ Privacy & Security**, scroll down and click **Open Anyway**.
4. The demo song "Aurora Borealis" starts the app. Press **Return** to play it. To start your own song, choose **File ▸ New Song**, or try **File ▸ Generate Song…**.

## Free trial and license key

- **Trial:**
  - Every feature works for **60 minutes** of use. Time only counts while Northglow is the active app or is playing music.
  - The **TRIAL** badge in the top bar shows how much time is left.
- **After the trial:** playing, editing, sampling and the synth keep working. **Saving and exporting** need a license key.
- **License key:**
  - **$9.99**, one-time, on up to **3 Macs**.
  - Checkout shows the price in US dollars, euros or Swedish kronor, depending on where you are. Payment is handled by Polar.
  - [Buy it here](https://buy.polar.sh/polar_cl_jmw52PnZwQ05vyy59dhzl0Mb4k57hJYZ3suST0tkgCK).
- **Activate:**
  - Get your key (`AURORA-…`) from the order confirmation email, or sign in to the [Polar customer portal](https://polar.sh/moran-software/portal) with your email.
  - In the app, choose **Northglow Tracker ▸ Enter License Key…** (or click the TRIAL badge), paste the key and click **Activate**.
  - This needs an internet connection once. After that the app also works offline.
- **Move to another Mac:** go to **Settings ▸ License ▸ Deactivate This Mac**, or free a Mac in the [Polar customer portal](https://polar.sh/moran-software/portal).

## Good to know

- **MP3 export** uses the free LAME encoder (or ffmpeg) if it is installed, for example with `brew install lame`. WAV, M4A and stems need nothing extra.
- **MOD export** is for Amiga and ProTracker compatibility, so envelopes, auto-vibrato and channel effects can't be stored there. XM can't hold channel effects either. Use .atrk to keep everything.
- **Autotune** follows one note at a time, which suits vocals, leads and bass. Since every tracker channel plays one note at a time, that covers most uses.
- **3D positioning** is made for headphones. On speakers you mostly hear panning and distance.
- **Audio Units:** effects on channels and the mix, and instruments in instrument slots. On Apple Silicon a plug-in needs a native (or universal) version. A plug-in that only runs in its own process works while you play but is skipped when exporting.
- **Audio tracks and automation** are saved in .atrk only. Stem export writes one extra WAV per audio track.
- **Updates:** once a day at launch, the app looks at this page for a newer version and offers to download it. Turn it off, or check by hand, in **Settings ▸ Updates** or with **Northglow Tracker ▸ Check for Updates…**. Nothing about you or your Mac is sent.
- **Command line:** the app can render a song without its window: `"Northglow Tracker.app/Contents/MacOS/NorthglowTracker" --render song.xm out.wav`.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues).

© 2026 Mikael Moran. All rights reserved.
