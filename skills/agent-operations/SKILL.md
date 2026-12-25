---
name: agent-operations
description: Error log for the agent: root cause, process fix, verify the fix on real work.
---

# Agent Operations

## Log the defect, not the embarrassment

- After a significant error or user correction, record plainly: what happened, what it cost, what evidence showed it, and what the user had to catch that checks missed.
- Distinguish a one-off slip from a process gap. Only process gaps get a standing rule; one-offs get noted and watched.

## Find the root cause

- Ask why the existing check did not catch it: check absent, check too narrow, partial result presented as complete, or verdict claimed that only the user can give.
- Fix the earliest point where the failure became likely, not only the final output.

## Verify the fix

- A fix is not done when written; it is done when the next similar task passes the new check. Say which task will prove it.
- Sweep for the same error class elsewhere (other pages, posts, files) before reporting the fix complete.
- Keep the log short and current: retire rules that no longer earn their token cost, and never let the log become a substitute for doing the work.

## Attribution

- Core spirit adapted from Chisiki1/muse-agent-operations-kit (MIT), screened 2026-12-25. Credit to that author; wording and rules here are original, and no scripts were taken.