# PikiStudio parity & roadmap checklist

Status key: ✅ included in v0.1.0 · 🔜 deferred (planned) · ⛔ out of scope

## First run & install
- ✅ Runs in browser on phone and computer, no account, no install required
- ✅ Installable PWA (manifest + service worker + icon)
- 🔜 Fully offline first load — vendor Tailwind, Lucide and fonts locally
  instead of CDN links

## Projects
- ✅ New Project from home page
- ✅ Existing Projects library (browser-local storage)
- 🔜 Durable project + media saving in IndexedDB (survives cache clears,
  stores imported media, not just settings)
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
- 🔜 Auto-captions / speech-to-text
- 🔜 Templates and sticker/overlay packs
- 🔜 Speed ramping and freeze frames

## Export & sharing
- ✅ WebM export (up to 8K UHD settings), PNG snapshot
- ✅ Platform share presets / native share sheet, no stored login tokens
- 🔜 MP4 (H.264) export — the format most platforms and players expect
- 🔜 Export progress bar with cancel for long renders

## Accounts, cloud, monetisation
- ⛔ Accounts / cloud storage — local-first by design
- ⛔ Subscriptions, watermarks, ads — free and open source

## Verification notes (v0.1.0 import)
- Imported from Arib's original PikiSpace/PikiCut source, cleaned of
  injected third-party canvas scripts and rebranded to PikiStudio.
- Local serve + title/branding + JS syntax checks done at import time;
  full click-through editing/export test on phone and desktop still to do.
