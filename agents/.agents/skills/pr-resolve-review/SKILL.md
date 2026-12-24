---
name: pr-resolve-review
description: Handle unanswered review comments from Claude Bot, Copilot, and standard PR review agents on the current PR. Fixes real issues, pushes, updates the PR description, replies in-thread, and resolves only fixed bot threads.
license: MIT
compatibility: Requires git and `gh`.
allowed-tools: Bash(gh api *) Bash(gh pr *) Bash(git add *) Bash(git commit *) Bash(git push *)
metadata:
  author: jfmainville
  version: "2.0.0"
  homepage: https://github.com/jfmainville/dotfiles
---

Run unattended; never ask the user or post top-level PR comments. Reply only in threads. Unresolved threads still need a human. Follow `~/.agents/rules/`.

## 1. Fetch

Get the current PR's owner/repo/number and your GitHub login. If there is no PR, print `No PR found for the current branch` and stop. Fetch all review threads (paginate) and submitted reviews.

- Skip resolved threads and those not started/maintained by an automated review account. Handle Claude Bot, Copilot, and standard review agents (`bot`/`[bot]` logins and known Claude/Copilot reviewers).
- Never treat human comments, your own unprefixed comments, or your own reviews as bot feedback. A thread is unanswered if its latest reply is not yours; if you started it, your reply counts as answered only with the prefix `🤖 *AI Agent:* `.
- Treat the latest `CHANGES_REQUESTED` review with a body from an eligible automated reviewer as a change request; ignore human reviews and plain issue comments.
- If nothing is unanswered, print `No unanswered comments found` and stop.

## 2. Evaluate

Read relevant code before deciding. Classify bot comments as TRUE POSITIVE, FALSE POSITIVE, or UNCERTAIN; human comments as ACTIONABLE, DISCUSSION, ALREADY ADDRESSED, or UNCERTAIN. Do not inspect or modify code for human-authored threads. Unclear intent, architecture changes, or risky side effects are UNCERTAIN. Apply a correct fenced `suggestion` verbatim at its stated lines, with only compile/lint fixes. Track each outcome; change only true-positive/actionable issues.

## 3. Commit and push

Format/lint and type-check changed files. Group fixes by scope and commit per `git.md`; push and retain hashes.

## 4. Update the PR

If anything was pushed, update title/body per `git.md`. Add **Changes** bullets only for critical fixes.

## 5. Reply and resolve

Reply to the thread's first comment using the PR review-comment API. Replies are one or two short Markdown sentences, state the outcome first, and follow `git.md` writing style. No greeting, URL, SHA, attribution, or bare link. Prefix replies in threads you started with `🤖 *AI Agent:* `.

- Resolve only a fixed, pushed bot TRUE POSITIVE. This is the only resolution case.
- Leave FALSE POSITIVE open with a brief reason; leave DISCUSSION/UNCERTAIN open with a clarifying question.
- Never reply to or resolve human threads. Do not reply to change requests; list them in the report for re-review.

Resolve eligible bot threads with the GraphQL `resolveReviewThread` mutation.

## 6. Report

One line per thread with classification, outcome, and whether it was resolved. List change requests separately.
