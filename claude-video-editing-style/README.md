# Adaptive Documentary Video skills

This folder contains the end-to-end `adaptive-documentary-video` Claude skill. It develops a script when needed, selects a visual style from the story and references, plans per-beat animation and transitions, then renders and quality-checks the documentary.

The companion `documentary-script-developer` skill writes narration and a `production_manifest.json` for production or rendering without requiring the full rendering workflow.

## Install

Copy both skill folders into Claude's skills directory:

- `claude-video-editing-style/`
- `documentary-script-developer/`

The video skill expects a Claude environment that can run local project commands. FFmpeg is the recommended video encoder; a suitable renderer or libraries (or the ability to create a small project-local renderer) are needed for animated scenes. It reuses a compatible engine when available and reports missing dependencies rather than claiming a render succeeded.

Both skills share the contract at `claude-video-editing-style/references/production-manifest.md`.
