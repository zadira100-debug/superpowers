---
name: finishing-a-development-branch
description: Use when implementation work is complete and the user wants a summary or help deciding how to hand off, integrate, publish, or clean up the changes.
---

# Finishing Development Work

## Purpose

Summarize completed work and help with the next step the user wants. First inspect the relevant workspace and repository state. Do not assume the project uses Git, a feature branch, or a worktree.

## Review the result

- Summarize what changed and what remains.
- Check the working tree for related modifications and untracked files before proposing integration or cleanup.
- Run only the checks requested by the user or required by applicable project guidance. Report commands and outcomes accurately.
- If changes are incomplete or checks fail, explain that before presenting integration options.

## Choose the next step

Offer only actions relevant to the actual project state. The user may want to keep the work, review it, commit it, merge it, publish it, create a pull request, or clean up temporary files. State the target branch or destination when relevant.

Do not infer authorization for external or destructive actions from a request to finish implementation. Get explicit authorization before pushing, publishing, merging into a shared destination, or deleting a branch, worktree, or files unless the user has already authorized that exact action.

Before any action that may remove or overwrite data, list the affected files and preserve uncommitted or untracked work. Never use cleanup commands that could discard user changes without explicit authorization. If ownership or recoverability is unclear, stop and ask.

## After the user chooses

Carry out the selected action only within its stated scope. Re-check the resulting state and report what happened, including any errors or remaining work. If the choice is unavailable in the current environment, explain why and offer a practical next step.
