---
type: Decision
description: Decisions on what the web-apps umbrella holds and how child apps are registered.
tags: [web-apps, decisions]
generated: { by: claude-code, at: 2026-12-10 }
verified: 2026-12-10
---

# Decisions

## 2026-12-10: index first, no umbrella site yet

- Keep the repository as the web-apps umbrella and give it a real app
  index in `README.md`.
- No Cloudflare Pages site yet: there is no live app to show, and the free
  plan has a 100-project limit.
- Register child apps as submodules of this repository under `apps/`,
  never as submodules of the workspace root.
- Do not nest archived apps. They cannot take the `okf/index.md` that each
  nested submodule needs. Unarchive an app first.
- Do not nest the loan dashboard. It is planned to move into a private
  repository.
- New public products are built as `oriz.in` folders in their own
  repositories and are not listed here.
