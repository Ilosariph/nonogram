# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

- `npm start` — static server at http://localhost:8000 (python3 http.server on `public/`).
- `npm test` — generator tests via `node --test` (no dependencies).
- `docker compose up` — nginx serving `public/` on port 5000.

## Architecture

Static site, no backend, no build step:

- **`public/js/nonogram.js`** — pure logic: `generate(seed, size)` (deterministic via FNV-hashed seed + mulberry32), `getGroups`, `column`, `arrEq`.
- **`public/js/main.js`** — all UI/game code (ES module).
- **`public/js/tutorial.js`** — animated "How to play" modal shared by the siwi.li games (copied, keep in sync; its CSS block sits at the end of `styles.css`): pages of text + a looping scene, `steps`/`pointer`/`caption`/`chips`/`keycap` helpers. Opened by the `?` top-bar button or the `?` key; swallows all keys while open.
- **`public/js/i18n.js`** — English/German UI shared by the siwi.li games (copied, keep in sync): English text is the key, `t('…', vars)` looks it up in **`public/js/de.js`** (this game's German strings, Swiss spelling, no ß). On import it picks the language (`?lang=` from the landing page → localStorage `lang` → browser language) and translates the static page: text nodes, `title`/`placeholder`/`aria-label`, and `[data-i18n]` innerHTML (`data-i18n-skip` opts out); `#langToggle` switches and reloads. `tests/i18n.test.mjs` fails when a `t()` literal, page text or server message has no German entry; strings looked up at runtime go in `de.js` `dynamic`.
- **`public/js/howto.js`** — this game's tutorial pages: scripted mini boards built with the game's own board markup/CSS (and logic where useful).
- **`public/index.html`**, **`public/styles.css`** — markup and styles.

**Key design decisions:**
- Same seed + size always produces the same puzzle.
- Generation OR-blends a row-biased and a column-biased random pass, then ensures no empty rows/columns.
- Win = every row/column clue satisfied (any valid solution counts). Lives mode checks each move against the generated solution.

**Frontend state (module globals in main.js):**
- `grid[r][c]` — `0`=empty, `1`=filled, `2`=marked
- `mode` — `"fill"` or `"mark"`
- `puzzle` — `{ seed, size, rowClues, colClues, solution }`
- `solved` — win flag; `timerSec` — elapsed seconds
