# The Clockwork Conservatory — Spot the Difference

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/indralingga/clockwork-conservatory-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/indralingga/clockwork-conservatory-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

An original spot-the-difference game built for the
[make.fun spot-the-difference bounty](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400).
Two near-identical pictures stand side by side; the right-hand one quietly
changes a handful of details. Find them all.

## The three scenes

1. **Glasshouse Dawn** — 8 differences among the arches, fountain and flowers.
2. **Observatory Dusk** — 9 differences under a comet, a ringed planet and a brass telescope.
3. **Moonlit Aviary** — 10 differences around the parrot, the nest and the lily pond.

Every scene is drawn procedurally with canvas paths — no images, no
libraries, no network requests. Sounds are synthesized with WebAudio.

## How to play

- Click a difference in either picture (or move the reticle with the arrow
  keys, `Tab` to switch pictures, `Enter` to mark).
- Found differences are ringed in gold in both pictures; the counter shows
  how many remain.
- Quick finds build a combo multiplier (up to ×8). A wrong click costs
  5 seconds and resets the combo.
- `H` spends one of 3 hints — a firefly circles a remaining change.
- `1`/`2`/`3` jump between levels, `R` restarts, `M` mutes.
- Finish a level for a star rating and a time bonus.

## Run it

```sh
node serve.ts   # then open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser — it plays offline
from its own files.

## Hand-in

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to `/output` and writes `dossier.json` with the kit's
vendored `vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed — see `LICENSE`.
