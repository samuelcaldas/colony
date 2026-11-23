# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Run everything from `colony-voxel-jam/` (the repo root is not the game project).

```
npm install                # deps: three@0.128.0, react/react-dom@18.2.0, tailwindcss@3, @babel/* (verified)
node build.js              # -> dist/index.html (single-file game, ~300 KB) + dist/test.html (offline variant using node_modules)
node precompute.js 100     # regenerates levels.json (100 solved levels); argument = number of levels
python gen_images.py       # regenerates images.json, images/*.png and the two sheet_*.png (needs Pillow)
```

- There is **no test runner and no linter**. `npm test` is the placeholder that exits 1. Verification is `node precompute.js N`: it replays every generated solution and prints `bad <count>` (must be `0`) plus `UNSOLVED <level>` lines for failures. It always starts at level 1, so there is no single-level run; use a small N (e.g. `node precompute.js 12`) for a quick check.
- To play, open `dist/index.html` in a browser. It loads React, Three.js and Tailwind from CDNs, plus Google Fonts, so it needs network access.

## Build pipeline

`build.js` is the only bundler. It does not use modules:

- `tpl.html` has placeholders (`REACT`, `REACTDOM`, `THREE`, `/*TAILWIND*/`, `/*APP*/`) that `build.js` fills in.
- `images.json` and `levels.json` are inlined as globals `IMAGES` and `LEVELS`.
- `src/logic.js`, `src/bitmaps.js`, `src/pipeline.js` and `src/scene.js` are concatenated as plain scripts, so they share one global scope. Adding an `import`/`require` to a browser file breaks the build. Only `logic.js` and `bitmaps.js` have a `module.exports` guard, which is what lets `precompute.js` `require` them.
- `src/app.jsx` is transpiled by Babel (classic runtime) and appended last. Tailwind only scans `src/app.jsx`, so Tailwind classes used elsewhere are not generated.
- `build.js` writes `tw.config.js` and `tw.css` into the project root as side effects. They are not in `.gitignore`; do not commit them.

## Architecture (big picture)

**Data flow:** `gen_images.py` → `images.json` (32×32 indexed sprites) → `precompute.js` (uses `logic.js` + `bitmaps.js`) → `levels.json` (solved levels) → inlined into `dist/index.html` → `app.jsx` plays them.

**Level generation (`src/logic.js`)**
- `difficultyFor(level)` sets grid size (grows to a cap of 20), palette size `C`, and a tier. Every 5th level is `hard` (`pos===3`) or `super` (`pos===4`); the rest are `std`.
- Generation runs in reverse. `peel` simulates removing cubes from a solved grid and records the order as colour packets. `deal` spreads packets over 4 columns. `addLinks` creates linked groups (`g` ids) that must be taken together. `generate` retries with self-correction until `verifyLevelSolvability` (a memoised DFS solver with a node budget) confirms the level is solvable.
- `levels.json` stores the solver's solution as the move sequence `s` (column indices joined by `,`). The game uses it to auto-play.

**Game model (`src/logic.js`)** is pure and has no rendering dependency. State is a flat `Int8Array` grid (`-1` = empty), 4 block stacks with a pointer per column, and a dock with `maxSlots` (4). A move takes the front block(s) of one or more columns into the dock. Linked blocks must all be at the front. `applyMove` calls `settle`, which removes exposed cubes of the docked colours in rounds (`computeExposed` is a flood fill from the tray margins). Boosters (`cutLinks`, `magnet`, `shuffle`) also live here.

**Image → grid (`src/bitmaps.js`, `src/pipeline.js`)**: the sprite's bounding box is fit to the grid, cells use majority sampling, and the palette is capped at `C` by merging the nearest colours. `pipeline.js` handles user uploads and OpenAI image generation (`gpt-image-1`) on a canvas. At runtime, library mode uses the precomputed level when it exists and only falls back to generating one otherwise.

**Rendering (`src/scene.js`)**: `VoxelScene` wraps Three.js. The React app calls `enqueue(rounds)` with the output of `settle`, and the scene animates ants along perimeter routes into the tray. `speed` (1× or 2×) scales the animation clock. `onChange` calls back into React.

**UI and economy (`src/app.jsx`)**: a single `ColonyVoxelGame` component holds the state. Persistence goes through the `store` wrapper over `localStorage` under `cvj_*` keys. Lives regenerate every 4 min, with coins, daily rewards and four boosters. A `buildLevel` effect loads each level. `doMove` applies the logic move and then enqueues the scene animation. Auto-play uses `pathRef` and stays valid only until the player makes a manual move.

## Gotchas

- Changing `logic.js` (difficulty, generator, solver) or `images.json` makes `levels.json` stale. Rerun `node precompute.js 100` and check that `bad` is `0`.
- Level-to-image mapping `IMAGES[((level - 1) * 37) % IMAGES.length]` is duplicated in `app.jsx` and `precompute.js`. Keep both in sync. The seed `level * 7919 + 13` is also shared.
- UI copy is in Brazilian Portuguese (`pt-BR`) and the README is in Portuguese. Keep new player-facing strings in pt-BR.
- Image mode (OpenAI key) only works outside Claude Artifacts. The app's own text says the Artifacts CSP blocks the request and falls back to the library.
