# Production manifest contract

The script-development and rendering skills exchange a JSON file named `production_manifest.json`. Save the full spoken script separately as `script.txt` and preserve its wording in the manifest. Use valid JSON: no comments, trailing commas, or invented timing precision.

```json
{
  "title": "Working title",
  "central_question": "What the documentary answers",
  "audience": "Intended audience",
  "format": {
    "width": 1920,
    "height": 1080,
    "fps": 30,
    "target_duration_seconds": null
  },
  "timing": {
    "source": "estimated",
    "voiceover_file": null,
    "estimated_words_per_minute": 156
  },
  "style": {
    "primary": "documentary/editorial",
    "references": [],
    "style_bible": {
      "palette": [],
      "composition": "",
      "motion": "",
      "type": "",
      "texture": ""
    }
  },
  "assets": [],
  "beats": [
    {
      "id": "b001",
      "section": "Hook",
      "start": null,
      "end": null,
      "narration": "Exact words to be spoken in this beat.",
      "purpose": "What this beat establishes, explains, or reveals",
      "visual": {
        "mode": "evidence-board",
        "description": "Specific visible action, not a vague mood",
        "subjects": [],
        "on_screen_text": [],
        "asset_ids": [],
        "camera": "slow push toward the marked document",
        "motion": "the underline draws on as the phrase is spoken",
        "evidence_label": "illustrative reconstruction"
      },
      "audio": {
        "music": "low restrained ambience",
        "sfx": []
      },
      "transition_in": {
        "type": "open",
        "from": null,
        "duration_seconds": 0.4,
        "rationale": "opens on the central piece of evidence"
      },
      "transition_out": {
        "type": "camera travel",
        "to": "next shot",
        "duration_seconds": 0.6,
        "rationale": "follows the route to the next location"
      },
      "claims_to_verify": []
    }
  ],
  "sources": [],
  "open_questions": []
}
```

## Requirements

- Every beat has exact narration, one clear purpose, a concrete visual event, a rendering mode, and both transition fields. For the first beat use `transition_in.type: "open"`; for the last use `transition_out.type: "end"`.
- `start` and `end` are absolute seconds when supported by a voiceover or reliable timing. Otherwise use `null` and set `timing.source` to `"estimated"`; do not make up precise timecodes.
- `visual.mode` names the renderer or visual method for that beat (for example `evidence-board`, `map`, `low-poly-3d`, `2d-illustration`, `cutout`, `infographic`, or `pixel-art`). It may use a project-specific name.
- Every image or artifact is identified in `assets` and referenced by `asset_ids`. Record whether it is user-provided, licensed archival material with a source, generated illustration, or schematic.
- Put dates, statistics, proper-noun spellings, quotations, and contested claims needing confirmation in `claims_to_verify`. Record consulted sources in `sources`; never fabricate citations.
- `style.primary` describes the overall visual language. A beat-specific `visual.mode` is not permission for an arbitrary style shift: explain unusual shifts in `visual.description` and `transition_* .rationale`.
- `on_screen_text` is concise and faithful to the narration. Do not silently rewrite dialogue, captions, or quoted documents.

## Handoff checks

Before passing the manifest to rendering:

1. Parse it as JSON and check required top-level fields and beat structure.
2. Confirm narration can be read aloud naturally and preserves factual caveats.
3. Confirm each beat has visible, feasible direction and planned transitions.
4. Confirm approximate runtime from spoken words and intended delivery speed, or use actual voiceover timing.
5. List unresolved facts, missing assets, and illustrative reconstructions honestly.
