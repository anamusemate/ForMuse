---
name: skill-evaluation-lite
description: Improve a skill with a small, cost-capped evaluation: a few representative tasks, with and without the skill, compared on outcome and tokens. Use when creating or revising a custom skill.
---

# Skill Evaluation Lite

## Small evals, honest costs
- Pick two or three representative tasks, including one the skill should not trigger on. Run each with and without the skill only when the comparison will change a decision, and state the token cost before spawning paired subagents.
- Judge outcome quality, triggering accuracy and token spend together. A skill that wins by spending several times more needs a stated reason.
- Snapshot the old version before editing, change one thing at a time, and re-run the same tasks so results stay comparable.
- Confirm the skill is findable by search for the task it serves, carries no personal context or secrets, and keeps the user's approval gates. Record what was tested and what was not.

## Attribution

- Adapted from [Anthropic skills](https://github.com/anthropics/skills) skill-creator by Anthropic (Apache-2.0), screened 2026-12-21; scripts stripped, evals cost-capped. Credit to Anthropic.
