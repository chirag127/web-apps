---
type: Reference
description: Commands for web-apps; the only check is the Markdown lint.
tags: [web-apps, commands]
generated: { by: claude-code, at: 2026-12-10 }
verified: 2026-12-10
---

# Commands

There is no build or test, because the repository holds no code.

## Lint

```sh
markdownlint-cli2 "**/*.md"
```

Healthy output ends with `Summary: 0 issues in 0 files`. It exits non-zero when
a file fails.

## Tracked files

```sh
git ls-files
```

Healthy output today:

```text
AGENTS.md
LICENSE
README.md
okf/architecture.md
okf/commands.md
okf/decisions.md
okf/index.md
```

## Add a web app

```sh
git submodule add -b main https://github.com/chirag127/<repo>.git apps/<repo>
```
