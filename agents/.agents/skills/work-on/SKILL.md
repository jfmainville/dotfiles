---
name: work-on
description: Start a task from a `TASK-ID-branch-name` argument. Pulls the ClickUp task, branches, implements it, commits, and opens a draft PR. Use for "work on NUA-1234-add-login" or starting a ticket.
license: MIT
compatibility: Requires git, authenticated `gh`, and the ClickUp MCP server.
allowed-tools: Bash(git *) Bash(gh *) mcp__clickup__clickup_get_task mcp__clickup__clickup_get_task_comments
argument-hint: <TASK-ID-branch-name> [base-branch]
metadata:
  author: jfmainville
  version: "2.0.0"
  homepage: https://github.com/jfmainville/dotfiles
---

Arguments: `$ARGUMENTS` (`<branch-name> [base-branch]`).

## 1. Parse

- Use the first argument as the branch name verbatim; its leading `^[A-Za-z]+-[0-9]+` is the task ID. Ask if absent.
- Base is the second argument, else `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`, falling back to `git remote show origin`.

## 2. Read the task

Fetch the task by custom ID with its description and read comments when the description is thin. If missing or still unclear, ask the user.

## 3. Branch

If the worktree is dirty or the branch exists, ask before proceeding. Otherwise:

```bash
git fetch origin "$BASE" && git checkout "$BASE" && git pull --ff-only origin "$BASE" && git checkout -b "$BRANCH"
```

## 4. Implement

Follow `~/.agents/rules/general.md` and the relevant language rules. Run the project's type-check and tests.

## 5. Commit and open a draft PR

Run formatting and lint checks. Commit, push, and create a draft PR against the base per `~/.agents/rules/git.md`. Resolve both effective author fields with `git config user.name` and `git config user.email`; if either is unset, configure it per `git.md`, then verify both values. After later pushes, update the PR title and body as required. Report the PR URL.
