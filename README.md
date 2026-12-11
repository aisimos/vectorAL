# vectorAL — Audio Analysis Suite

**By Alex Psaltakis Software © 2027**

Single-screen, real-time audio metering and processing for Windows. Goniometer/vectorscope, phase
correlation with an out-of-phase guard, peak + 4× true peak, BS.1770-4 LUFS loudness, FFT spectrum,
mono fold-down, plus an EQ / compressor / denoiser suite and 24-bit WAV recording.

## Ready to run: `vectorAL.exe` (native desktop app)

`vectorAL.exe` is a real Windows application — **no browser, no tabs, no address bar**:

1. Double-click **`vectorAL.exe`** (project root, `dist/`, or `public/`).
2. A native vectorAL window opens (Win32 window hosting the UI through Microsoft WebView2, which
   ships with Windows 10/11). Browser right-click menus are disabled; vectorAL draws its own.
3. The WASAPI loopback bridge starts automatically, so whatever you hear is metered and recordable.
4. Launching again brings the existing window to the front (single instance).

The WebView2 SDK and loaders (x86 + x64) are embedded in the EXE and unpacked to
`%LOCALAPPDATA%\vectorAL\runtime` on first launch. If the WebView2 runtime is missing,
vectorAL falls back to an Edge/Chrome app window automatically. `vectorAL.exe --browser` forces that mode.

## Multitrack editor & mixer

- **5 tracks** (up to 8) on one timeline. Click a track chip (T1…T5) to edit it; playback mixes all tracks.
- **Record / overdub:** arm a track (● in the mixer or the track's right-click menu), choose
  **Punch** (replace) or **Overdub** (layer on top), press **Rec → Tn**. Recording starts at the playhead
  while the other tracks play.
- **Clipboard & basics:** Cut `Ctrl+X`, Copy `Ctrl+C`, Paste insert `Ctrl+V` / replace / mix `Ctrl+Shift+V`,
  Delete `Del`, Duplicate `Ctrl+D`, Select all `Ctrl+A`, Deselect `Esc`, Trim `Ctrl+T`, Silence `Ctrl+L`,
  Insert silence, Undo `Ctrl+Z` / Redo `Ctrl+Y` (50 levels + history menu), Play `Space`, Loop `L`,
  `Home`/`End`, gain, normalize, fades, reverse, phase invert, swap/mono/channel copy, DC removal,
  copy or move regions to other tracks, zoom to selection, export selection / track / mix.
- **Mixer:** per-channel fader (−∞…+12 dB, console law) with peak meter, 3-band EQ (120 Hz shelf,
  1 kHz bell, 8 kHz shelf), pan, Mute, Solo, record-arm, rename, import, duplicate, move, delete,
  plus a master bus fader feeding the Pro-FX chain. Bounce renders the mix to a new track.
- **Right-click menus** everywhere: waveform, track chips & lanes, mixer strips, module headers and
  empty background (workspaces, modules, record, hold, reset).

## Modules

| Module | Purpose |
|---|---|
| Vectorscope | Stereo field, correlation arc, L/R level strips |
| Spectrum | 8192 FFT, log axis, peak hold, hover readout |
| Loudness | BS.1770-4 M/S/I loudness, LRA, target −14/−16/−23 |
| Phase | Correlation history, mono fold-down loss, threshold |
| Peaks | True peak, hold, overload latch, history |
| Phase Alert | Latched out-of-phase events and polarity view |
| **Processing** | **6-band parametric EQ (draggable curve), compressor with GR meter, denoiser** |
| **Record** | **Captures the processed monitor stream to 24-bit WAV, auto-save** |
| **Mixer** | **Faders, 3-band EQ, pan, mute/solo/arm per track + master** |

Presets: **Full**, **Mix**, **Processing**, **Master**. Modules toggle with `1–8` or the chip menu
(focus / hide). `H` holds meters, `R` resets the session, `Space` toggles demo monitoring.

## Source menu: speaker tools

The old capture setup is gone. The source panel now contains:

- **Desktop loopback status** — auto-connected by the EXE, no setup.
- **Signal generator** — sine tone 20 Hz–20 kHz, log slider + presets, **L / L+R / R** channel
  routing for speaker identification, one-click 20 Hz → 20 kHz sweep.
- **Other capture methods** (collapsed) — browser tab/screen capture, microphone/loopback devices,
  and the built-in demo mix.

## Recording

The REC transport in the module bar or the Record card captures the post-EQ/compressor/denoiser
monitor stream. Takes save as stereo 24-bit WAV at the source sample rate (`vectorAL-take-…wav`),
with auto-save on stop, save-again, clear, duration, size and peak readouts.

## Build

```bash
npm install && npm run dev      # development
npm run build                   # single-file dist/index.html
bash scripts/build-portable.sh  # payload HTML → vectorAL.exe → hosted HTML with embedded EXE
```

`scripts/build-portable.sh` rebuilds the EXE from `native/VectorALPortable.cs`, re-embeds it as
base64 into the hosted page, and synchronises `vectorAL.exe` / `vectorAL.html` across the project and
`dist/`. `portable.sha256` records the shipped binary hash.

The hosted page also offers *Get the app files → Download vectorAL.exe*; the portable app serves its
own binary over the bridge port, so the download is always byte-identical.

## Notes

- Windows uses WASAPI loopback — no driver, no checkbox, no tab sharing.
- macOS cannot tap system audio from a browser; use BlackHole 2ch and select the loopback input.
- Linux: select a PipeWire/PulseAudio monitor source.
- All DSP runs locally; captured audio never leaves the machine.
- SmartScreen may warn once on first run of a new unsigned EXE — *More info → Run anyway*.
