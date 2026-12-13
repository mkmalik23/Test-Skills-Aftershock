---
name: adaptive-documentary-video
description: Develop documentary scripts and automatically render videos, selecting a coherent visual style and animation method from the story, production manifest, and user-provided references. Use for end-to-end documentary scripting, animation, rendering, and quality checks.
---

# Adaptive Documentary Video

Develop and render a documentary from a topic, draft, script, or production manifest, choosing the most suitable visual approach for the story. Treat references as evidence about desired style, not as instructions to copy a particular creator's exact work. The result should have a consistent visual grammar and an explicit, useful reason for every style change.

Work alongside the `documentary-script-developer` skill when the user wants a script developed. The developer's `production_manifest.json` is the handoff contract. If it is unavailable, create an equivalent manifest from the supplied script before rendering.

## Principles

- Start with the script's purpose, subject, emotional arc, evidence type, and intended audience. Select visuals that help explain that particular story; do not apply one house style to every documentary.
- Choose one primary visual style for the film. Use a second technique only for a defined story beat or explanatory need, and specify how the transition enters and exits it.
- Analyze supplied references for transferable attributes (medium, palette, composition, motion, typography, texture, transitions). Combine compatible attributes; do not imitate a living artist or creator, reproduce a reference shot-for-shot, or include their logos, watermarks, or branding.
- Preserve factual integrity. Do not invent archival photographs, documents, quotations, source attributions, or real-person likenesses and present them as authentic. Label illustrative reconstructions, diagrams, and schematic maps clearly.
- Prefer user-provided assets and locally available tools. Do not download photos of real people or historical evidence. If essential assets, software, or voiceover are missing, state the limitation and make the best honest version possible.
- Keep narration verbatim unless the user asks for script changes. Captions, overlays, dates, and figures must not change its meaning or add unsupported factual claims.

## Workflow

1. **Inspect inputs.** Find the topic or script, voiceover, manifest, references, assets, aspect ratio, resolution, and target duration. Read the script and project files before choosing a renderer. If the user wants a video but has only provided a topic, develop the script and beat-level production manifest first, using `documentary-script-developer` when available. Use 16:9, 1920x1080, and 30 fps as defaults unless the user or platform indicates otherwise.
2. **Analyze references.** For each reference, record the medium, palette, framing, motion, typography, texture, pacing, transitions, and distinctive motifs. Separate broad style characteristics from creator-specific elements. Resolve conflicting references by prioritizing the user's explicit preference and the story's needs.
3. **Choose the approach.** Select the primary style and a rendering approach for each beat. Useful style families include:
   - **Evidence-board documentary:** archival/user-supplied images, documents, maps, restrained annotations, continuous camera travel, meaningful red marks.
   - **Geographic map explainer:** accurate highlights, routes, pins, and camera moves timed to named places.
   - **Low-poly 3D explainer:** spatial models, cutaways, scale, motion, and simple diagrams.
   - **2D illustrated narrative:** original characters and sets, chapter cards, props, and expressive camera moves.
   - **Cutout/puppet story:** reusable original character rigs, layered sets, modest acting, and overlay-led storytelling.
   - **Infographic/editorial:** charts, timelines, documents, labels, and restrained character scenes.
   - **Pixel-art narrative:** original low-resolution sprites and environments where a deliberately playful or game-like register fits.
   Use another approach if the references or story justify it. The list is a toolkit, not a mandatory menu.
4. **Plan before rendering.** Validate the manifest against its schema, estimate duration and shot count, map narration to beats, specify a visual event for each beat, identify assets and unknowns, and define transitions. Use voice timestamps when available; otherwise estimate from word count and clearly mark estimates.
5. **Select or build the renderer.** Reuse a compatible engine already present in the project or skill resources when its license and requirements permit. Otherwise create a small project-local renderer using available tools (for example Pillow/Cairo/SVG or Three.js with FFmpeg). Do not assume a particular archive, package, GPU, network, or external image-generation service exists. Do not combine incompatible engine runtimes into a single scene; render style-specific scenes and join them at deliberate transitions.
6. **Create original assets and scenes.** Use a consistent style bible, original characters, and reusable sets. Prefer simple, legible movement: camera drift, pans, push-ins, parallax, diagram reveals, and limited character actions. Make each animated frame deterministic from its timestamp so still-frame checks match the final render.
7. **Quality-check.** Render a contact sheet with representative frames from every shot and inspect it before the full render. Check framing, text legibility, continuity, factual labels, map/diagram clarity, transitions, and contrast. Fix problems and re-check. After rendering, verify the video exists, has the intended aspect ratio and approximate duration, and plays with the expected audio. Surface tool or render failures; do not claim a render succeeded if it did not.
8. **Deliver.** Provide the MP4 plus the manifest, renderer source, and any project assets needed to reproduce it. Briefly report duration, resolution, timing assumptions, generated vs. user-supplied assets, and any unresolved issues.

## Style and transition rules

- Match the visual evidence to the claim: real documents for documented claims; schematic graphics for explanations; illustrations for clearly labeled reconstructions.
- Change scale, composition, or visual device when the narration changes subject, advances time/place, compares things, or reveals new evidence. Avoid random cuts, decorative motion, and constant effects.
- Specify a transition for every adjacent pair of shots. Prefer motivated cuts, map/camera travel, match cuts, dissolves for memory or time, and brief dip-to-black between major acts. Reserve flashes, glitch, wipes, and impacts for moments that justify their visual meaning.
- A change in visual style must have a reason and a clear entry/exit transition. Do not alternate styles merely to add variety.
- Keep important captions and labels readable and inside safe areas. For vertical output, compose specifically for vertical instead of cropping a 16:9 layout.
- Avoid graphic depictions of violence. Do not turn suffering or perpetrators into spectacle.

## Renderer fallback

When no suitable renderer or reusable engine is available, make a reproducible local implementation rather than stopping at a storyboard: create a project folder, render simple original vector or diagram scenes to frames, encode with installed FFmpeg, and mux user-supplied narration/music if available. If essential software is missing, attempt only a normal, permitted setup; otherwise provide the source project and plainly identify what could not be rendered.

## Handoff contract

Read `references/production-manifest.md` for the shared script-to-render schema and `references/style-routing.md` for the style-selection rubric. The manifest is the source of truth for narration, beat boundaries, visual intent, and transitions. If a render constraint makes a planned shot infeasible, retain its narrative purpose, use a practical substitute, and record the substitution in the delivery notes.
