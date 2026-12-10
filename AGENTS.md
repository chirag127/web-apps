# web-apps agent guide

## What this repo is

`chirag127/web-apps` is a placeholder repository. It holds no application
code yet: only `README.md` and the `okf/` knowledge bundle.

## Commands

There is no package manifest, CI workflow, build, test or lint setup.
The only useful check is listing tracked files:

```sh
git ls-files
```

Healthy output today:

```text
AGENTS.md
README.md
okf/architecture.md
okf/commands.md
okf/index.md
```

When code is added, add one build, one test and one lint command that each
exit non-zero on failure, list them here with healthy output, and update
`okf/commands.md`.

## Constraints

- Public repo: never commit secrets, work emails, local user paths or
  private hostnames.
- Commit on `main` only; branches exist only while a PR is open.
- Commit identity is the GitHub noreply address.
- `AGENTS.md` is the only agent instruction file; do not add `CLAUDE.md`.
- Keep durable knowledge in `okf/` (OKF v0.3); never create `log.md`.

## Knowledge

Start at [okf/index.md](okf/index.md) for architecture and commands.
