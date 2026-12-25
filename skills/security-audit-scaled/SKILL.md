---
name: security-audit-scaled
description: Review code for vulnerabilities that violate a real trust boundary, at a cost the user approved: guidance, diff review, or a bounded audit with verified findings. Use for security questions, pre-launch checks and dependency or default-configuration risk.
---

# Security Audit, Scaled

## Choose the cheapest mode that fits
- Guidance for a question, diff review for one change, a bounded unit review for a codebase. A full multi-agent audit can consume a large share of a weekly token limit; state the estimated agents, hours and token cost and get approval before starting one.
- Loading this skill authorises no audit, file creation or network lookup by itself. Dependency advisory checks send package names and versions out; ask first.

## Findings need a trust boundary
- Report a vulnerability only with a concrete affected principal, resource and security outcome, source evidence, a safe reproduction or reason it cannot be reproduced, priority and the smallest effective fix.
- Check the recurring classes: injection, broken access control, insecure defaults (fallback secrets, fail-open switches), dangerous configuration that makes the easy path the insecure path, supply-chain risk (install-time scripts, abandoned or single-publisher dependencies, unpinned versions), and attacker-controlled input reaching an agent in CI through environment variables as well as direct expression.
- Unavailable data is never evidence of risk, and an absent measurement is never a clean verdict. Say what was not checked.
- Secure usage should be the path of least resistance: when reviewing an interface or config, flag designs where safety depends on reading documentation carefully or remembering special rules.

## Report plainly
- Separate confirmed findings, needs-validation candidates and checked-clean areas. Give owners evidence they can act on without re-running the whole audit.

## Attribution

- Adapted from [Cloudflare security-audit-skill](https://github.com/cloudflare/security-audit-skill) by Cloudflare (MIT) and [Trail of Bits skills](https://github.com/trailofbits/skills) by Trail of Bits (CC BY-SA 4.0, attributed; keep separated if repacked), screened 2026-12-21. Credit to the Cloudflare and Trail of Bits teams.
