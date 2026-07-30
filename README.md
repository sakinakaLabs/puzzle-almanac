# Puzzle Almanac

A self-contained Sudoku + Pips web app with its own puzzle generators — no dependency on NYT Games or any backend. Every puzzle is generated deterministically from its date and difficulty, so you can jump to any day, past or present, and always get the same puzzle back.

## Features

- **Sudoku** — three difficulty tiers (Easy / Medium / Hard), each graded by the actual human solving techniques required (singles only, locked candidates & subsets, or X-Wing/XY-Wing), not just clue count, so the tiers target realistic solve times.
- **Pips** — an original take on NYT's domino-placement puzzle: irregular boards, region clues (sum / all-equal / all-different), with a select → rotate → drag-to-place interaction.
- Score history, streaks, and a best-times/heatmap view (the "Almanac" tab), stored locally in the browser.
- Light/dark theme, responsive layout, no build step and no external runtime dependencies.

## Running it

Just open `index.html` in a browser — everything is plain HTML/CSS/JS. To serve it (e.g. via GitHub Pages), point Pages at the repo root; the two custom fonts load from the `fonts/` folder via relative paths.

## Project structure

```
index.html   the entire app (markup, styles, and logic)
fonts/       Fraunces (display) and IBM Plex Mono (numerals), self-hosted as .woff2
LICENSE      MIT
```

## Notes

Scores and in-progress puzzle state are stored in the browser's `localStorage`, scoped to wherever the page is served from — they won't follow you between, say, a local file and a GitHub Pages deployment.
