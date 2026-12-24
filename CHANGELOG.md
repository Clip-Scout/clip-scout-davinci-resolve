# Changelog

## 3.3.0 · 24 December 2026

**New**
- When indexing finishes, Clip Scout offers to sort the footage into Resolve bins: wedding day parts, rings, drone, interviews and audio, with keywords for your own Smart Bins and Camera A / B clip colours (DaVinci Resolve Studio).
- Bins by date and time: everything filmed from one time to another goes into a bin with your name and colour.
- Camera clocks: type when a camera's first clip was really filmed and its whole folder moves. Your files are not changed.
- A "Clip Scout Bins" script in Resolve under Workspace > Scripts > Utility, which never silently overwrites your own edits.

Day parts are picked by AI, so check them. These tools need the full version.

## 3.2.0 · 23 December 2026

**New**
- Raw Cut builds your first edit: cameras synced and stacked, sound recorders on their own tracks, a cut of the length you choose or one Timeline for each part of the day.
- Ceremony, dinner and speeches, first dance and bonfire stay full length. Parts and folders can be renamed.
- Camera noise reduction: each clip is measured and gets a Denoise node you can switch off and on (DaVinci Resolve Studio).
- Exposure and white balance fixer, saved as a new grade version so your own grade is kept.
- Camera A / B clip colours, audio levelling and voice isolation while Raw Cut builds.

**Changed**
- Smart Cut is now Audio, and Stability is now Index.
- Duplicate Finder, clip colours by bin and waveform sync moved to Raw Cut.
- Re-take Finder and Pauses & Filler Words were removed.

## 1.2.0 · 27 November 2026

**New: Colorgrade, Your PowerGrades**
- Apply to All Timeline: a clean 8-node grade on every clip (Noise Reduction, Exposure, White Balance, Primaries / Contrast, Power Window, Skintone, CST, LUT).
- Camera profiles for the CST: Sony S-Log3 / S-Log2, DJI D-Log, Canon Log 2 / 3, Apple Log, Rec.709, or Auto.
- Top 5 favourite LUTs, one click each. Apply and import PowerGrades (.drx) with previews.
- Each clip gets a new grade version, so Undo brings the old grade back.

**New: AI Smart Bins**
- People, the couple, crowds and scenes sorted into real Resolve bins. Name people from their face; names work in Search.

**New**
- Library is the first tab, with a clear "Add a project" guide.
- Timeline switcher in the Resolve status box.
- Time saved per project, for the last 30 days or all time.
- Clean up: free disk space from data Clip Scout can make again.
- How to Use: a full guide for every tool, and how to exclude clips (disabled clips, turned-off or locked tracks, "_skip" folders).
- Updates: a clear "Update available" banner, and a Restart button after installing.

## 1.1.0 · 26 November 2026

**New: Smart Cut**
- Remove pauses and filler words (umm, uh) from your timeline in one click, into a tightened copy.
- Sync camera clips to your audio recorder (Zoom, Tascam, DJI Mic, lavalier) by their sound.
- Retake finder: groups takes of the same shot and suggests the best one.

**Improved**
- Live indexing progress: percent, which clip, and a clear message if something goes wrong.
- Faster first start after installing; no console windows flashing on Windows.
- Pick your own LUTs with your computer's own file browser.
- Show all clips now loads every clip as you scroll.
- The Editor gnome joins the Time saved family.
- Update notices inside the app.

**Fixed**
- Indexing could stop right after pressing Start.

## 1.0.0 · 26 November 2026

First release: search by picture and speech, shaky footage finder, Gem Reel, Log to Rec.709, titles, library and tags, time saved.
