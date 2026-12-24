---
name: tech-docs
description: Write or update a repository's technical docs (architecture and implementation per service, with Mermaid diagrams and tables) on a given branch, then commit and open a draft PR. Use for "tech-docs NUA-1234-billing-docs", "document this repo", or "update the docs".
license: MIT
compatibility: Requires git and authenticated `gh`.
allowed-tools: Bash(git *) Bash(gh *)
argument-hint: "<branch-name> [product, service, or path] [output directory, defaults to docs]"
metadata:
  author: jfmainville
  version: "2.0.0"
  homepage: https://github.com/jfmainville/dotfiles
---

Document how each service is built and works, focusing on what a new engineer needs. Follow `~/.agents/rules/`.

## 1. Parse and branch

Arguments: `$ARGUMENTS` (`<branch-name> [target] [output-dir]`). Branch name is required and used verbatim; target defaults to the whole repo and output to `docs/`. If the worktree is dirty or branch exists, ask first. Otherwise branch from the freshly pulled default branch, found with `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.

## 2. Understand

Document only facts confirmed in code, config, or infrastructure. Detect monorepos; for each service identify entry points, interfaces (routes, gRPC, queues, CLI), stores, external dependencies, configuration, cloud services, and CI/deploy flow. Update existing docs and READMEs rather than replacing useful content; remove stale information.

## 3. Structure

Use as few files as possible:

```text
docs/README.md          # purpose and index
docs/architecture.md   # cloud diagram, components, flows, stores, dependencies
docs/implementation.md # layout, modules, config/env, run, test, deploy
```

For monorepos, use `docs/README.md`, `docs/general/architecture.md`, optional `docs/general/conventions.md`, and `docs/<product>/` with the three files above. Link to shared material rather than repeating it.

## 4. Write

- Be concise; explain only non-obvious decisions. Prefer tables/lists, paragraphs up to three sentences, and bullets ending with periods.
- Short Title Case headings; no horizontal rules, em dashes, or separator colons/semicolons.
- Use inline code for technical names and relative links to source files.
- Use Mermaid, not images or ASCII art. Introduce each diagram with one sentence. Architecture uses a provider/account/region/network flowchart; main request/auth/job/deploy flows use sequence diagrams. Use ER/state diagrams where they fit.

## 5. Verify and deliver

Run formatting/lint per `general.md`; render-check Mermaid with `npx -y @mermaid-js/mermaid-cli` if available. Commit as `docs` with product/`general` scope per `git.md` (one commit per product in a monorepo), then open a draft PR. In PR **Changes**, list products documented or materially changed; in **Additional Notes**, list anything unconfirmed. Report the PR URL.
