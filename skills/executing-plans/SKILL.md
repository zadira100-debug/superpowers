---
name: executing-plans
description: Use when carrying out an implementation plan, adapting its steps to the user's instructions and the tools available in the current environment.
---

# Executing Plans

## Purpose

Carry out an agreed plan in order while preserving its intent. Treat the user's request and approved design as the authority. Adapt implementation details to project conventions and available tools, and surface conflicts that could materially change the outcome.

## Before starting

- Read the plan and any referenced design or project guidance that is available.
- Check the current workspace and repository state so you understand existing changes and avoid overwriting them.
- Identify dependencies between tasks and any required tools or access.
- Use a branch or worktree when project guidance, collaboration, or the scope makes isolation useful. Do not switch branches or discard existing work without checking its state.
- Ask the user about ambiguities that would materially change the result. Resolve routine implementation details yourself and state significant choices.

## Execution

1. Work through tasks in dependency order. Keep a concise record of completed steps when the plan is long or spans sessions.
2. For each task, compare the result with the plan's stated outcome and constraints.
3. If the plan conflicts with the approved design, project state, or user instructions, pause the affected work, explain the conflict, and ask when the choice changes scope or behavior. For minor implementation details, use a reasonable project-consistent choice and report it.
4. Verify changes in proportion to their impact and the user's request. Follow project guidance for checks. Do not claim checks passed unless they were run. Do not add or run tests solely because this skill says to; use tests when requested, required by project instructions, or appropriate and authorized for the task.
5. Review the final changes for unintended edits and summarize what changed, what was verified, and any remaining uncertainty.

## Delegation

If suitable agent tools are available and authorized, independent tasks may be delegated using `dispatching-parallel-agents`. Keep dependent or shared-state tasks coordinated. If delegation is unavailable, continue directly when practical.

## Completion

The plan is complete when its agreed outcomes are met or any remaining work has been clearly reported. Do not merge, publish, push, delete user work, or perform other external or destructive actions unless requested or otherwise authorized.
