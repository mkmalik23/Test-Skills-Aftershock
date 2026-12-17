---
name: aftershock-voice
description: Direct, lightly tag, synthesize, verify, and broadcast-master crisp human documentary narration for The Aftershock using Fish Audio Drama 3 (`tools/fish_vo.py`), Whisper word-accuracy checks (`tools/verify_takes.py`), and local FFmpeg transparent documentary mastering (EQ + `deesser` + `acompressor` + 2-pass linear `-16 LUFS`). Use on Credit Day after script approval.
---

# The Aftershock — Voice Director (`Fish Audio Drama 3`)

Turn approved verbatim scripts (`01_Research_Script/script_full.md`) into crisp, authoritative studio documentary narration (`-16 LUFS` dry stem) with verified word-level timestamps (`chNN_words.json`). Always consult `fish-audio-sdk/SKILL.md` for SDK details.

## 1. Locked Channel Voice Settings (Permanent Standard — Test A)
- **Model:** **`drama-3`** (default storytelling master; batch all chapters in one approved Credit Day run after showing character/cost estimate).
- **Locked Narrator `reference_id`:** **`7979beae74d94abf9393d84d73079247`** (default in `tools/fish_vo.py`; **NEVER pass `--ref-audio` overrides** unless explicitly instructed to run a new voice test).
- **Speed & Cadence:** **`--speed 1.0`** (default in `tools/fish_vo.py`, eliminating server-side time-stretch artifacts; `--temperature 0.78`, `--top-p 0.80`, `--max-words 150` with per-scene resume cache, auto-saving `*_raw.wav`). Always invoke `tools/fish_vo.py` with its locked defaults so zero credits are wasted on mismatched takes.
- **Minimal Effective Tagging Formula (Test A XML Style):**
  - **ONE** section anchor tag at the start of each chapter/section: `[measured, documentary tone]`.
  - Use `<emphasis>...</emphasis>` sparingly (ONLY on plain English words, **NEVER around digits, numbers, currencies, or acronyms** — Fish Audio `drama-3` can hallucinate stray numbers/stutters right before `<emphasis>` tags on numeric phrases; spell out critical numbers in words like `sixty million euros` when needed).
  - **BANNED tags (cause sleepy drag):** `<slow>`, `[short pause]`, `[inhale]`, ellipses `...`, `[calm storytelling tone]`, or stacking multiple `[bracket]` cues.
- **Clean Digital Pauses:** Paragraph transitions `0.45s` clean digital silence (`anullsrc`, NEVER pink-noise hiss). Do NOT inject jarring hard-muted blank gaps mid-scene.

## 2. Pronunciation & Chapter-Chunk Workflow
1. **Credit Approval Gate:** Estimate character count and dollar cost first; never spend Fish Audio credits without creator approval.
2. **Phonetic Clean Pass:** Spell acronyms/proper nouns cleanly in `script_tagged.txt` so `drama-3` reads them naturally (`U.S.`, `H.M.N.`, `Sea-Me-We 6`, `TeleGeography`, `C-Lion 1`, `bosun`) while keeping `script_full.md` canonical.
3. **Per-Chapter / Per-Act Takes:** Synthesize chapter-by-chapter via `tools/fish_vo.py` (`condition_on_previous_chunks=True`, `format="wav"`, `48 kHz`). Redoing a single chapter or fixing one line via `drama-3` Audio Infill costs pennies instead of re-voicing 22 minutes.

## 3. Transparent Documentary Mastering (Baked into `tools/fish_vo.py`)
Every take uses `convert_with_timestamps` (`drama-3`) and passes through this transparent documentary chain (`voice_fx`, without `aexciter` or treble boosts) before `-16.0 LUFS` (`TP=-1.5`, `LRA=11`) 2-pass linear loudness normalization (`48 kHz`, mono, `pcm_s24le`; pass `--save-raw` to retain an unmastered `*_raw.wav`):
- `highpass=f=80` (remove sub rumble)
- `equalizer=f=240:t=q:w=1.2:g=-2.5` (light low-mid mud cleanup)
- `equalizer=f=3500:t=q:w=1.2:g=1.2` (subtle vocal presence)
- `deesser=i=0.15:m=0.3:f=0.5:s=o` (transparent sibilance control)
- `acompressor=threshold=-18dB:ratio=2.0:attack=15:release=140:makeup=1.0` (gentle dynamic control)

## 4. Mandatory Verification Gate (`tools/verify_takes.py` + `tools/visual_timeline.py`)
Run `verify_takes.py` on every chapter WAV before building visuals:
- Confirm word accuracy (`1 - WER`) `>= 97%` and inspect every `[TTS-INSERT]` / `[TTS-GARBLE]` hallucination warning printed by `verify_takes.py` — listen to any flagged timestamp via `read_file` and surgically crossfade-splice (`acrossfade=d=0.022`) or retake before locking timings.
- Flag any unintended silence gap `> 1.2s`.
- Output exact word timings (`chNN_words.json`) to feed `tools/visual_timeline.py` and strict `W("phrase")` scene timing.
