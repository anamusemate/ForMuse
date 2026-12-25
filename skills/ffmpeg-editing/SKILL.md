---
name: ffmpeg-editing
description: Edit with ffmpeg: trim silence, join clips, subtitles, landscape to vertical, verify output.
---

# FFmpeg Editing

## Plan the edit

- Probe the input first (duration, streams, resolution, frame rate) and state the target: length, aspect ratio, subtitle style, loudness.
- Work on a copy; never overwrite the only original. Keep the command used so the edit is reproducible.

## Common operations

- Trim silence and filler by detecting quiet spans, then cut with small handles so speech does not clip. Re-listen to joins.
- Join clips with matching codecs where possible; re-encode once at the end rather than at every step to avoid quality loss.
- Subtitles: prefer a sidecar file for editability; burn in only when the platform needs it, and check timing against speech, not just the transcript.
- Landscape to vertical: crop around the subject or pad with a blurred background; never stretch. Check faces and on-screen text survive the crop.

## Verify the output

- Play or probe the result: duration, streams present, no frozen frames at joins, subtitles in sync, file size sane. Report what was checked.
- Do not upload or publish the result without the user's approval; editing is not publishing.

## Attribution

- Written from general ffmpeg practice after screening kajish05/ffmpeg-skill on 2026-12-25; that repository could not be verified, so nothing was taken from it. Credit to the FFmpeg project for the tool itself.