---
name: using-git-worktrees
description: Use when a Git worktree would provide useful isolation for parallel work, risky changes, or keeping the current checkout undisturbed.
---

# Using Git Worktrees

## Purpose

A Git worktree gives a repository another working directory and branch checkout. Use one when isolation helps the task and the repository supports it. Do not create one for every task by default.

## Detect the current workspace

Before creating anything, inspect the repository, current branch, commit, and working tree. Preserve all existing user changes. Compare `git rev-parse --git-dir` with `git rev-parse --git-common-dir` to detect a linked worktree. Also check `git rev-parse --show-superproject-working-tree`; a submodule can have a different Git directory without being a linked worktree. If already in a linked worktree, report its path and branch and continue there unless the user asks for another workspace.

## Choose whether and how to isolate

- Use a host or platform worktree tool when one is available and appropriate; it may own workspace lifecycle and cleanup.
- Otherwise, use a Git worktree only when isolation is useful for the task. If the user's preference is not known and creating one would be a meaningful change to their workspace, ask first. Honor an existing preference without asking again.
- Before creation, check the exact target path and branch for conflicts. Do not reset, stash, overwrite, or remove existing work to make room.
- Prefer the user's declared location, then an existing repository worktree directory, then a suitable project-local `.worktrees/` directory. If a project-local directory is not ignored, explain the issue and get authorization before editing `.gitignore`. Never commit that edit automatically.
- Record the selected path, branch, and starting commit. After creation, verify the new worktree is on the expected branch and base. If history diverged or the base is unclear, stop and ask; never reset or force-push to resolve it.

## Before creating a worktree

- Confirm the current directory is a Git repository and inspect its status.
- Preserve existing user changes; do not reset, stash, overwrite, or remove them without authorization.
- Check whether the proposed branch or worktree path already exists.
- Follow repository conventions for worktree locations and branch names.

## Create and use

Use standard Git worktree commands appropriate to the repository, such as `git worktree add <path> -b <branch>`. Confirm the resulting path, branch, and status before editing. Work only in the intended checkout and avoid concurrent edits to the same files from multiple worktrees.

Prepare dependencies only when required. First inspect the existing environment and the project's documented setup. Do not run package installation, network access, setup scripts, or commands that may change lockfiles or shared environments automatically. Before implementation, run a relevant baseline check when practical; if it fails, record the existing failure and ask whether to proceed when it affects the task. Do not treat an unavailable or unsuitable test suite as proof that the worktree is unsafe.

For tasks spanning multiple Git repositories, inspect and isolate each repository independently. Matching branch names can help coordination but do not make separate repositories a single transaction.

## Finish

Do not remove a worktree or branch automatically. First inspect and report uncommitted and untracked files. Remove it only when requested or explicitly authorized, and only after confirming the exact target. If the worktree is managed by the host environment, leave its lifecycle to that environment.
