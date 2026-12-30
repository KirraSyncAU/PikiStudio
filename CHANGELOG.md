# Changelog

All notable changes to PikiStudio are recorded here. PikiStudio is a
KirraSyncAU project — concept and creation: **Arib Mahmud** — released
under the MIT licence (see [LICENSE](LICENSE)).

## Unreleased

- Help → About: a Help button and a small `v0.6.0` version label in the
  header (the PikiStudio logo also opens it) now open a Help → About
  dialog showing the version/build, GitHub repository and organisation,
  releases, this changelog, issue reporting, the user guide, licence and
  copyright details, and a "Copy system info" button that copies only
  version/browser/screen/media-API details — no secrets and no project
  or media data.

## 0.6.0 — 2026-12-25

- Python render engine MVP (`pikirender.py`, standard library + FFmpeg):
  preflight warnings/estimate, private jobs, progress/ETA/cancel and
  caps, with a KirraNAS engine export option (hidden standalone).
- NAS import path stamping + media manifest.
- Inter font shipped; native systemd/Docker/desktop CLI in
  `render-engine/`; docs and screenshot. Browser export stays the
  fallback.

## 0.5.2 — 2026-12-25

- Live export estimates: dialog panel (length, output dimensions/fps/
  format including the honest MP4-to-WebM fallback, frames, estimated
  time about realtime with a load/device-adjusted range, estimated size
  from bitrate + audio), elapsed + time-left during export, actual vs
  estimate afterwards, and a per-device speed factor learned in
  localStorage. Scrollable export dialog; KirraNAS destination stays
  hidden standalone.

## 0.5.1 — 2026-12-24

- User Guide with real screenshots (`docs/USER-GUIDE.md` +
  `docs/README.md` index): getting started on phone and computer, PWA
  install, projects/autosave, import, timeline editing, captions and
  voice auto-captions + SRT/WebVTT, templates/stickers/aspect/safe
  zones, MP4/WebM/PNG export with honest fallback, offline use,
  KirraNAS open/import/save/export + permissions, privacy, honest
  limits, troubleshooting and shortcuts. Guide linked from the README
  and from the in-app About dialog.

## 0.5.0 — 2026-12-24

- KirraNAS integration: NAS media picker/import, save project and export
  video to NAS folders with progress, identity from the KirraNAS login;
  standalone offline use unchanged.
