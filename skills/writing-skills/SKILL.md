---
name: writing-skills
description: Use when creating or revising a reusable instruction skill for agents or people.
---

# Writing Skills

## Purpose

Write instructions that help a reader complete a recurring task reliably in the intended environment.

## Process

1. Identify the audience, task, expected outcome, and situations where the skill applies.
2. Check available tools, project conventions, and any source material the skill depends on. Do not assume a tool or path exists.
3. Organize the guidance into a concise workflow, decision points, and relevant examples. Separate required safeguards from optional techniques.
4. Use direct, actionable language. Prefer observable criteria over slogans, absolutes, and repeated warnings.
5. Check that examples match the instructions and that referenced files, commands, and links are present or clearly marked as environment-specific.
6. Review for conflicts with user instructions and broader project guidance. Keep the skill focused and maintainable.

## Validation

When a skill changes agent behavior and suitable scenarios are available, check it against representative cases, including a case where it should not apply. Compare observed behavior with the intended outcome and revise unclear or ineffective instructions. A single scenario is evidence about that scenario, not proof of general reliability. Do not use real secrets or sensitive user data in skill examples or validation prompts, and do not claim tests were run unless they were.

## Quality checks

A useful skill states when to use it, what information or tools it needs, what to do when those are unavailable, and how to report the result. Avoid process requirements that create needless work or make unsupported claims about capabilities.
