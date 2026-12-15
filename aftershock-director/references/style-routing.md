# Style Routing for The Aftershock (Investigative Noir)

Select one of The Aftershock's 5 visual modes based on what the narration needs the viewer to understand or verify. Never switch modes merely for decoration; every shift must improve comprehension and use a motivated transition.

| Story / Evidence Need | Aftershock Mode | Renderer (`M2 8GB`) | Visual Grammar (`brand/tokens.json`) |
| --- | --- | --- | --- |
| Geography, borders, chokepoints, shipping/trade/military routes | `NOIR_MAP` | HyperFrames (`d3-geo` / dark topo) | Pure `#09090B` black ocean, dark desaturated relief, Aged Amber (Past) / Signal Crimson (Today) glowing fills & arcs, seek-safe fixed-size zoom labels |
| Key actors, relationships, timelines, linked clues | `EVIDENCE_BOARD` | HyperFrames (`GSAP` + `tegaki`) | `#09090B` + `#27272A` hairline grid, tilted Polaroid cutouts (`RMBG-2.0`), handwritten names/arrows (`tegaki`), monospace black tape stamps, red/amber quote highlight bars |
| Filings, treaties, articles, court rulings, modern dashboards | `PRIMARY_DOC` | HyperFrames | Tilted newspaper/paper page or Screen-Demo Evidence Frame (`#121216` bezel + source URL), slow camera drift, `420ms` directional Amber/Crimson highlighter sweep, redaction reveal |
| Complex systems, economics, counts, hardware, escalation chains | `MECHANISM` | HyperFrames (`hyperframes-motion-library` / `teardown`) | Split dark comparison cards, torn-paper bar/line charts, kinetic counters, causal diagrams, or interactive 3D hardware blueprints (`teardown`) |
| Real-world stakes, historical proof, speeches, industrial/news footage | `ARCHIVE_BROLL` | `ffmpeg-skill` (`h264_videotoolbox`) | Sourced public-domain/modern clips (`35–50%` of runtime, max 2 uses per clip), optional `Depth-Anything-V2-Small` 2.5D photo parallax, `[N] Source in Description`, darkened backdrop behind pull-quote strip |

## Mode Scoring Rubric (1–5)

When two modes could work for a beat, rate each 1–5 on:
1. **Script fit:** serves the claim and emotional register (`past` Amber vs `today` Crimson).
2. **Explanatory fit:** makes the mechanism or geography legible in <3 seconds.
3. **Reference fit:** matches the visual density of our benchmarks (`wZ7RaI6Fmow` & `8Kszdh-49Jg`).
4. **M2 8GB feasibility:** renders fast locally within 15–60s chunk budgets (`ffmpeg` preferred over Chromium whenever pure footage/Ken Burns suffices).
5. **Journalistic integrity:** clearly separates authentic archival proof from illustrative diagrams (`evidence_label`).

Break ties with **Script fit + Integrity**.

## Reference Analysis Protocol

Whenever analyzing a new viral reference video (`video-breakdown` + `tools/yt.py watch`), log:
1. Cut rhythm (`cuts/min`, average shot length, longest hold).
2. Map/evidence/footage ratio (`%` breakdown).
3. Palette, contrast, typography, and safe-zone compliance.
4. Audio dynamics (`LUFS`, `LRA`, silence beats, foley density).
5. Transferable grammar to adopt vs creator-specific branding/watermarks to never copy.
