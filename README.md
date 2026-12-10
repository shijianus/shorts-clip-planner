# Shorts Clip Planner

A single-page web app for YouTubers to turn one long video into Shorts clips.
Built for MLH Global Hack Week: Open Source Week, Challenge 1 — "Build a Mini App with Grok Build".

## What it does

- Enter a long video's title and total duration (`mm:ss`).
- Add highlight clips with a start time, end time, and title.
- Clips longer than 60 seconds are flagged with an "OVER 60s" warning, because Shorts should be 60 seconds or shorter. They are still kept in the list — the warning is a reminder, not a block.
- Clip list is auto-numbered, and each clip can be edited, moved up/down, or deleted.
- Export the clip list as plain text (copy) or as CSV (copy or download as `shorts-clips.csv`).
- Everything is saved in the browser's local storage, so a refresh keeps your video and clips. No account, no upload, no backend, no API keys.

## How to run

Open `index.html` in any modern browser. No build step and no server are needed.
(If your browser blocks local files, serve the folder with any static server, e.g. `python3 -m http.server`, and open `http://localhost:8000/`.)

## How to use

1. Type the long video's title and total duration, e.g. `24:30`.
2. Add a clip: title, start time, and end time, e.g. `03:12` to `03:58` (46s).
3. Repeat for each highlight. Use the ↑ / ↓ buttons to reorder, Edit to change a clip, Delete to remove one.
4. Use **Copy as plain text** or **Copy as CSV** / **Download CSV** to take the list into your editor or spreadsheet.

## Files

- `index.html` — the whole app (HTML + inline CSS/JS, no external dependencies).
- `README.md` — this file.

## MLH submission description

Shorts Clip Planner is a single-page tool that helps YouTubers turn a long video into Shorts clips by planning highlight start and end times, flagging clips over 60 seconds, and exporting the clip list as plain text or CSV.
