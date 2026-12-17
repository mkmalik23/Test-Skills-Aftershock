---
name: aftershock-director
description: Master automated documentary director for The Aftershock (15-25 min 1080p24 Hybrid Noir long-form videos on M2 8GB, $0 paid video/audio tools). Orchestrates 35-50% real motion B-roll video & graded archival plates, dark-ocean vector maps, company clippings with PD logos, primary-doc highlighter cards, and animated mechanisms via HyperFrames + FFmpeg VideoToolbox, with strict word-clock sync (`verify_takes.py`, `visual_timeline.py`, zero-drift section muxing), subtle `-28 dB` transition SFX, and mandatory `video-critic` + `flash_check.py` QA gates.
---

# The Aftershock — Automated Documentary Director (Hybrid Noir)

Direct, render, mix, and verify 15–25 minute documentaries **100% locally on MacBook Air M2 8GB** with **$0 paid video/SFX/music tools** (Fish Audio API strictly for narration, batched on Credit Day after creator approval).

## 1. Locked Hybrid Noir Visual & Technical Standards
- **Master Video:** `1920x1080 @ 24fps`, H.264 High (`h264_videotoolbox` `10–20 Mbps`), global 12% 35mm film grain (`00_Brand_Assets/Textures_Overlays/film_grain_35mm_1080p24_3s.mp4`), `+faststart`. **Frame 0 must be fully composed, NEVER black.**
- **Master Audio (YouTube Official Stereo Upload Spec):** `AAC-LC`, **`384 kbps`**, **`48 kHz` stereo**, **`-14.0 LUFS`** integrated, **`<= -1.0 dBTP`** max true peak (`-1.5 dBTP` pre-encode ceiling).
- **Hybrid Noir Palette & Typography:**
  - Canvas: Noir Void `#09090B`, Dossier Surface `#121216`, Elevated Card `#18181D`, Hairline Grid `#27272A` (`48px` @ `35%`), Bone Paper `#F4EFE6`, Muted Ash `#A1A1AA`.
  - Causality Accents: **Aged Amber `#D99B26`** (Past / Historical Origin) -> **Signal Crimson `#E11D48`** (Today / Modern Aftershock / Damage).
  - Fonts: `Instrument Serif` (titles/editorial statements), `Inter` (data/cards/lower-thirds), `JetBrains Mono` (dates, coordinates, source IDs, chapter tracker `RED SEA · TAIWAN · BALTIC · WASHINGTON`).
  - Safe zones: Action `96×54px`, Title `160×96px`, YouTube bottom scrubber clearance `>=140px`.
- **Visual Mix Target (Never Murky, Never Slideshow):**
  - **35–50% Real Motion B-Roll Video & Graded Archival Stills:** Pexels/Pixabay/DVIDS/NASA 1080p MP4 clips (`<video>` inside HyperFrames, lightly noir-graded) + `40–60` unique verified Wikimedia/LOC stills (never recycle a 3-image pool; never repeat any clip >2×).
  - **~35% Geopolitical Maps:** Dark-ocean Natural Earth `10m`/`50m` vector maps for tactical/geopolitical diagrams + graded NASA HLS satellite plates where physical terrain/straits matter, with fixed-size seek-safe GSAP labels (`scale(1/cam.s)`).
  - **~20–25% Tactile Evidence & Mechanisms:** Angled Bone Paper `PRIMARY_DOC` cards (`420ms` highlighter sweep, `"Summary, re-typeset, not verbatim"`), **Company Clippings** (HQ photo + verified Wikimedia PD logo + `"Logos are trademarks of their owners"`), Polaroid Evidence Boards (public officials/vessels ONLY — never private individuals), **Noir Data Cards** *(locked 2026-12-15)* (3-column winner-highlighted stat cards & stacked-unit ratio comparisons on `#09090B` + Amber/Crimson readable in `< 2s`), and animated `MECHANISM` diagrams (`shot-director` / `still-to-film` / `teardown`).
- **Pacing & Adaptive Rhythm (Zero-Repeat Hard Lock):** Choose shot length dynamically per beat from script & research — **`3.5–5.5s` cuts** during footage-driven passages, **`6–8.5s` layered animated reveals** (route -> pin -> counter -> highlight inside one shot) on dense maps/diagrams. **HARD BLOCKERS (`tools/critic_gate.py pre`):**
  - **Archival photo max reuse: `<= 1x`** (NEVER repeat the same photo); **NASA satellite plate max reuse: `<= 2x`** (`--max-plate 2` blocker in `critic_gate.py pre`).
  - **B-roll video clip max reuse: `<= 2x`** (strictly non-overlapping `mediaStart` windows — NEVER repeat the same clip segment, NEVER fall back alphabetically into an unrelated global clip pool).
  - **ZERO modulo-looped small cutaway pools**, **ZERO blank black gaps**, **ZERO quoted paraphrases**.

### Mandatory Pre-Export Visual & Editorial Checklist *(Locked 2026-12-17)*
Before rendering any final episode master, verify all 6 items:
1. **Badge Typography Floor:** Top-left `.stamp` badges must be `>= 20px`, `font-weight >= 500`, `letter-spacing >= 0.16em`, with verified spelling (`PRODUCER`, `WASTEWATER`, `CHEMICALLY`, `FEW`, dates) so glyphs never blur under 720p/YouTube compression.
2. **Map Pin & HUD Clearance:** Every `.pin-badge` must use generous padding (`>= 10px 18px`) and explicit `dx/dy` offsets so pins never touch sibling pins or overlap `.hud-bottom` (verify via 1080p frame extracts on dense maps).
3. **B-Roll Geography & Tech Parity:** Audit every B-roll/archival swap against the exact narrated geography & technology — no green-foliage clips for Mojave desert, no foreign skylines (`Tokyo`) under U.S. regulatory narration (`CFIUS`), no indoor HVAC ducts for tailings ponds, no silicon wafers for permanent magnets, and no glass lab flasks for mine-to-port ore shipping.
4. **Dynamic Era-Aware Map Labels:** Fallback/regional maps must dynamically render the active beat's year, policy, route, or threshold (`2010`, `Apr 2025 No. 18`, `Oct 2025 0.1%`, `Nov 2026 No. 58`) — NEVER repeat one static pin set across different decades/eras.
5. **Checklist & Card Sync:** Multi-item `checklist` beats must not be chopped mid-list by the pacing splitter (`noSplit: true` for intro roadmaps) and must reveal items cleanly synced to narration.
6. **Citation & Framing Parity:** Every `[S#]` footer tag on `press_clipping` / `primary_doc` cards must match `sources_log.json` 1:1, highlight text must match narration phrasing cleanly (e.g., `"modified supply letter of intent"`), and opening title cards must name the exact actor (e.g., `Lynas Rare Earths`, not `Texas`).

## 1.5. Mandatory Pre-Edit Director Grill (Gate 1.5 — Before EVERY Edit!)
**NEVER start building or rendering an episode edit until you grill the creator first.** Present:
1. Exact shot-mix breakdown (`%` motion B-roll vs maps vs docs/clippings vs archival) and how many **new unique assets** are needed to pass `tools/critic_gate.py pre` with `0` repeats.
2. Exact **Motivated Foley Spotting Table** (`<= 1.5–2.0 SFX/min` — showing *why* each sound exists).
3. Any adaptive pacing tradeoffs (fast footage cuts vs layered `6–8s` animated reveals) and any voiceover pronunciation flags from `verify_takes.py`.
Wait for explicit creator go-ahead before rendering a single chunk.

## 2. Zero-Drift Word-Clock Sync Architecture (Non-Negotiable)
Never use fuzzy fallback anchors or concatenate unaligned video/audio chunks:
1. After voice synthesis (`tools/fish_vo.py`), run **`tools/verify_takes.py`** (local Whisper `small.en`) to verify `>=98%` word accuracy, flag silences `>1.2s`, and write exact per-chapter `chNN_words.json`.
2. Run **`tools/visual_timeline.py <script_full.md> <audio_dir/> visual_timeline.csv`** and confirm **`times going backwards: none`**.
3. In composition builders, look up every spoken anchor with strict **`W("phrase", after=t)`** (raise error on miss; NEVER silently fall back to `minIdx`!). Snap every chunk duration to exact integer `24fps` frames (`round(dur * 24) / 24`).
4. Mix audio against **actual `ffprobe` durations of each rendered video section** (like `mix.py` numpy/FFmpeg section-offset alignment) so audio and video stay locked within `±1 frame` across 25+ minutes.

## 3. Soundtrack & Subtle SFX Mixing Standard
- **Music Beds (`00_Brand_Assets/Audio_Identity/`, CC BY 4.0 Incompetech):** Match track mood per act (smooth `2.0–4.0s` crossfades, never abrupt hard cuts to `0`). Carve `-3.5 dB @ 3.2 kHz` vocal pocket + smooth sidechain/envelope ducking (`~-32 LUFS` in breaths, `~-36 LUFS` under active speech).
- **Motivated Foley ONLY (`real-sound` spotting, `<= 1.5–2.0 SFX/min`):** Leave **70–80% of editorial cuts completely silent** so cuts breathe like prestige documentaries. Place physical foley (`-26 to -30 dB`, `0.07–0.10` gain, `lowpass=f=4500` on whooshes, `150ms` cooldown) **strictly on motivated on-screen physical actions** matched to scene mindset:
  - Quiet dread / legal / courtroom scenes -> **zero transition SFX** (clean silent cuts over music).
  - Document highlighter sweeps / Polaroid / company clippings -> soft tactile paper/marker cue.
  - Physical cable snap / anchor impact / critical map fault -> restrained sub-surface pulse/ping.
  - Use free `vidiq_sound_effect_search` (`0` credits) or `earshot` real recordings; NEVER slap generic whooshes on routine cuts.

## 4. M2 8GB Chunked Render & Hard Failing Pre/Post QA Gates
- Render in `30–60s` HyperFrames chunks (`--fps 24 --workers 2 --quality high`) outputting to **`/tmp/<chunk>.mp4`** first, then `shutil.copy2` into `06_Motion_Graphics/renders/` (eliminates macOS Google Drive FUSE atomic-rename race!). Never run Chromium simultaneously with local ML models.
- Track every stage in `<episode>/stage-log.md` (`✅`, `⚠️`, `❌`). Every episode MUST pass these hard gates:
  1. **Pre-Render Hard Blocker:** `python3 tools/critic_gate.py pre <chunks_dir> <manifest.json> --check-layout` -> **`0` Blockers** (zero photo repeats `>1x`, zero video repeats `>2x`, zero overlapping video trims, `SFX <= 2.0/min`, `100%` of chunks pass `hyperframes check`).
  2. **Post-Render Hard Blocker:** `python3 tools/critic_gate.py post <master.mp4> --ref research/wZ7RaI6Fmow/video.mp4 --ref research/8Kszdh-49Jg/video.mp4 --slices-out <dir>` -> verifies `1080p24`, `384k` `AAC-LC`, `-14.0 ± 0.6 LUFS`, `<= -1.0 dBTP`, Frame 0 non-black, `0` silences `>1.2s`, and head-to-head vocal/LRA benchmark against inspiration docs.
  3. **Flash & Perceptual Audio Check:** `python3 tools/flash_check.py <master.mp4>` (`0` flashes) + `earshot ab` / `earshot timeline` audio critique against inspiration audio.
  4. **Multimodal Video Critic (`video-critic`):** Watch extracted `25s` rendered act slices (actual video+audio) + contact sheets until verdict is **`Ship`**.
  5. After watching any external reference video, delete temporary reference downloads/caches and keep only notes.
