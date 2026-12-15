---
name: aftershock-thumbnail
description: Design, render, and QA 1280x720 Split-Era Contrast YouTube thumbnails for The Aftershock (Left = Aged Amber Past, Right = Signal Crimson Today, 2-4 words max, <2 MB) using HyperFrames HTML->PNG + built-in image-generator + 120px mobile legibility check. Use when packaging or testing thumbnails for any Aftershock episode.
---

# The Aftershock — Split-Era Contrast Thumbnail Builder

Build unmistakable, high-CTR `1280x720` (`< 2 MB`) Investigative Noir thumbnails locked to `brand/tokens.json` and `brand/brand-design-system.md` at `$0` tool cost.

## 1. Non-Negotiable Architecture (`Split-Era Contrast`)
1. **Left Half (Past — Aged Amber `#D99B26`):** Archival photo, historical map, treaty, or vintage object desaturated high-contrast with subtle Aged Amber rim/wash.
2. **Right Half (Today — Signal Crimson `#E11D48`):** Modern leader, crisis visual, chokepoint, or active chart lit with crisp Signal Crimson contrast.
3. **Center Seam:** Clean `2px` vertical dossier hairline or subtle torn-paper seam separating the two eras.
4. **Hook Typography:** **2–4 words max** in Bone Paper `#F4EFE6` (`Instrument Serif` or heavy `Inter`), never repeating the video title verbatim—complement the title with curiosity/tension.
5. **Safe Zones:** Keep all text and focal faces clear of the bottom-right YouTube timestamp badge (`x > 1060, y > 620` on 1280×720).

## 2. Production Workflow (`$0` Local)
1. **Generate 3 Concept Angles** (before opening any image tool): pair each with the episode's top 3 thesis-driven titles (`viral-hooks-retention`).
2. **Source Subjects:** Use verified archival/public-domain images from `03_Archival_Broll/` or generate clean atmospheric editorial plates via the `image-generator` subagent (never fake historical faces as archival proof).
3. **Compose Deterministically:** Clone `00_Brand_Assets/Thumbnail_Templates/split_era_template.html` into `08_Exports_Thumbnails/`, plug in Left/Right assets + 2–4 word hook, and snapshot `1280x720` to PNG/JPG (`< 2 MB`).
4. **Mandatory `120px` Mobile Legibility Test:** Downscale the exported thumbnail to `160x90` and `120x68` via FFmpeg and inspect both with `read_file`:
   - Can you read all 2–4 words in `< 1 second` at phone feed size?
   - Does the Amber-vs-Crimson split read instantly as Past-vs-Today?
   - Is the bottom-right timestamp corner clear?
   If any check fails, raise type scale/contrast or simplify subject clutter before delivery.
