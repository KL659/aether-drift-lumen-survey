# Aether Drift — The Lumen Survey

[![Competition](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![Rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/KL659/aether-drift-lumen-survey/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![Reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/KL659/aether-drift-lumen-survey/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)

A 3D space exploration game built with Three.js: pilot a survey ship across
eight procedural planets, land, deploy a rover, mine crystals and chart the
Lumen system. Entry for the make.fun competition "Make the best space
exploration game".

## Play

Open `game/index.html` in a desktop browser, or run the dev server:

```sh
node serve.ts
```

then open http://localhost:8080.

## Layout

- `main.ts` — hand-in program (Node 22, stdlib only); copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json`.
- `vendor/makefun-game.ts` — make.fun kit library, unmodified.
- `game/index.html` — the game, single-file offline HTML (Three.js r149 inlined).
- `screenshots/` — real gameplay captures.
- `transcripts/` — build session logs (uploaded with the make.fun submission).
