---
name: documentary-script-developer
description: Research and write Hybrid Noir documentary scripts for The Aftershock (15-25 min) following the 9-stage playbook, with inline `>` / `>>` visual beats, `[S#]` numbered primary sources, `[A]` analysis tags, `[CHECK]` pre-voicing flags, 21-formula hook checks (`aftershock-packaging/scripts/hookscore.py`), and `production_manifest.json` handoff for `aftershock-director`. Use when scouting, researching, scripting, or upgrading any Aftershock episode.
---

# Documentary Script Developer (The Aftershock Edition)

Write gripping, rigorously sourced investigative scripts (`15–25 min`, `2,500–3,800 words`, `165–178 WPM`) that pair verbatim spoken prose with deterministic visual direction (`>` / `>>` / `>>>` inline beats) and a strict source log (`[S1–SN]`).

## 1. Stage 2 & Stage 3 Playbook Gates (Log Every Check in `stage-log.md`)
- **Stage 2 — Research:** Gather primary documents first (court rulings, government filings, UN/TeleGeography/ICPC/FRED reports, official statements). Mark unverified claims or single-source reporting `[A]` (framed explicitly as analysis in narration). Double-check every date, number, and proper noun. Confirm licence-clean visuals exist (`aftershock-archivist`). Gate: `01_Research_Script/outline.md`.
- **Stage 3 — Script (Last Free Gate Before Credit Day):**
  1. Read VidIQ script guidance if connected (`vidiq_before_scripts_outlines_and_edits`; check `vidiq_balance` before paid keyword calls).
  2. Draft **5 opening hooks** against the 21 formulas and score via `aftershock-packaging/scripts/hookscore.py`; keep top 2.
  3. **0:00–0:45 Turn:** State the concrete incident + stakes in the first 15s and the central promise by 45s. **No channel intro before the hook** (intro sting runs *after* the cold open).
  4. Draft working title (`aftershock-packaging/scripts/title.py`) + 2–3 word thumbnail hook now so the opening fulfills the packaging promise.
  5. Attach inline visual beats (`>`, `>>`, `>>>`) to every paragraph so `tools/visual_timeline.py` locks every beat in strict chronological narration order (`times going backwards: none`).
  6. Plan a balanced **Hybrid Noir visual mix**: **35–50% real motion B-roll video & graded archival plates**, ~35–40% dark-ocean vector / graded satellite maps, ~20–25% primary docs, company clippings (with PD logos), and mechanism diagrams. Zero >7s static holds.
  7. Keep sentences crisp and speakable (`<= 30 words` max; spell out tricky acronyms/names cleanly for Fish Audio, e.g. `U.S.`, `Sea-Me-We 6`, `TeleGeography`).
  8. Run `video-critic` on the script draft and resolve all Blockers before creator approval.

## 2. Script Formatting Standard (`01_Research_Script/script_full.md`)
- Plain paragraphs = verbatim narration (never modified silently during production).
- `>` = primary visual beat starting at the paragraph immediately below it; `>>`, `>>>` = sub-beats within that paragraph.
- `[S#]` = numbered source at end of sentence (resolved in `## Sources` at bottom of script).
- `[A]` = analytical inference or unverified single-source claim (narrated with explicit hedging: *"believed to"*, *"estimated"*, *"according to..."*).
- `[CHECK]` = date, number, or ongoing court status to re-verify on voicing day.
- Write clean `01_Research_Script/script.txt` (narration only) + `01_Research_Script/shot_list.md` (`shot-director` 6-layer specs) + `01_Research_Script/footage_plan.md`.

## 3. Non-Negotiable Journalistic & Legal Rules
- **NEVER put paraphrases in quotation marks.** Only exact verified verbatim quotes get `"..."`; re-typeset document summaries carry `"Summary, re-typeset, not verbatim"`.
- **NEVER show photos of private individuals** (ship crews, convicted sailors, ordinary citizens) — use dossier name cards only. Public officials use official government PD or CC photos only.
- **NEVER invent quotes, dates, figures, documents, or citations.**
- **Label illustrative visuals honestly:** approximate routes say `"Routes illustrative"` or `"as described by [authority]"`; stock clips representing an event say `"Representative footage"`.
- **Company logos:** Wikimedia public-domain trademark files only, with `"Logos are trademarks of their owners"` on clipping cards and in the YouTube description.
- **Zero melodrama, zero plagiarism:** learn structure from benchmarks, never copy lines, titles, or assets.
