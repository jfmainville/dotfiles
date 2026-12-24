---
name: style-guide
description: Generate or update `~/.agents/rules/<language>.md` from repository conventions, filling gaps from the language's main style guide. Use for "style-guide python" or "update the Go rules from ~/projects/app".
license: MIT
argument-hint: <language> [repository paths...]
metadata:
  author: jfmainville
  version: "2.0.0"
  homepage: https://github.com/jfmainville/dotfiles
---

Arguments: `$ARGUMENTS`. Language is required. Repositories default to the current repo plus `~/dotfiles` when it uses that language. Write lowercase to `$(readlink -f ~/.agents)/rules/<language>.md`.

## 1. Read

Read `general.md` and the existing language rules. Match their layout, never repeat general rules, and preserve rules that remain true.

## 2. Inspect

- Find formatter, linter, type-checker, and test commands in project config/CI and `~/dotfiles/nvim/.config/nvim/lua/plugins/{conform,mason}.lua`; list commands under **Tooling**, not as conventions.
- Sample 10–20 source and test files across areas. Promote only consistent patterns to rules.
- Check supported versions per `general.md`; include stable features they support, with version gates where needed.
- Fill gaps with concrete, checkable guidance from the language's main guide. List common preferred packages only when they have at least 1,000 GitHub stars.

## 3. Write

Use this structure, omitting empty sections:

```markdown
---
paths: ["**/*.<extension>"]
---

# <Language> Rules

## Tooling
| Task | Command |

## Versions and Modern Features
## Conventions
## Preferred Packages
## Testing
## Avoid
```

Keep each rule to one concrete line, include every file extension in `paths`, and stay under 60 lines. For a new language, add it to `general.md`; if its linter is missing from `mason.lua`, tell the user which tool to add.

## 4. Verify and report

Run the formatter/linter from `general.md` on changed files. Report the path, created/updated status, each rule changed and its source, and inconsistent conventions you left out. Don't commit.
