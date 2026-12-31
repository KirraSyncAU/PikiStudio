![PikiStudio](assets/banner.svg)

# PikiStudio — Free Open-Source Video Editor

No subscriptions. No watermarks. A video editor that runs locally in the
browser on phone and computer (Windows, macOS, Linux, ChromeOS, Android, iOS).
Your media stays on your device — nothing is uploaded.

PikiStudio began as Arib Mahmud's PikiSpace / PikiCut project and is now
developed as a KirraSyncAU project.

**Concept and creation: Arib Mahmud.**


<!-- kirra-e8-security -->
## 🛡 Security first — Essential Eight aligned

![Security first](https://img.shields.io/badge/Security-first-6d28d9) ![Essential Eight aligned](https://img.shields.io/badge/Essential%20Eight-aligned-0f766e) ![Password recovery](https://img.shields.io/badge/Password-recovery%20added-16a34a) ![No backdoor](https://img.shields.io/badge/No-backdoor%20%2F%20no%20default%20password-b91c1c)

**PikiStudio is built security-first, following the Australian Cyber Security Centre (ACSC) Essential Eight.** Security is not an add-on: it is part of the KirraSyncAU Build SOP applied to every project — secure sign-in, least-privilege access, patching, backups, audit logging, and plain-English guidance for normal users. *(Essential Eight aligned/followed — this is a design and build standard, not a formal ACSC certification.)*

- **Local-first, no account needed** — projects stay on your device, so there is no app password to steal or forget.
- **Password recovery where a KirraNAS connection is used** — one-use recovery codes shown once at setup (copy / download / print, saved-securely tick), TOTP two-factor authentication, and NAS-admin/console recovery for the owner. **No backdoor and no default/master password.**
- **Essential Eight in practice** — application control and patching guidance, restricted admin privileges, multi-factor authentication, regular backups with restore testing, and hardening defaults are built into setup, Pre-Install/Post-Install and Help guidance across KirraSyncAU apps.

![PikiStudio secure sign-in — password eye, strength meter, Essential Eight card and password recovery](docs/screenshots/login-essential-eight.svg)

📖 Full guide: [docs/ACCOUNT-RECOVERY.md](docs/ACCOUNT-RECOVERY.md) — recovery codes, 2FA, SSO/console reset, and what to do if you are locked out.
<!-- /kirra-e8-security -->

## Use it live (web app)

**Live link: https://kirrasyncau.github.io/PikiStudio/**

All asset paths are relative, so the same folder works at that URL, on any
static host, from a local server, or from disk. The app shell (editor,
styles, icons, font) is vendored in this repo — first load makes **zero
external requests**, and after the first load the service worker precache
makes it work fully offline.

> Maintainer note — enabling the live link (one time): the GitHub
> connector used for pushes cannot change Pages settings, so in the
> repository on GitHub go to **Settings → Pages → Build and deployment →
> Source: Deploy from a branch → Branch: `main`, folder: `/ (root)` →
> Save**. GitHub then publishes https://kirrasyncau.github.io/PikiStudio/
> within a minute or two. (`.nojekyll` is included so files are served
> exactly as committed.)

## Documentation & screenshots

**📖 [User Guide with screenshots](docs/USER-GUIDE.md)** — getting
started on phone and computer, PWA install, projects, timeline
editing, captions/auto-captions, templates/stickers, MP4/WebM export,
offline use, KirraNAS import/save/export, privacy, honest limits,
troubleshooting and shortcuts. See also the
[documentation index](docs/README.md) and [roadmap](docs/ROADMAP.md).
The guide is also linked from inside the app (**Help → About →
User Guide**; the small `v0.6.0` version label and the PikiStudio logo
open the same dialog). Version history is in
[CHANGELOG.md](CHANGELOG.md).

![PikiStudio editor with the demo project: media library, preview, inspector and multi-track timeline](docs/screenshots/editor-desktop.svg)

*Editor (desktop, built-in demo project).*

![PikiStudio home page at phone width](docs/screenshots/home-phone.svg)

*Home page at phone width.*

![Export dialog: destination presets, resolution, format and bitrate](docs/screenshots/export-desktop.svg)

*Export dialog — MP4/WebM/PNG, up to 8K, no watermark.*

More screenshots (captions, templates, KirraNAS picker, phone editor)
are in the [User Guide](docs/USER-GUIDE.md). Screenshots show the real
app with the demo project and sample file names only.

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

## Features in v0.6.0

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
- **Live export estimate (v0.5.2)**: the export dialog shows project
  length, output dimensions/fps/format (including the honest
  MP4→WebM fallback), frame count, estimated render time and file
  size, updating as you change any setting or destination. Browser
  export is realtime capture, so the estimate is about the project
  length, shown as a range widened by resolution/fps/effects/clip
  load and a per-device speed factor learned from your past exports
  on that device. Size is (video bitrate + ~192 kbps audio) × length
  (PNG: a rough dimensions-based guess). During export the progress
  line shows elapsed time and time left; afterwards it reports the
  actual time and size next to the estimate
- Share/export presets that open the platform upload page or the device
  share sheet; no login tokens are stored
- **Fully offline (v0.4.0)**: Tailwind, Lucide icons and the Inter font are
  vendored locally (`vendor/`, licences in `LICENSES/`), so first load
  needs no CDN and makes zero external requests; the service worker
  precaches the whole app shell for offline use afterwards
- **Editing depth (v0.4.0)**:
  - Undo/redo across add/delete/move/trim/split/text/captions/templates/
    speed/freeze/reverse/beat markers, with keyboard shortcuts
    (Ctrl/Cmd+Z, Ctrl/Cmd+Shift+Z or Ctrl+Y redo, Space play/pause,
    S split, F freeze, R voiceover, Delete, arrow keys nudge playhead,
    Shift+arrows 1s, Home/End — full list in the in-app help)
  - Per-clip **speed control with ramp** (start speed to end speed) for
    video and imported audio; timeline length stays fixed, so speed
    changes how much source plays inside the slot (pitch shifts like tape)
  - **Freeze frame** (3s still of the current frame at the playhead) and
    **reverse clip** (frame-seeked playback backwards; smoothest on
    short clips)
  - **Voiceover recording** (microphone to audio clip at the playhead,
    saved on-device, mixed into exports; honest messages where the
    browser or permission does not allow it)
  - **Imported-media audio in the export mix**: uploaded audio tracks,
    voiceovers and the audio inside uploaded video clips are routed
    through Web Audio into both preview and the exported file, honouring
    clip timing, volume, mute, speed and noise reduction. (Media imported
    from a cross-origin URL without CORS still plays in preview but
    cannot be captured into the export — download and import the file
    instead.)
  - **Beat detection**: simple local energy-onset analysis puts beat
    markers on the timeline ruler (best on music with a clear beat)
  - **Noise reduction** toggle per audio/video clip: 120 Hz high-pass
    plus a dynamics gate-style compressor, in preview and export

## On KirraNAS (v0.6.0)

PikiStudio is a built-in KirraNAS app — no Docker, no extra install, no
separate account. On your NAS open **Installed Apps → PikiStudio**
(or the App Store card) and choose **Continue with KirraNAS**; the
editor opens at `https://<your-nas>:8768/apps/pikistudio/` behind your
KirraNAS login, signed in as you. Opening that address directly also
asks for your KirraNAS login first — there is no PikiStudio password.

Inside KirraNAS you also get:

- **Import from NAS** (Media tab / NAS button): browse your home
  folder, pools (`/srv`), mounts/shares (`/mnt`) and configured shares
  you have permission for, and import video/photo/audio straight into
  the project (progress shown).
- **Save project to NAS**: writes `<project>.pikistudio.json` to a
  folder you pick.
- **Export → KirraNAS destination**: pick a NAS folder, export as
  usual; the rendered MP4/WebM/PNG is saved to that folder with upload
  progress and the exact saved path shown in the export window.
- **Python render engine (v0.6.0)**: in Export, pick **KirraNAS
  engine** to render with FFmpeg on the NAS instead of realtime in
  your browser — background job with progress/ETA/cancel, result saved
  to your chosen NAS folder with the exact path and actual-vs-estimate
  time shown. Built in and zero-setup on KirraNAS (FFmpeg ships with
  its installer); optional native systemd / Docker service and a
  desktop CLI live in [`render-engine/`](render-engine/README.md) +
  [`pikirender.py`](pikirender.py). Before rendering, a **preflight**
  lists every approximation for you to confirm — built-in synth
  music/SFX and browser TTS are silent in engine renders, procedural
  scenes/green-screens and some animations/effects are approximated,
  speed ramps use average speed; caps are 200 clips / 2 hours /
  2160p / 8 GB staged media. NAS media is referenced in place
  (permissions checked), device media uploads into your job's private
  staging, the server never fetches URLs, and jobs are private to
  you. Browser export always stays available, including on failure.

Standalone PikiStudio (this repo on GitHub Pages, a local server or a
file) hides all NAS controls, makes no NAS requests, and keeps working
fully offline exactly as before. Concept and creation: Arib Mahmud.

## Known gaps / roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md). The editor stays HTML/PWA
everywhere; the optional Python render engine behind it on
KirraNAS/desktop shipped in v0.6.0 (above). Planned next: batch export,
proxies and local AI features — while browser export remains the
always-available fallback. In short:
background removal beyond
chroma key is deferred — doing it well in-browser needs a large ML model
download, which would break the zero-external-requests offline promise;
chroma key remains the built-in tool. Voice auto-captions depend on browser
speech recognition (Chrome/Edge best; may use the vendor's online service,
not guaranteed offline; iOS Safari limited) — manual captions and
SRT/WebVTT always work. Reverse is frame-seeked (smoothest on short
clips), speed changes pitch, and beat detection is a simple onset guide,
not a metronome.

## Third-party licences

Vendored dependencies keep their own licences: Tailwind CSS (MIT), Lucide
icons (ISC), Inter font (SIL OFL 1.1). See `vendor/README.md` and
`LICENSES/`.

## Licence

MIT — free for personal and commercial use. See [LICENSE](LICENSE) and
[COPYRIGHT.md](COPYRIGHT.md).

KirraSyncAU builds open, secure, subscription-free software.
