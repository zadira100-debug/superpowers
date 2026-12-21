---
name: using-git-worktrees
description: Use when a Git worktree would provide useful isolation for parallel work, risky changes, or keeping the current checkout undisturbed.
---

# Using Git Worktrees

## Purpose

A Git worktree gives a repository another working directory and branch checkout. Use one when isolation helps the task and the repository supports it. Do not create one for every task by default.

## Before creating a worktree

- Confirm the current directory is a Git repository and inspect its status.
- Preserve existing user changes; do not reset, stash, overwrite, or remove them without authorization.
- Check whether the proposed branch or worktree path already exists.
- Follow repository conventions for worktree locations and branch names.

## Create and use

Use standard Git worktree commands appropriate to the repository, such as `git worktree add <path> -b <branch>`. Confirm the resulting path, branch, and status before editing. Work only in the intended checkout and avoid concurrent edits to the same files from multiple worktrees.

## Finish

Do not remove a worktree or branch automatically. First inspect and report uncommitted and untracked files. Remove it only when requested or explicitly authorized, and only after confirming the exact target. If the worktree is managed by the host environment, leave its lifecycle to that environment.
