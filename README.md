![PikiStudio](assets/banner.svg)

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

## Features in v0.2.0

- Home page with **New Project** and a local **Existing Projects** library
- **Durable autosave**: projects *and imported media* are stored in
  IndexedDB on the device, so work survives reloads and cache/localStorage
  clears; a save-status indicator shows if storage fails (e.g. full disk)
- Multi-track timeline (overlay/green screen, text, video, audio) with drag,
  trim, split, duplicate, snap and zoom
- Real-time chroma key (green-screen removal) plus built-in animated
  green-screen overlays
- Built-in royalty-free Web Audio music loops and sound effects
- Import video, image and audio files — local and private
- Colour grading, filters, video effects, transitions and Ken Burns
  keyframe zoom
- Text overlays and captions
- Export **MP4 (H.264)** or WebM video (up to 8K UHD settings) or a
  full-resolution PNG snapshot, with progress and cancel. MP4 uses the
  browser's native encoder (current Chrome, Edge and Safari); on a browser
  that cannot encode MP4, PikiStudio says so in the export dialog and saves
  an honestly-named `.webm` file instead — never a renamed WebM. Audio codec
  inside MP4 depends on the browser (AAC where supported, otherwise Opus)
- Share/export presets that open the platform upload page or the device
  share sheet; no login tokens are stored

## Known gaps / roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md). In short: fully offline use without
CDN dependencies (Tailwind, Lucide icons and Google Fonts currently load
from CDNs, so first load needs internet; the app still runs if the icon CDN
is unreachable), auto-captions, and templates.

## Licence

MIT — free for personal and commercial use. See [LICENSE](LICENSE) and
[COPYRIGHT.md](COPYRIGHT.md).

KirraSyncAU builds open, secure, subscription-free software.
