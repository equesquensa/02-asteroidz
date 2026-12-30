# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

An Asteroids arcade clone on a plain HTML5 canvas: `index.html` loads a single script, `game.js`. There are no dependencies, bundler or `package.json`. The README, code comments and in-game text are in Spanish; keep new ones in Spanish.

## Commands

Run by opening `index.html` in a browser, or serve it at `http://localhost:3000`:

```bash
npx serve .
```

There is no build, lint or test setup. `node --check game.js` checks syntax only; verify behavior changes by playing in the browser.

## Architecture

`game.js` is a classic script (not a module), organized top to bottom: input, utils, entity classes (`Bullet`, `Asteroid`, `Ship`, `Particle`), game state, `update`, `draw`, and the `requestAnimationFrame` loop.

- **State** lives in module-level variables (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state`, `deadTimer`). `initGame()` resets all of it except `deadTimer`.
- **State machine**: `state` is `'playing'`, `'dead'` (2 s respawn delay) or `'gameover'`. `update(dt)` returns early for the last two, so each decides for itself which entities keep moving. A new entity type must be added to those branches, to the main update path, to `draw()`, and to the resets in `initGame()` / `nextLevel()`.
- **Entities** implement `update(dt)` and `draw()`. Removal is by setting `dead = true` and filtering the arrays afterwards; asteroid fragments are collected in `newAsteroids` and appended after the collision loop.
- **Asteroid tuning** is in the `RADII`, `SPEEDS` and `POINTS` arrays, indexed by size 1–3 (index 0 is unused).
- **Input**: `keys` holds held keys (rotation, thrust); `pressed(code)` consumes a one-shot press (shooting, restart). A press that no branch consumes stays pending, e.g. Space during `'dead'` fires on respawn.

## Things to watch

- The playfield is a fixed 800×600 (`W`, `H`), duplicated in the canvas attributes in `index.html`.
- Positions wrap with `wrap()`, but collision (`dist`) and drawing do not account for wrapping, so objects straddling an edge neither render nor collide on the opposite side.
- Movement is scaled by `dt` (seconds, capped at 0.05), except ship `DRAG`, which is applied per frame and so depends on refresh rate.
- The only power-up is triple shot (`PowerUp`, `tripleTimer`), dropped exactly once per level (`dropCountdown`, set in `spawnAsteroids`). The "shooting star" asteroid type the README mentions does not exist in `game.js`.
