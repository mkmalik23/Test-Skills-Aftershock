---
name: documentary-script-developer
description: Research and write documentary scripts that include production-ready, beat-by-beat animation, visual style, and transition directions for automatic video rendering. Use when developing or adapting a documentary script for production.
---

# Documentary Script Developer

Write a documentary script that is both natural to narrate and ready to produce. Develop the story and its visual plan together: every narration beat must specify what the audience sees, how it moves, and how it transitions to the next beat.

The handoff target is the `production_manifest.json` contract in the companion `adaptive-documentary-video` skill. Read that skill's `references/production-manifest.md` before creating the manifest. If the companion skill is not installed, include a complete manifest using the same structure in the project output.

## Workflow

1. **Understand the assignment.** Identify the topic or draft, central question, audience, tone, target length, aspect ratio, references, available sources, voiceover, and visual constraints. Use reasonable defaults for routine omissions. Ask one focused question only when an unknown would materially change the story or production.
2. **Research responsibly.** For factual documentaries, verify central claims with reliable sources when research tools are available. Prefer primary records, official reports, archives, museums, and reputable scholarship or journalism. Keep a source list of material actually consulted. If browsing or verification is unavailable, state that and mark claims needing later review.
3. **Choose a story shape.** Build a clear hook, context, development, turning point, consequences, and evidence-bounded ending as appropriate to the topic. Do not force a mystery structure or invent suspense. State the central question and intended takeaway.
4. **Choose a visual approach.** Use the script's subject, evidence, emotional arc, audience, and supplied references to set a primary visual style. Route individual beats to maps, documentary boards, diagrams, 3D cutaways, original 2D illustrations, cutout characters, or other modes only when they help explain that beat. Coordinate with `adaptive-documentary-video` when available.
5. **Write narration and visuals together.** Draft voiceover in clear, speakable language. Split it into short beats at sentence boundaries or meaningful changes in idea. For every beat, define:
   - exact narration,
   - story purpose,
   - a specific, feasible visual action,
   - rendering mode and consistent style traits,
   - camera or character movement,
   - on-screen text and sound only where useful,
   - transition into and out of the beat, with type and rationale,
   - any claims or assets needing verification.
6. **Build the manifest.** Write `script.txt` and valid `production_manifest.json`. Populate exact timings only when derived from voiceover or a reliable timing source. Otherwise leave times null, label the timing estimated, and estimate runtime from spoken words.
7. **Check the whole production plan.** Ensure every narration beat has a visual, transitions connect adjacent beats, style shifts are motivated, assets are feasible, chronology is clear, and no fabricated evidence or unsupported claims remain.

## Script and factual standards

- Preserve the distinction between established fact, disputed account, theory, simplified explanatory model, and fictional illustration.
- Never invent quotes, private thoughts, eyewitness testimony, documents, dates, measurements, sources, or motives to improve drama.
- Treat allegations as allegations; describe uncertainty accurately. Do not diagnose people or imply a single cause when evidence supports several.
- Label reconstructions and schematic maps/diagrams in the plan so a renderer can mark them clearly. Never direct the renderer to present AI-created or drawn material as authentic archival evidence.
- Keep violence non-graphic and avoid sensationalizing victims or tragedies.
- Keep narration separate from visual directions. Only narration is spoken. On-screen text should be short, accurate, and not a substitute for omitted caveats.
- Cite only sources actually consulted. Put unresolved factual claims in `claims_to_verify` rather than smoothing over uncertainty.

## Animation direction standards

Be concrete enough for a renderer to implement without guessing. Prefer “a pin lands on the city as the route draws east” over “make this dramatic.” Choose transitions according to meaning:

- **Cut:** change of idea, evidence item, or camera setup.
- **Match cut:** connect related shapes, objects, or words.
- **Camera travel / map move:** continue through a shared space or geography.
- **Dissolve:** memory, elapsed time, or a reflective bridge.
- **Dip to black:** major chapter break or deliberate pause.
- **Wipe / iris:** only when the reference style or scene logic supports it.
- **Flash / impact:** brief, rare reveal or impact; not a default transition.

Name transition type, approximate duration when useful, source/target relationship, and reason. Give the first beat an opening transition and the final beat an ending transition.

## Output

Create:

1. **`script.txt`** — narration only, exactly as intended to be spoken.
2. **`production_manifest.json`** — the renderer handoff with all beats, per-beat visual/animation instructions, style routing, transitions, assets, sources, and unresolved claims.
3. **A concise production note** — central question, primary style and rationale, estimated word count/runtime, timing source, missing assets, and claims needing verification.

If the user asks only for a script draft, provide the narrated script with inline or tabular visual directions as a preview, but retain the same per-beat requirements. Generate the machine-readable manifest when the user requests rendering or a production-ready script.
