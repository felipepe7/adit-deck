# Calendar data refresh

`refresh.mjs` rebuilds two generated files from raw pulls:

- `calendar/stats.js`: per-platform numbers for every calendar post (Instagram, Facebook, LinkedIn, TikTok, YouTube from Metricool) plus the Facebook group post log.
- `calendar/groups-list.js`: the sponsored groups and the full group list from the FB Groups Mastersheet.

Never edit those two files by hand. Content (captions, plans, the November group menu) lives in `calendar/weeks.js` and `calendar/groups.js`.

## Run it

1. Put the raw pulls in a folder (any of them can be missing; the last known numbers for that source are kept).
2. `node tools/refresh.mjs --in <folder>`
3. Read the output. `tools/last-refresh.json` lists anything it matched on its own and anything it could not place.
4. Commit `calendar/stats.js`, `calendar/groups-list.js`, `tools/post-map.json` and `tools/last-refresh.json`, then push to main.

## Raw pulls

Metricool, brand id `6357642` (Adit), from `2026-09-27T00:00:00-07:00` to now. Save each result exactly as returned (`{"rows": [...]}`), with the metrics in this order:

| File | Metric ids, in order |
|---|---|
| `ig_reels.json` | IGRE02, IGRE06, IGRE03, IGRE23, IGRE24, IGRE10, IGRE07, IGRE21, IGRE12, IGRE11 |
| `ig_posts.json` | IGPO02, IGPO06, IGPO03, IGPO07, IGPO28, IGPO14, IGPO13, IGPO08, IGPO27, IGPO15, IGPO29 |
| `fb_reels.json` | FBRE02, FBRE06, FBRE05, FBRE10, FBRE13, FBRE08, FBRE11 |
| `fb_posts.json` | FBPO02, FBPO06, FBPO07, FBPO03, FBPO11, FBPO12, FBPO13, FBPO08, FBPO14, FBPO16 |
| `li_posts.json` | LIPO02, LIPO08, LIPO04, LIPO12, LIPO16, LIPO13, LIPO10, LIPO18 |
| `tt_posts.json` | TKPO02, TKPO03, TKPO05, TKPO07, TKPO08, TKPO09, TKPO10, TKPO15 |
| `yt_videos.json` | YTVP02, YTVP05, YTVP17, YTVP06, YTVP08, YTVP09, YTVP11 |

Google Sheets, saved as returned (`{"values": [...]}`):

| File | Spreadsheet | Range |
|---|---|---|
| `groups_all.json` | FB Groups - Mastersheet `1Igp0VactRiADil_jTmBdUm93vZhSxG5cpC7Mk1nq9cc` | `'All groups'!A1:E200` |
| `groups_sponsored.json` | same | `'Sponsored groups'!A1:F100` |
| `post_log.json` | Adit FB Groups · Group Post Log `1uCEDkEqcjAUYtKE1lgm3mPFhb5fdfZUdGNzs89ny4CA` | `'Post Log'!A:M` |

## Matching posts to calendar days

`post-map.json` says which native post belongs to which day (`<week id>/<day id>`). Instagram matches by the `ig` link in `weeks.js` when there is one. Everything else is matched by date (the day before to four days after) and caption similarity, then written into `post-map.json`. Posts that are not part of the calendar (Adit's own event posts, testimonial uploads) go in `_ignore`. A day shows as Posted on the site as soon as it has numbers.

# Card previews

The glance cards (desktop deck and phone strip) and the Facebook Groups menu cards play small silent loops instead of the full videos. Each video in `calendar/media/<week>/` gets one at `calendar/media/<week>/p/<same name>.mp4`: 432px wide, no audio, a reel's first 8 seconds or a carousel's whole motion version, ending in a short dissolve so the loop never jumps.

After adding or replacing any video, run `tools/previews.sh` (needs ffmpeg) and commit the new `p/` files. It only rebuilds previews that are missing or older than their video; `-f` rebuilds all. If a preview is missing the card falls back to the full file, so nothing breaks, it just loads heavier.

A carousel day whose `slides` include an `.mp4` (the motion version) shows that video on its card. Image-only carousels crossfade on the card.

# Waitlist re-versions of Josh's reels

`waitlist_patch.py` takes one of Josh's finished Dan Martell-style reels (the Oct 18 to 19 cuts in `Adit Reel Work/josh/dm` on Felipe's Mac) and swaps the old "$1,000" CHALLENGE sticker and end card for the waitlist version ("Comment the word CHALLENGE to join the waitlist · $10,000 in prizes"). It redraws both with the exact geometry and motion of the original compositor, finds where the old sticker and end card sit in that reel (position, start frame, end card frame), and covers them frame by frame, so the old graphics never show. Audio is copied untouched.

    python3 tools/waitlist_patch.py "<reel v1>.mp4" out.mp4            # writes out.mp4 + out.mp4.json (detected timings)
    python3 tools/waitlist_patch.py "<reel v1>.mp4" out.mp4 --detect-only

It needs the fonts, Font Awesome and the flat Adit logo from `Adit Reel Work/josh/dm/pipeline/adit_reel_pipeline.tgz`, unpacked into a `pipe/` folder next to the script (`pipe/fonts`, `pipe/fa`, `pipe/broll`), plus numpy, scipy and Pillow. Run one reel at a time on a small machine; each run holds about 1.4 GB. Re-versioned Nov 1: C7673, C7674, C7675, C7680, C7681, C7683. The prize line comes from the `PRIZE` environment variable (default `$10,000`, so the line reads "$10,000 in prizes"); on Nov 2 all six were re-cut from the v1 originals with `$10,000`, plus C7682 (the tech tier list, TikTok Nov 3). `tools/pipe/` is git-ignored.

# Joe Morales calendar

Same refresh, pointed at Joe's calendar with `--cal joemorales/calendar`. Pull the same Metricool files from brand id `8257193` (Joe Morales), from `2026-12-07T00:00:00-08:00` to now, into their own folder (no group sheets):

    node tools/refresh.mjs --cal joemorales/calendar --in <folder of Joe's pulls>

It writes `joemorales/calendar/stats.js`, plus Joe's own `post-map.json` and `last-refresh.json` next to it (Adit's map in `tools/` is never touched). Commit those three and push to main. A post shows as Posted on Joe's calendar as soon as it has numbers.

The Content Bank (every filmed piece still to be made) lives in `joemorales/calendar/bank.js`. When a bank item is finished, move it into a week in `weeks.js` and drop it from the bank.
