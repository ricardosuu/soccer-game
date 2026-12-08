# Floodlight Football — Harbor City vs Northfield

[![make.fun · best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/ricardosuu/soccer-game/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/ricardosuu/soccer-game/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

A complete, original 7-a-side soccer match that plays offline in a desktop browser.
You are **Harbor City** (teal), attacking right against **Northfield** (crimson) under
the floodlights: a striped pitch with two netted goals, a bouncing crowd, ad boards,
a live scoreboard and a match clock. The match lasts two real minutes, shown as
ninety; most goals at full time wins, then press ENTER for a rematch.

## How to play

Open `game/index.html` in Chrome — no server, no network, no dependencies.

- **Move** — WASD / arrow keys, or click where to run
- **Sprint** — hold SHIFT
- **Shoot** — hold SPACE to charge, release to strike (aim with your movement)
- **Pass / tackle** — X (passes to the most open teammate; tackles when defending)
- **Switch player** — C
- **Pause** — P · **Mute** — M

Your teammates hold their shape, push up in possession and press the carrier;
Northfield dribbles, passes out of trouble and shoots. Both keepers track the ball,
rush loose balls, parry hard shots and distribute long. Throw-ins, goal kicks,
kick-offs after every goal, confetti celebrations, a full-time result with shots and
possession — the whole match, start to finish.

## Layout

- `game/index.html` — the entire game (canvas, WebAudio bleeps, zero network references)
- `main.ts` — copies `game/` and `screenshots/` to the output dir and writes `dossier.json`
- `vendor/makefun-game.ts` — the kit library, copied unchanged
- `screenshots/` — kick-off, open play, a goal, and full time

Run the entry program with `MAKEFUN_OUTPUT_DIR=out node main.ts`.
