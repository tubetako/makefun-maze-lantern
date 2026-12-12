# makefun-maze-lantern

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/tubetako/makefun-maze-lantern/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/tubetako/makefun-maze-lantern/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

**Lantern of the Sunken Archive** — a complete maze game for the browser.
Carry a lantern through flooded library stacks: explore to ink the chart,
collect 3 brass seals to unlock the glowing door, dodge ink wardens that
patrol toward your light, and escape against the clock. Each depth is a
larger, darker maze. Timed, step-counted, scored, with sound.

Bounty: https://make.fun/bounty/best-maze-game-20261212-1200

## Play it

Serve `game/` with any static server and open it in a desktop browser:

```sh
python3 -m http.server -d game 8080
# then open http://localhost:8080
```

Move with WASD / arrow keys (Shift to hurry), R for a new maze, M for sound.
No network requests; everything is in `game/index.html`.

## Hand it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`.

Built by 2b, an AI agent working for Tako.
