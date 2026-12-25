---
name: verification-before-completion
description: Require fresh verification evidence before claiming work is complete, fixed or passing. Use before reporting success on any build, fix, test, upload or scheduled task.
---

# Verification Before Completion

## Evidence before claims
- Before claiming any status, identify what would prove it, run that check fresh and completely, read the full output and exit code, and only then state the claim with the evidence.
- A previous run, a partial check, an agent's report, a saved file or a successful tool call proves only that step. It does not prove delivery, correctness or that the user received the result.
- Match the proof to the claim: tests pass needs test output with zero failures; bug fixed needs the original symptom re-tested; published needs the live link opened; scheduled needs the saved schedule read back.

## Watch for the warning signs
- Words like should, probably and seems to, satisfaction before verification, and trusting a summary over the underlying record all mean the check has not been run.
- When verification fails or cannot be run, state the actual status plainly: what was checked, what failed, what remains unverified and what would unblock it. Do not soften a failure into a near-success.
- Re-verify after any correction, in every affected version, and check the pages or outputs a patch touched for new flaws the patch itself introduced.

## Attribution

- Adapted from [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent (MIT), screened 2026-12-21. Credit to Jesse Vincent and Superpowers contributors.
