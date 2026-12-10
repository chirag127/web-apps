# web-apps

The umbrella repository for standalone web apps by chirag127. It holds no
app code itself. It is the index of those apps and the place to nest them
as Git submodules.

New public products are built as folders on `oriz.in`, each in its own
repository, so they are not listed here.

## Web apps

All five apps below are archived (read-only) on GitHub. Facts come from
`gh repo view` and the repository audit, both on 2026-12-10.

- [prepaid-plan-compare-india](https://github.com/chirag127/prepaid-plan-compare-india):
  a Vite and React app that compares Jio, Airtel and Vi prepaid plans.
- [time-to-money-calculator](https://github.com/chirag127/time-to-money-calculator):
  an Astro site with time-to-money and income calculators.
- [games](https://github.com/chirag127/games): an offline browser games PWA
  (2048, Sudoku, Tetris, Chess and more) in plain HTML, CSS and JavaScript.
- [multisearchx](https://github.com/chirag127/multisearchx): a plain
  JavaScript page that searches many terms across many search engines at once.
- [LyricLens-AI-Song-Meaning-Web-App](https://github.com/chirag127/LyricLens-AI-Song-Meaning-Web-App):
  a client-side app that finds song lyrics and explains their meaning with
  the user's own AI key.

None of them is nested as a submodule yet. Archived repositories cannot
take new commits, so they cannot get the `okf/index.md` that every nested
submodule needs. Unarchive an app first when it is revived, then add it.

## Not in this umbrella

The LenDenClub loan dashboard (`my-lenden-club-portfolio-analysis`, old
name `ldcds`) is not nested here. It is planned to move into a private
repository, and a public umbrella should not point at it.

## Add a web app

1. Make sure the app repository has `README.md`, `AGENTS.md`, `LICENSE` and
   `okf/index.md`.
2. Add it under `apps/`:

   ```sh
   git submodule add -b main https://github.com/chirag127/<repo>.git apps/<repo>
   ```

3. Add it to the list above and to `okf/architecture.md`.
4. Commit and push to `main`.

## Checks

The repository has no build or tests. Lint the Markdown:

```sh
markdownlint-cli2 "**/*.md"
```

## Project layout

- `README.md`: this file and the app index.
- `AGENTS.md`: rules for coding agents.
- `LICENSE`: MIT.
- `okf/`: knowledge bundle (OKF v0.3). Start at `okf/index.md`.

## License

MIT. See [LICENSE](LICENSE).
