# PikiStudio — Free Open-Source Video Editor

No subscriptions. No watermarks. A video editor that runs locally in the
browser on phone and computer (Windows, macOS, Linux, ChromeOS, Android, iOS).
Your media stays on your device — nothing is uploaded.

PikiStudio began as Arib Mahmud's PikiSpace / PikiCut project and is now
developed as a KirraSyncAU project.

**Concept and creation: Arib Mahmud.**

## Quick start (no install)

Open `index.html` in a browser, or serve this folder:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Install as an app (PWA)

Serve/host this folder over HTTP(S), open it in Chrome, Edge or Safari, then:

- **Windows / macOS / ChromeOS:** click the **Install** icon in the address bar.
- **Android (Chrome):** tap `⋮` → **Install app / Add to Home screen**.
- **iPhone / iPad (Safari):** tap **Share** → **Add to Home Screen**.

## Features in v0.1.0

- Home page with **New Project** and a local **Existing Projects** library
- Multi-track timeline (overlay/green screen, text, video, audio) with drag,
  trim, split, duplicate, snap and zoom
- Real-time chroma key (green-screen removal) plus built-in animated
  green-screen overlays
- Built-in royalty-free Web Audio music loops and sound effects
- Import video, image and audio files — local and private
- Colour grading, filters, video effects, transitions and Ken Burns
  keyframe zoom
- Text overlays and captions
- Export WebM video (up to 8K UHD settings) or a full-resolution PNG snapshot
- Share/export presets that open the platform upload page or the device
  share sheet; no login tokens are stored

## Known gaps / roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md). In short: MP4 export, durable
project saving in IndexedDB, and fully offline use without CDN dependencies
(Tailwind, Lucide icons and Google Fonts currently load from CDNs, so first
load needs internet).

## Licence

MIT — free for personal and commercial use. See [LICENSE](LICENSE) and
[COPYRIGHT.md](COPYRIGHT.md).

KirraSyncAU builds open, secure, subscription-free software.
