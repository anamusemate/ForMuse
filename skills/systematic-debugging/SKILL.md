---
name: systematic-debugging
description: Find the root cause of a bug, test failure or unexpected behaviour before proposing a fix: reproduce, isolate, trace data flow, test one hypothesis at a time. Use before fixing anything non-trivial.
---

# Systematic Debugging

## No fix without a root cause
- Reproduce the failure first, with the smallest input that triggers it. If it cannot be reproduced, say so and gather evidence instead of guessing.
- Read the error completely, including stack traces and line numbers, before forming a theory. Check what changed recently: code, config, data, environment, dependencies.
- Trace the bad value backwards to where it first becomes wrong. Fix at the source, not where the symptom surfaces.

## One hypothesis at a time
- State the hypothesis and what evidence would confirm or refute it, then run the smallest check that decides it. Change one variable per test.
- Add diagnostic output at component boundaries when the failure crosses systems: what enters, what leaves, what the environment holds. Check that a variable exists without printing its value when it could be a secret.
- When a fix fails, return to evidence rather than stacking another guess. Two failed fixes mean the model of the system is wrong; re-read the code path end to end.
- Beware timing and ordering: wait for the condition that matters, not a fixed delay, and check for shared state polluted by an earlier step or test.

## Close the loop
- After fixing, re-run the original reproduction and the surrounding tests. A fix that cannot be shown to change the failing case is not yet a fix.
- Note the root cause in one line where the next reader will find it, so the same class of bug is recognised faster.

## Attribution

- Adapted from [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent (MIT), screened 2026-12-21; bundled script stripped. Credit to Jesse Vincent and Superpowers contributors.
