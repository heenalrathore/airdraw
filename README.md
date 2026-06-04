# Neon Air Draw ✍️🖐️

Write, pick & place words **in the air** — a neon / glassmorphism hand-tracking
drawing app that runs entirely in your browser. Point your index finger at the
webcam to draw glowing strokes, then use simple hand gestures to grab, move, and
erase them. No build step, no install, no server-side processing — your camera
feed never leaves your machine.

Powered by [MediaPipe Hands](https://developers.google.com/mediapipe) for
real-time hand-landmark detection and the HTML5 Canvas 2D API for the neon
rendering.

## ✨ Features

- **Air drawing** — track a single hand and paint smooth, glowing neon strokes
  with your fingertip.
- **Gesture controls** — switch tools just by changing your hand shape (see
  below); no buttons needed.
- **Grab & move** — pinch up two fingers to pick up a whole word/cluster and
  drag it anywhere on screen.
- **Erase** — open palm acts as a soft eraser that removes strokes near your hand.
- **Color & brush size** — six neon swatches, a custom color picker, and a
  brush-size slider in the glassmorphism top bar.
- **Undo / Clear** — buttons in the UI, plus keyboard shortcuts.
- **100% client-side** — uses your webcam locally; nothing is uploaded.

## 🖐️ Gestures

| Gesture | Hand shape | Action |
| --- | --- | --- |
| ☝️ Index up | Index finger only | **Draw** a stroke |
| ✌️ Two fingers | Index + middle up | **Grab & move** a word/cluster |
| 🖐️ Open palm | 3–4 fingers up | **Erase** nearby strokes |
| ✊ Fist | All fingers curled | **Pause** (do nothing) |

A live status pill in the top bar shows the currently detected mode, and an
on-canvas cursor previews the active tool's radius.

## ⌨️ Keyboard shortcuts

- `Ctrl/Cmd + Z` — undo the last stroke
- `Esc` — clear the entire canvas

## 🚀 Run locally

It's a single static HTML page, so any static file server works:

```bash
npx serve .
# then open the printed URL, e.g. http://localhost:3000
```

You can also open `index.html` directly in a browser, but **camera access
requires a secure context** — i.e. `https://` or `localhost`. A plain
`file://` open may block the webcam in some browsers.

When the page loads, click **Enable Camera & Start** and allow the camera
permission. The first launch downloads the MediaPipe hand-tracking model, so
give it a few seconds.

## 🌐 Deploy

Being a pure static site, it deploys to any static host (Vercel, Netlify,
GitHub Pages, etc.) with no configuration. Serve `index.html` from the site
root and ensure it's served over HTTPS so the camera works.

## 🛠️ Tech stack

- **[MediaPipe Hands](https://developers.google.com/mediapipe)** + Camera Utils
  (loaded from the jsDelivr CDN) for real-time hand landmark detection
- **Vanilla HTML / CSS / JavaScript** — no bundler, no framework, no
  dependencies to install
- **Canvas 2D** for the neon glow stroke rendering
- Glassmorphism UI with CSS custom properties and `backdrop-filter`

## 📁 Project structure

```
airdraw.html/
├── index.html    # main app — open this
├── airdraw.html  # identical copy of the app
└── README.md
```

`index.html` and `airdraw.html` are the same single-file application; all
markup, styles, and logic live inline in one file.

## 🌍 Browser support

Works in modern Chromium-based browsers (Chrome, Edge) and recent Firefox /
Safari that support `getUserMedia` and WebAssembly. A webcam is required.

## 🔒 Privacy

All hand tracking and rendering happen locally in your browser. The webcam
stream is processed on-device and is never recorded or transmitted.

## 📄 License

No license specified yet. Add one (e.g. MIT) before sharing publicly if you
want to allow reuse.
