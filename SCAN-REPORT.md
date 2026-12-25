# SkillSpector scan report — 2026-12-21, updated 2026-12-25 (v0.2.0)
Scanner: NVIDIA SkillSpector v2.14.0, static mode (--no-llm), run with no
credentials in an isolated venv. Each skill scanned individually and the
whole repack scanned together; analysis coverage 100%, execution successful.
Semantic (LLM) analyzers were disabled by configuration, so this is static
evidence beside the manual conflict screening, not proof on its own.

| Skill | Risk score | Issues | Recommendation |
|---|---|---|---|
| skill-security-gate | 0 | 0 (after wording fix, see below) | CAUTION* |
| systematic-debugging | 0 | 0 | CAUTION* |
| verification-before-completion | 0 | 0 | SAFE |
| security-audit-scaled | 0 | 0 | CAUTION* |
| design-taste | 0 | 0 | SAFE |
| webapp-testing | 0 | 0 | CAUTION* |
| marketing-content | 0 | 0 | CAUTION* |
| kids-learning-design | 0 | 0 | CAUTION* |
| skill-evaluation-lite | 0 | 0 | CAUTION* |
| decision-blindspot | 0 | 0 | SAFE |
| document-layout-qa | 0 | 0 | SAFE |
| video-prompt | 0 | 0 | SAFE |
| ffmpeg-editing | 0 | 0 | SAFE |
| learning-plan | 0 | 0 | SAFE |
| agent-operations | 0 | 0 | SAFE |

*CAUTION with score 0 and no issues reflects disabled semantic analysis.
One initial MEDIUM finding (EA2 excessive agency) in skill-security-gate was
a false positive on a prohibitive phrase; reworded to
"unless the user explicitly approves" and rescanned clean (score 0, 0 issues).
No scripts, hooks, network calls, secrets or personal context are included.

Whole-repack rescan 2026-12-25: score 0, LOW, SAFE, 0 issues (15 skills).
