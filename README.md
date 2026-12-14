# EMBERFALL TACTICS

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/DavidTimoteus/emberfall-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/DavidTimoteus/emberfall-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

A turn-based tactics game in one static page. Open `game/index.html` in a desktop browser — fully offline, no network requests, no libraries.

## The battle

Four heroes hold a river crossing against four raiders on a 10×8 grid. Every unit acts in a visible turn order; the panel on the right tracks initiative and hit points for both sides.

- Blue tiles show where the active hero can move; red tiles show who it can strike.
- Forest grants defence, hills extend range, and the river cannot be crossed except at the ford.
- Raiders run their own AI: they advance, focus wounded heroes, and retreat when broken.
- The map ends. Win by defeating every raider; lose if all heroes fall. A battle log narrates each exchange.

## Running the entry

Node 22, standard library only:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the vendored make.fun library.

## Screenshots

1. `1-battle.png` — mid-battle: move range, attack range, turn order, terrain.
2. `2-opening.png` — opening deployment before first contact.
3. `3-endgame.png` — endgame with the last raiders cornered.

MIT license. Original code and art direction, built for the make.fun turn-based tactics round.
