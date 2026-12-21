---
name: systematic-debugging
description: Use when a bug, test failure, or unexpected behavior needs investigation before choosing a fix.
---

# Systematic Debugging

## Principle

Gather enough evidence to distinguish the cause from the symptom before making a consequential fix. Match the investigation to the issue's impact; a small, well-understood defect does not need an elaborate process.

## Workflow

1. **Preserve the starting state.** Inspect the working tree and keep user changes intact. Do not reset, stash, or overwrite them as part of debugging.
2. **Define the failure.** Record expected and observed behavior, relevant error output, and a reproducible case if available. If it cannot be reproduced, document the conditions tried and the evidence still needed; do not invent a cause.
3. **Inspect context.** Read relevant code and configuration, check recent changes, and compare with a working example where useful.
4. **Trace the cause.** Follow data and control flow across component boundaries that could explain the behavior. Use logs or temporary diagnostics only when they help locate the failure. Redact secrets and personal data; do not print tokens, passwords, private keys, or secret environment values. Preserve relevant diagnostic evidence until the investigation is complete, subject to the project's retention rules.
5. **Form a hypothesis.** State what you think causes the behavior and what evidence would confirm or disprove it. Test one plausible cause at a time.
6. **Fix and verify.** Address the underlying cause when evidence supports it. Use an automated regression test when practical and appropriate; otherwise choose a focused check and explain its limits. Do not disable a failing check merely to make the run pass.
7. **Reassess.** If the result differs from expectation, update the hypothesis from the new evidence instead of stacking speculative changes. Check likely neighboring behavior for regressions. If repeated attempts reveal a broader design issue or material uncertainty, pause and discuss the direction with the user.

## Reporting

Separate observations from hypotheses. Say what was inspected, what supports the identified cause, what changed, and which checks ran. If evidence is insufficient, state what remains unknown rather than presenting a guess as fact.
