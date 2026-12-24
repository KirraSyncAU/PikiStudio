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

## Features in v0.3.0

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
- Text overlays, plus a real **caption track** (v0.3.0): add/edit/delete
  timed cues, style size/colour/position/background, captions show on the
  preview, on their own timeline lane and are burned into exports;
  **SRT and WebVTT import/export**; **voice auto-captions** using the
  browser's speech recognition where supported (best in Chrome/Edge — it
  may use the browser vendor's online service, is not guaranteed offline,
  and iOS Safari support is limited; where unsupported the app says so and
  manual captions still work fully)
- **Templates** (v0.3.0): aspect presets (9:16 / 1:1 / 16:9 and more) with
  toggleable preview-only safe-zone guides, editable intro/outro/title
  cards (text, duration, colours), one-tap looks for the selected clip or
  all video clips, and a built-in shape/badge sticker pack (star, heart,
  arrow, bolt, check, burst, badge, speech bubble — drawn shapes, editable
  position/scale/colour, rendered in preview and export)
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
is unreachable). Voice auto-captions depend on browser speech recognition
(Chrome/Edge best; may use the vendor's online service, not guaranteed
offline; iOS Safari limited) — manual captions and SRT/WebVTT always work.

## Licence

MIT — free for personal and commercial use. See [LICENSE](LICENSE) and
[COPYRIGHT.md](COPYRIGHT.md).

KirraSyncAU builds open, secure, subscription-free software.
