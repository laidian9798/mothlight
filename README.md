# MOTHLIGHT · 趋光

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/laidian9798/mothlight/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/laidian9798/mothlight/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

A brass moth-plane — moth wings with eye spots, feathery antennae, a lit
lantern on its prow and three glowing gauges — flies a country lane at
night toward the moon pinned on the horizon. Five street lamps bloom into
halos along the way; a moth being a moth, each lamp's light tugs at your
wings as you near it. Bats patrol the lane, spiders wait in their webs,
and the moonlight runway waits at the end. A flight takes about a minute.

## How to play

- You always fly forward, chase view, with the lane, fences and hedges
  streaming underneath and the **moon fixed ahead** as your landmark.
- Thread each of the **5 lamp halos** for **+100**. Near a lamp its light
  **pulls you toward the ring's centre** — use it, or fight it. Missed
  halos cost nothing but the points.
- **Bats** (red eyes, flapping sideways), **spider webs** and the lane
  itself each cost one of your **3 lives**. Reach the **moonlight runway**
  to win; every remaining life adds **+50**.
- Diving gains speed, climbing bleeds it. The HUD shows **altitude, speed
  and heading** the whole way, with a compass strip (the moon is due
  north), a course line of lamp dots, and the same three gauges lit on
  the moth's own dashboard, needles live.
- **Controls:** **A / D** or mouse to steer, **W / Space** to climb,
  **S** to dive, **Enter** / click to take off, **R** to fly again after
  landing or going down, **M** to mute the little synth (halo chimes,
  thuds, a landing arpeggio).

## Run it

Open `game/index.html` in a desktop browser — one self-contained file,
canvas pseudo-3D, no network, no external assets, system fonts. Or serve it:

```sh
node serve.ts          # http://localhost:8080
```

Deterministic screenshot states: `?shot=1` takeoff, `?shot=2` lamp halo
+100, `?shot=3` bat, one life left, `?shot=4` moon reached.
`?selftest=1` runs logic checks (projection, halo scoring, bat collision,
the win, a full-course autopilot) and writes the results into the page
title.

## Entry plumbing

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with the
vendored make.fun library in `vendor/makefun-game.ts` (copied unchanged
from the official kit):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed — see `LICENSE`.
