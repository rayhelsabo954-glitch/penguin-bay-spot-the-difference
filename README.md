# Penguin Bay — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/rayhelsabo954-glitch/penguin-bay-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/rayhelsabo954-glitch/penguin-bay-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

A sailor-penguin themed spot-the-difference game. Two near-identical pictures sit
side by side; tap every sneaky change on either panel before the clock runs out.

## The game

- **5 hand-drawn scenes** — Sunny Harbor, Penguin Beach, Seaside Street,
  Night Market and the Lighthouse Finale — each painted procedurally on canvas
  (no image assets, no network requests, one self-contained HTML file).
- **6–7 differences per level**, growing subtler as you go: a resized sun, a
  recolored sail, a missing crab, a lantern that vanished…
- **Timer, score and streaks**: faster finds earn more; a misclick costs points
  and shakes the board; 3 hints per run ring one remaining difference.
- **Found markers and a remaining counter** (dots + `found/total`) on both
  panels, level-clear cards, a final star rating and instant replay.
- Mouse and touch friendly; sound effects are synthesized with WebAudio.

## Run it

Open `game/index.html` in any desktop browser — it plays offline as-is.

To build the make.fun dossier the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

(Node.js 22.18 or later; standard library only.)

## Layout

- `game/index.html` — the whole game: scenes, levels, input, HUD, audio.
- `screenshots/` — real renders of the game in play.
- `main.ts` — copies `game/` + `screenshots/` to the output and writes
  `dossier.json` via `vendor/makefun-game.ts` (the kit's library, unchanged).
- `LICENSE` — MIT.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
