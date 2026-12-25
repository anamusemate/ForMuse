---
name: webapp-testing
description: Verify a web prototype or page actually works before showing it: drive the real interface, capture screenshots and logs, and test the flows the user will touch. Use before delivering any interactive artifact.
---

# Webapp Testing

## Test the thing the user will touch
- Open the built page or artifact and drive it as the user would: primary flow first, then empty, error and edge states, at phone and desktop sizes.
- Capture screenshots and browser logs for failures. Inspect element state before assuming a selector or layout is right.
- Check what automation cannot feel: drag, touch targets, target clarity, overlap and clipping on every page or state, including ones a patch touched.

## Keep it bounded
- Prefer Muse's browser and artifact tools over installing a separate test stack. Bring in scripted browser automation only when a flow must be repeated exactly, and vet any helper script before running it.
- Report what was driven, what passed, what failed and what only the user's finger or eye can confirm. Never present a screenshot audit as proof something is clear or attractive.

## Attribution

- Adapted from [Anthropic skills](https://github.com/anthropics/skills) webapp-testing by Anthropic (Apache-2.0), screened 2026-12-21; scripts stripped. Credit to Anthropic.
