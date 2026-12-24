# PikiStudio parity & roadmap checklist

Status key: ✅ included (v0.2.0 unless noted) · 🔜 deferred (planned) · ⛔ out of scope

## First run & install
- ✅ Runs in browser on phone and computer, no account, no install required
- ✅ Installable PWA (manifest + service worker + icon)
- 🔜 Fully offline first load — vendor Tailwind, Lucide and fonts locally
  instead of CDN links

## Projects
- ✅ New Project from home page
- ✅ Existing Projects library (browser-local storage)
- ✅ Durable project + media saving in IndexedDB (v0.2.0: autosave of
  project state and imported media blobs, restore on reload, survives
  localStorage clears, visible save-status/quota errors, localStorage
  projects migrate in)
- 🔜 Project export/import as a single file for backup and moving devices

## Editing core
- ✅ Multi-track timeline: overlay/green screen, text, video, audio
- ✅ Drag, trim, split, duplicate, snap, timeline zoom
- ✅ Import video, image and audio; media never leaves the device
- ✅ Filters, colour grading, effects, transitions
- ✅ Chroma key (green-screen removal) + built-in animated overlays
- ✅ Text overlays / captions, Ken Burns keyframe zoom
- ✅ Built-in royalty-free music loops and sound effects
- 🔜 Undo/redo history verified end-to-end on every operation
- 🔜 Imported-media audio routed into the export mix
- 🔜 Auto-captions / speech-to-text
- 🔜 Templates and sticker/overlay packs
- 🔜 Speed ramping and freeze frames

## Export & sharing
- ✅ WebM export (up to 8K UHD settings), PNG snapshot
- ✅ Platform share presets / native share sheet, no stored login tokens
- ✅ MP4 (H.264) export (v0.2.0: native browser encoder; honest WebM
  fallback with visible note where MP4 encoding is unsupported — file is
  never a renamed WebM; audio AAC or Opus depending on browser)
- ✅ Export progress bar with cancel (v0.2.0)

## Accounts, cloud, monetisation
- ⛔ Accounts / cloud storage — local-first by design
- ⛔ Subscriptions, watermarks, ads — free and open source

## Verification notes (v0.2.0)
- Fresh-profile headless Chromium test: created project, imported an MP4
  clip, confirmed project + media blob in IndexedDB, reloaded, cleared
  localStorage, reloaded again, reopened the project with media restored,
  added a text clip, exported 480p MP4 and verified with ffprobe
  (H.264 video in an MP4 container). MP4-unsupported fallback selection
  unit-checked by stubbing encoder support (returns WebM/.webm).
- Not yet verified: real phone (Android/iOS Safari) export and restore,
  4K/8K MP4 encode performance, imported-media audio mixed into export
  (synth music/SFX are included; uploaded audio tracks are not yet routed
  into the export mix).

## Verification notes (v0.1.0 import)
- Imported from Arib's original PikiSpace/PikiCut source, cleaned of
  injected third-party canvas scripts and rebranded to PikiStudio.
- Local serve + title/branding + JS syntax checks done at import time;
  full click-through editing/export test on phone and desktop still to do.
