---
name: aftershock-packaging
description: End-to-end YouTube lifecycle skill for The Aftershock covering Stage 1 (weekly topic scouting & scoring), Stage 8 (titles via title.py, 21-formula hooks via hookscore.py, SEO description, chapters via chapters.py, mandatory PD/CC/Pexels/Incompetech/trademark credit blocks), and Stage 9 (3 Shorts cut from the long video, comment triage, +48h retention audit via retention.py). Always checks vidiq_balance before paid VidIQ calls and tracks gates in stage-log.md.
---

# The Aftershock — Packaging, Scouting & Post-Publish Lifecycle

Covers **Stage 1 (Scout)**, **Stage 8 (Package)**, and **Stage 9 (Post-Publish)** of the weekly Aftershock cadence. All helper scripts live in `scripts/` inside this skill folder.

## 1. Stage 1 — Weekly Scout (Monday)
1. Check `vidiq_balance` before any paid VidIQ call (keyword research costs credits).
2. Run outlier/trend scan (`scripts/swipe.py`, `vidiq_outliers`, `vidiq_trending_videos`, plus live news hook with an exact date).
3. Score 3–5 ideas on `0–10` across **News Heat**, **Niche Proof**, **Visual Map/Footage Potential**, and **Primary-Source Depth** (`0–100` composite).
4. Write candidate ideas into `dashboard/pipeline_data.json` so the creator can pick **Go / Later / No**. Never start paid work before approval.

## 2. Stage 8 — Pre-Publish Packaging (Saturday)
Run every check and log `✅` / `⚠️` in `<episode>/stage-log.md`:
1. **Titles (`scripts/title.py`):** Draft 10 thesis/stakes titles, score all 10, keep top 3 (`vidiq_score_title` if credits approved).
2. **Hook Check (`scripts/hookscore.py`):** Score 5 opening hooks against the 21 formulas during Stage 3 scripting; verify the final opening delivers on the title promise within `0:00–0:45`.
3. **Thumbnail (`aftershock-thumbnail`):** `1280x720`, `< 2 MB`, `<= 3 words` that complement (never repeat) the title, verified at `120x68` phone size.
4. **Chapters (`scripts/chapters.py`):** First chapter at `00:00`, `>= 3` chapters, each `>= 10s`, synced to actual rendered master timecodes.
5. **SEO Description & Complete Legal Credits:**
   - First 2 lines hook the search query + stakes (natural prose, `<= 15` tags).
   - **Mandatory credits block** generated directly from `commons_log.csv` + `footage_log.csv` + `script_full.md` (`[S1–SN]`):
     - Every CC BY / CC BY-SA Wikimedia photo (author, title, licence)
     - Every Incompetech Kevin MacLeod music track (CC BY 4.0)
     - Pexels & NASA/Copernicus imagery credits
     - `"Company logos are trademarks of their respective owners, shown for identification only."`

## 3. Stage 9 — Post-Publish (Sunday -> +48h)
1. **3 Shorts (Day 0–1):** Cut 3 self-contained `35–55s` vertical `9:16` clips from the highest-stakes turns, each with a newly scripted cold-open line scored via `scripts/hookscore.py`.
2. **Comment Triage:** Draft concise factual replies for top viewer questions (creator posts them).
3. **+48h Retention Audit (`scripts/retention.py`):** Analyze YouTube Studio CSV export for hook drop (`0–30s`), cliffs, and gradual slides; log 1 concrete fix for the next episode.

## Bundled Scripts (`scripts/`)
- `title.py` — Title scoring rubric
- `hookscore.py` — 21-formula hook scorer
- `chapters.py` — YouTube chapter validator & formatter
- `swipe.py` — Niche outlier/viral research helper
- `deadair.py` — Voiceover dead-air detector
- `retention.py` — YouTube Studio CSV retention curve analyzer
