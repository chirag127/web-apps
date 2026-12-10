# web-apps agent guide

## What this repo is

`chirag127/web-apps` is the umbrella for standalone web apps. It holds no
app code: only the app index in `README.md`, this file, `LICENSE` and the
`okf/` knowledge bundle. Child apps are added as submodules under `apps/`.
No app is nested yet (see `README.md` for why).

## Commands

There is no package manifest, build or test. The one check is the Markdown
lint, which exits non-zero on failure:

```sh
markdownlint-cli2 "**/*.md"
```

Healthy output ends with:

```text
Summary: 0 issues in 0 files
```

List tracked files:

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

1. The app repo must have `README.md`, `AGENTS.md`, `LICENSE` and
   `okf/index.md`, and must not be archived.
2. `git submodule add -b main https://github.com/chirag127/<repo>.git apps/<repo>`
3. Add it to the index in `README.md` and to `okf/architecture.md`.

Register child apps here, never as submodules of the workspace root.
Do not nest repos that hold private data.

## Constraints

- Public repo: never commit secrets, work emails, local user paths or
  private hostnames. Scan with betterleaks before each push.
- Commit on `main` only; branches exist only while a PR is open.
- Commit identity is the GitHub noreply address.
- `AGENTS.md` is the only agent instruction file; do not add `CLAUDE.md`.

## Knowledge (OKF)

- Read [okf/index.md](okf/index.md) first.
- Follow OKF v0.3. OKF is the only memory store.
- Never deprecate a note: update it in place or delete it.
- Never create or maintain `log.md`; Git holds the history.
