---
name: verification-before-completion
description: Use before reporting work as complete when the task benefits from a concrete final check.
---

# Verification Before Completion

## Principle

Base completion claims on evidence from the current state of the work. Choose checks that fit the user's request, the change's impact, and project guidance.

## Checklist

- Confirm the requested outcome is present.
- Inspect the final diff or artifact for unintended changes when applicable.
- Run the relevant checks that were requested or required. If no useful automated check exists, use a focused manual or structural check where possible.
- Read the results and distinguish passed, failed, skipped, and unavailable checks.
- Report limitations and unrelated failures accurately.

Do not add or run tests solely because this skill says to. Do not claim a check passed if it was not run, or claim a result proves more than it does.
