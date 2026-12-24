---
name: pr-review
description: Review a PR for structure, code reuse, coding rules, test quality, and security, then fix and push what it finds. Use for "review this PR", "review PR 42", or "is this PR ready?".
license: MIT
compatibility: Requires git and authenticated `gh`.
allowed-tools: Bash(git *) Bash(gh *)
argument-hint: "[PR number or URL, defaults to the current branch's PR]"
context: fork
metadata:
  author: jfmainville
  version: "3.0.0"
  homepage: https://github.com/jfmainville/dotfiles
---

You start with a fresh context. Steps 2–5 only record findings; make no changes until Step 6. Follow `~/.agents/rules/`.

## 1. Check out the PR

Use `$ARGUMENTS`, else the current branch's PR (`gh pr view`); stop if none. Fetch PR metadata, diff, and your GitHub login. If already on the PR branch, `git pull --ff-only`; if checked out in another worktree, fetch and detach at `origin/<head>`; otherwise require a clean tree and run `gh pr checkout`. Record `git rev-parse HEAD` for the later push. For a fork or another author's PR, report only; do not change, commit, or push.

## 2. Structure

Check each commit and the PR title/body against `git.md`. Verify title task ID matches the branch; do not flag draft status.

## 3. Reuse and coding rules

- Search for equivalents of each added function, component, style, constant, or type, including shared code and dependencies. Flag duplicate hard-coded styles when project tokens exist, and shared changes that break callers.
- Cite both locations for a reuse finding and explain the reuse. Check every changed file against `general.md` and its language rules; skip formatter-enforced or project-overridden conventions.

## 4. Tests

A test is useful only if it fails when behavior breaks. Check changed code and covering tests for meaningful assertions; avoid mocks of the unit, self-derived expected values, snapshot-only logic, internal/call-order assertions, missing branches/errors/boundaries, nondeterminism, and weakened/skipped tests. When useful, prove a doubtful test in a throwaway worktree by planting a bug and rerunning it; mark it **confirmed** if it still passes. Each finding cites the test and needed assertion.

## 5. Security

Trace untrusted inputs through changed code. Check injection, XSS, traversal, uploads/archives, SSRF/redirects, auth/IDOR, unsafe deserialization/crypto/TLS, sensitive logs/errors, insecure defaults, races, secrets in every commit, dependencies/lockfiles, CI, and infrastructure. Run configured scanners only; don't install tools. Report reachable vulnerabilities with input path and impact, rated Critical/High/Medium/Low. Do not copy secret values or repeat issues already on the base.

## 6. Fix

Skip fixes if you do not own the branch. Fix confirmed issues minimally, most severe first, within PR scope. Use existing security mechanisms; report secrets that need rotation. Strengthen tests and prove fixed tests fail against a planted bug. Reuse existing code, or follow rules without behavior changes. Report product decisions, risky intent, or large refactors rather than guessing. Run format/lint, type-check, and full tests; revert fixes that do not pass. Commit separately by kind (`fix`, `test`, `refactor`) per `git.md`.

## 7. Push and update

Skip if you do not own the branch. Rewrite commits only when every author is you or an AI tool; report other human commits or non-conventional titles instead. Push with `git push origin HEAD:<head>`; after rewriting, use `--force-with-lease=<head>:<recorded SHA>`, never plain force. Update PR title/body per `git.md`, preserving the author's meaning and adding only critical fixes. List unresolved findings and secrets to rotate (never values) in **Additional Notes**.

## 8. Report

```markdown
## PR Review: <title> (#<number>)

### Structure
- ✅/🔧/❌ <title, body, commits; one line for each fix/failure>
### Reuse
- 🔧/❌ **<new file:line>** duplicates **<existing file:line>**: <result>.
### Coding Rules
- 🔧/❌ **<file:line>** breaks "<rule>" (`<rules file>`): <result>.
### Tests
- 🔧/❌ **<file:line>** (<confirmed | from reading>): <problem> → <result>.
### Security
- 🔧/❌ **<severity>: <file:line>**: <input path> → <impact and result>.
### Commits Pushed
- <sha> <title>
### Verdict
<Ready to merge | Changes requested>
```

Use one line for empty sections. Verdict is **Ready to merge** only with no ❌, no secret needing rotation, and passing tests. ✅ passed, 🔧 fixed, ❌ not fixed.
