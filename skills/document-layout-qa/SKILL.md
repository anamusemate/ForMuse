---
name: document-layout-qa
description: Lay out long documents for reading and verify nothing was dropped against the source, page by page.
---

# Document Layout QA

## Layout for reading

- Give long content a clear hierarchy: one dominant heading level at a time, generous line spacing, margins that survive printing, and page numbers clear of the text block.
- Keep each page or section self-contained where the reader may tear out, print or share a single page.
- Match type size to the reader: larger and more direct for children or print, denser only where the reader asked for reference material.

## Verify nothing was dropped

- Diff the output against the source: every section, paragraph, table row and figure accounted for, in order. Missing or duplicated content is a defect, not a style choice.
- Sweep every page for the same error class once one is found (overlap, clipping, stray background, misaligned art), not only the page where it was spotted.
- Re-check patched pages after fixing; a fix can remove or shift neighbouring content.
- Verify physical specs before the user spends paper or money: page size, orientation, duplex edge, scale percentage.

## Report honestly

- Say what was checked and what only the user's eye can judge. An automated pass is not proof the document looks right.

## Attribution

- Core spirit adapted from tw93/Kami (MIT), screened 2026-12-25. Credit to tw93; wording and rules here are original, and no templates or scripts were taken.