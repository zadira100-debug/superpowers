---
name: test-driven-development
description: Use when test-first development is appropriate for a feature, bug fix, or behavior change.
---

# Test-Driven Development

## Principle

When practical, write a focused test for intended behavior, confirm it catches the missing behavior, implement the smallest change that satisfies it, then rerun the test and relevant checks.

## Cycle

1. **Define behavior.** Choose one observable behavior and write a clear test for it, following the project's conventions.
2. **Check the test.** Run it before implementation when feasible. Confirm it fails for the expected reason. If it passes already, reassess whether the behavior exists or the test is exercising the intended case.
3. **Implement.** Make the smallest change that satisfies the behavior without unrelated additions.
4. **Verify.** Run the focused test and any broader checks required by project guidance or the task. Report failures and distinguish pre-existing failures from changes caused by the work when evidence permits.
5. **Refactor if useful.** Improve structure only while preserving the verified behavior.

## Adaptation

Follow the user's instructions and repository guidance. For exploratory prototypes, generated output, configuration-only changes, or work with no practical test harness, use an appropriate alternative check and state its limits. Do not claim test-first work if the test was written after the implementation.

Tests should focus on observable behavior, use real code where practical, and mock dependencies only when needed to isolate a boundary. Keep test complexity proportionate to the behavior being protected.
