# AI Video Studio

An AI-powered video editing studio that learns editing styles from reference videos and turns them into reusable, versioned templates.

## Project direction

- Analyze reference videos: structure, pacing, motion, framing, camera, color, typography, transitions, and sound.
- Build reusable editing templates from approved analyses.
- Maintain a versioned template library that can evolve as new references are added.
- Keep reference analysis, template authoring, rendering, and review as separate stages.

## Initial development focus

**Phase 2 — AI Reference Learning**

1. Ingest a reference video.
2. Extract metadata, scenes, keyframes, and audio features.
3. Produce a structured editing-style analysis.
4. Create a draft template proposal.
5. Require human review before saving a reusable template.

## Planned architecture

- Frontend: Cloudflare Pages
- Backend data and authentication: Supabase
- Media storage: to be selected and configured
- Media analysis and rendering workers: separate server-side services
- Composition runtime: evaluate Remotion and HyperFrames before choosing

## Important

This repository is the new AI Video Studio project. It is separate from NOMSOD.

OpenMontage is an architectural and workflow reference. Before copying or adapting its source or skills, review its AGPL-3.0 license obligations and preserve required notices.
