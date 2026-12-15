# Production Manifest Contract (The Aftershock)

`documentary-script-developer` and `aftershock-director` exchange `01_Research_Script/production_manifest.json`. Save verbatim narration separately in `01_Research_Script/script.txt` (used directly by Fish Audio `convert_with_timestamps`). Output valid JSON only—no comments, trailing commas, or invented timing precision.

```json
{
  "title": "Working title",
  "episode_code": "EP01_Slug",
  "central_question": "What buried historical event explains today's reality?",
  "audience": "Investigative documentary viewers (geopolitics, economics, tech)",
  "format": {
    "width": 1920,
    "height": 1080,
    "fps": 24,
    "target_duration_seconds": 1080
  },
  "timing": {
    "source": "estimated",
    "voiceover_file": "02_Voiceover/voice.wav",
    "timestamps_file": "02_Voiceover/timestamps.json",
    "estimated_words_per_minute": 152
  },
  "style": {
    "primary": "investigative-noir",
    "tokens_ref": "brand/tokens.json",
    "references": [],
    "style_bible": {
      "palette": ["#09090B", "#121216", "#27272A", "#F4EFE6", "#D99B26", "#E11D48"],
      "composition": "Dark noir void, 160x96px title safe, >=140px bottom scrubber clearance",
      "motion": "cubic-bezier(0.22, 1, 0.36, 1), 3.5-5.0s avg cut pace, zero holds >6s",
      "type": "Instrument Serif / Inter / JetBrains Mono",
      "texture": "12% 35mm fine grain, 48px #27272A hairline grid @ 35%, 38% corner vignette"
    }
  },
  "assets": [
    {
      "id": "a001",
      "bucket": "AUTO",
      "type": "archival_photo",
      "path": "03_Archival_Broll/a001_example.jpg",
      "source_url": "https://commons.wikimedia.org/...",
      "license": "Public Domain / CC BY-SA 4.0",
      "citation_index": 1
    }
  ],
  "beats": [
    {
      "id": "b001",
      "act": 1,
      "section": "Cold Open",
      "register": "today",
      "start": null,
      "end": null,
      "narration": "Exact verbatim words spoken in this beat.",
      "purpose": "Establish modern paradox within first 20 seconds",
      "visual": {
        "mode": "NOIR_MAP",
        "renderer": "hyperframes",
        "description": "Black-ocean satellite push-in to Gulf of Finland as crimson cable route pulses",
        "subjects": ["Gulf of Finland", "Estlink 2"],
        "on_screen_text": ["25 DECEMBER 2024 // GULF OF FINLAND"],
        "asset_ids": ["a001"],
        "camera": "seek-safe push-in 1.0x -> 1.35x with fixed-size labels",
        "motion": "route draws west-to-east over 1.2s synced to spoken location",
        "evidence_label": "illustrative_reconstruction"
      },
      "audio": {
        "music": "00_Brand_Assets/Audio_Identity/bed_aftershock_tension.wav",
        "music_db": -26,
        "sfx": ["sonar_pin_drop", "lowpass_whoosh"]
      },
      "transition_in": {
        "type": "open",
        "from": null,
        "duration_seconds": 0.4,
        "rationale": "opens immediately on the modern flashpoint"
      },
      "transition_out": {
        "type": "cut",
        "to": "b002",
        "duration_seconds": 0.0,
        "rationale": "hard cut to archival footage on sentence turn"
      },
      "claims_to_verify": []
    }
  ],
  "sources": [
    {
      "index": 1,
      "label": "Finnish Customs / Wikimedia Commons",
      "url": "https://..."
    }
  ],
  "open_questions": []
}
```

## Contract Requirements

- Every beat has verbatim `narration`, `register` (`past` | `today` | `bridge`), `purpose`, `visual.mode` (`NOIR_MAP` | `EVIDENCE_BOARD` | `PRIMARY_DOC` | `MECHANISM` | `ARCHIVE_BROLL`), `visual.renderer` (`hyperframes` | `ffmpeg`), `evidence_label`, and both `transition_in` and `transition_out`.
- `start` and `end` stay `null` (`timing.source: "estimated"`) until Fish Audio `convert_with_timestamps` writes exact seconds. Never fabricate timecodes.
- Every asset lives in `assets[]` tagged `bucket: "AUTO" | "USER" | "CODE"` with license and `citation_index` for `[N] Source in Description`.
- Every contested date, stat, quote, or attribution goes in `claims_to_verify` until verified in `sources[]`.
- `on_screen_text` follows the **Editorial Pull-Quotes Only** rule and stays verbatim to narration/source.

## Pre-Render Handoff Checks

1. Validate JSON syntax and required top-level + per-beat keys.
2. Verify `format.fps == 24`, `width == 1920`, `height == 1080`.
3. Confirm average beat duration is `3.5–5.0s` with zero static visual holds >`6s`.
4. Confirm no `ARCHIVE_BROLL` asset repeats more than twice across the entire episode.
5. Confirm all `claims_to_verify` are cleared or explicitly hedged in narration, and every `[USER]` asset exists on disk before full assembly.
