# SOUND BUTTON IN SIGNAL SYSTEM 🎵🔧

**Short description:**
A tiny MATLAB GUI that creates clickable sound buttons to play synthetic audio waveforms and show their waveforms. The GUI is implemented in `sound_buttons.m` (main function: `createSyntheticSoundButtons`).

---

## 🔍 Features

- 6 synthetic sounds generated programmatically:
  - **Sine** (440 Hz)
  - **Square** (440 Hz)
  - **Sawtooth** (440 Hz)
  - **Chirp** (220 → 1000 Hz)
  - **Cosine** (380 Hz)
  - **Chirp + Sine** (combined)
- Click a button to play the sound and open a plot of the waveform.

---

## ⚙️ Requirements

- MATLAB (R201x or later)  
- **Signal Processing Toolbox** (for `chirp`, `square`, `sawtooth` functions)

> NOTE: The file is currently named `sound_buttons.m` but defines `createSyntheticSoundButtons()` as the top-level function. For MATLAB compatibility and clarity, you may want to rename the file to `createSyntheticSoundButtons.m`.

---

## 🚀 How to run

1. Open MATLAB and set the current folder to this project directory (where `sound_buttons.m` is located).  
2. In the MATLAB Command Window, run:

```matlab
createSyntheticSoundButtons
```

3. A GUI window will appear. Click any numbered **Sound** button to play the corresponding sound and view the waveform.

---

## 🛠 How it works (brief)

- Sampling frequency `fs = 44100` Hz, duration `1` s.
- A cell array of function handles (`equations`) generates audio samples from a time vector `t`.
- Each button calls `playSound` callback to:
  - Generate audio using the selected equation
  - Play audio with `sound(audio, fs)`
  - Plot the waveform in a new figure

---

## ➕ Extending / Customizing

- Add new sounds by appending a function handle to the `equations` cell array in `sound_buttons.m`, e.g. `@(t) sin(2*pi*660*t)`.  
- Change sampling frequency or duration by modifying `fs` and `duration` variables.
- Improve UI labels or layout in the button creation loop.

---

## 📁 Files

- `sound_buttons.m` — GUI and sound generation code

---

## 📝 License

MIT License — feel free to reuse and modify.

---

## 🙋 Contact

If you want changes or enhancements (different sounds, longer durations, save to file, etc.), open an issue or message me with details.

---

> Tip: Use `<kbd>Ctrl+C</kbd>` / `<kbd>Ctrl+V</kbd>` for quick copying of commands into MATLAB. 😄
