# Muse-adapted agent skills

Streamlined agent skills adapted for Muse from top-tier open-source skills,
screened read-only for security, conflicts, licence and token cost before
adaptation (2026-12-21). Principles were adapted in original wording; hooks,
unvetted scripts and asset bundles were stripped, foreign tool names mapped,
and rules conflicting with the owner's approval gates, cost limits and
language/layout preferences removed.

## Skills
- `skill-security-gate` — vet external skills before installing (priority)
- `systematic-debugging`, `verification-before-completion` — evidence-first engineering (priority)
- `security-audit-scaled` — trust-boundary security review at approved cost
- `design-taste`, `webapp-testing` — visual direction and pre-delivery checks
- `marketing-content`, `kids-learning-design`, `skill-evaluation-lite`
- `decision-blindspot` — challenge claims/decisions before agreeing (2026-12-25)
- `document-layout-qa`, `video-prompt`, `ffmpeg-editing` — document and video craft
- `learning-plan`, `agent-operations` — teach by diagnosis; log and fix agent errors

## Install
Copy a skill folder into your agent's skills directory. Each `SKILL.md`
carries standard `name`/`description` frontmatter. No scripts or hooks are
included; nothing here executes on its own.

## Credits
These skills stand on the work of their originators — full credit to:
[NVIDIA](https://github.com/NVIDIA/SkillSpector) (SkillSpector),
[Jesse Vincent / obra](https://github.com/obra/superpowers) (Superpowers),
[Cloudflare](https://github.com/cloudflare/security-audit-skill),
[Trail of Bits](https://github.com/trailofbits/skills),
[Leonxlnx](https://github.com/Leonxlnx/taste-skill),
[Anthropic](https://github.com/anthropics/skills) and Learning Commons,
[Corey Haines](https://github.com/coreyhaines31/marketingskills),
[Johna2an](https://github.com/Johna2an/critical-thinking),
[soheilmomeniii](https://github.com/soheilmomeniii/blindspot-check),
[Hoodas101](https://github.com/Hoodas101/bias-correction),
[kcchien](https://github.com/kcchien/model-thinking),
[tw93](https://github.com/tw93/Kami),
[masonmosen](https://github.com/masonmosen/muse-video-prompt-skill),
[Vincentwei1021](https://github.com/Vincentwei1021/video-shotcraft),
[read2017](https://github.com/read2017/learn-anything-with-AI),
and [Chisiki1](https://github.com/Chisiki1/muse-agent-operations-kit).
Adaptation, screening and streamlining for Muse are ours; the underlying
methods are theirs. Per-skill attribution is in each `SKILL.md` and `NOTICE.md`.

## Licence and attribution
See `NOTICE.md`. Most adaptations are MIT-licensed (see `LICENSE`);
`security-audit-scaled` includes material adapted from Trail of Bits skills
under CC BY-SA 4.0 and is licensed accordingly. No upstream endorsement is
claimed.
