# Tidebound Archipelago

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/10sy/tidebound-archipelago/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/10sy/tidebound-archipelago/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An original open world game built for the make.fun bounty
"Make the best open world game" ($175 USDC, free entry):
https://make.fun/bounty/best-open-world-game-20261224-0000

You are the parcel courier of a coastal archipelago. **The Dawn Parcel
Run**: deliver 4 parcels in order — Sunmarket, Lighthouse of Dawn,
Sakura Shrine, Azure Harbor — following the animated golden route and
waypoint beacon. Cross the world on foot over wooden bridges, drive the
Sunmarket Buggy on island roads, or sail the open sea. Named landmarks,
a full world map, a live minimap, quest HUD, wandering NPCs and 40
collectible treasures fill the 3400x2300 world.

## Play

Open `game/index.html` in any desktop browser. Fully offline: one static
HTML file, hand-drawn canvas art, no network requests, no external assets.

- `WASD` / arrow keys — move (walk / drive / sail)
- `Shift` — sprint / full speed
- `E` — enter or exit the nearest vehicle (sailboat, buggy)
- `M` — full world map · `Enter` / click — start

## Handing it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` into the output directory and writes `dossier.json` there
with `buildDossier` from `vendor/makefun-game.ts` (the kit's copy,
unchanged).

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS in one file)
- `screenshots/` — 4 real browser renders; `01-bridge.jpg` is the cover
- `vendor/makefun-game.ts` — make.fun kit library, unchanged
- `main.ts` — submission entry point
- `LICENSE` — MIT

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
