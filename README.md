# AudioVisualiser

A minimal, red-on-black real-time audio visualiser inspired by a motorsport telemetry dashboard.

## Run

Open `index.html` in a current desktop browser. For the most reliable screen-audio capture, serve the folder from localhost (for example, `python -m http.server 8000`) or deploy it to a secure HTTPS host such as GitHub Pages.

1. Select **Connect audio**.
2. Choose the screen, window, or browser tab playing audio.
3. Enable **Share tab audio** / **Share system audio** in the browser's sharing dialog.
4. Select a visualisation, or choose **All visualisations** for the four-panel dashboard.

## Visualisation modes

- Frequency spectrum — logarithmic-style frequency distribution bars.
- Oscilloscope — live time-domain waveform.
- Radial field — circular FFT display.
- Particle field — amplitude-reactive particle network.
- All visualisations — all four views together.

## Browser notes

Screen capture requires a user gesture and a secure context (HTTPS or localhost). Browser support and the audio-sharing checkbox vary by browser and operating system. The app needs an audio track from the screen-sharing prompt; sharing video without audio is not enough. If no audio track is supplied, stop and reconnect with tab/system audio enabled.

Audio is analysed locally in the browser using the Web Audio API. The app does not record, upload, or store audio.
