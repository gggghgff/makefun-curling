# Curling Showdown （冰壶大作战）

A complete, single-file curling game built for the make.fun "Make the best
curling game" bounty. You play the red team against a yellow AI opponent on a
top-down sheet with a full house, guard stones, sweeping and proper scoring.

## Play

Open `game/index.html` in any desktop or mobile browser. It is fully
self-contained: no build step, no dependencies, no network requests, works
offline.

## How to play

- **Aim**: press and drag on the ice to set direction and power. A dashed
  predicted path and landing marker show where the stone should stop.
- **Curl**: pick left curl, straight, or right curl before throwing; the
  stone bends along its path.
- **Throw**: press the throw button (or Space). Fine-tune with the power
  slider and arrow keys.
- **Sweep**: while your stone slides, hold on the ice, hold the sweep
  button, or hold `S` to sweep — less friction, a longer and straighter run.
- **Scoring**: each end, both teams throw 8 stones. The team whose stone is
  closest to the button scores one point for every stone closer than the
  opponent's best. Choose 2, 4, 6 or 8 ends; a tie goes to a deciding end.

Rules implemented include the hog-line rule, out-of-bounds removal,
free-guard-zone protection for the first five stones, hammer (last stone)
rotation, elastic stone collisions with spin transfer, and an AI that plays
takeouts, guards and draws with curl compensation. Sound effects are
synthesized with WebAudio and can be muted.

## Repository layout

- `game/index.html` — the whole game (HTML/CSS/JS, zero external assets).
- `main.ts` — make.fun hand-in entry point (Node 22+): copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json`.
- `vendor/makefun-game.ts` — the make.fun kit library, unmodified.
- `screenshots/` — real screenshots of the game.

## Verify the hand-in locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
