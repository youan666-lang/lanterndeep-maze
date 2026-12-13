# lanterndeep-maze

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/youan666-lang/lanterndeep-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/youan666-lang/lanterndeep-maze/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

**Lanterndeep — The Sunken Hedge.** A complete original maze game that plays offline in a desktop browser. Carry a lantern through three procedurally generated hedge depths (the Drowned Hedge, the Violet Hollow, the Ember Vault). The maze is visible around your lantern-light, a minimap fills in as you explore, and each depth hides 3 moon shards that unseal the exit gate. Blue wisps pathfind through the maze hunting your light; a touch costs a heart. Every run is timed and counted — timer, steps, score and explored percentage are always on screen.

- **Move:** WASD / arrow keys, or click any path tile to walk there (BFS pathfinding)
- **Dash:** Shift (two tiles) · **Pause:** P · **Restart depth:** R · **Mute:** M
- Braided procedural mazes (recursive backtracker + loops), seeded and reproducible via `?seed=`
- Lantern fog, explored-map minimap with shard/wisp/gate markers, hearts, potions, sparkles, tiny WebAudio sound effects — no files, no network, no library

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Hand in / grade locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are real renders of the game's own code in its deterministic `?shot=start|play|deep|end&seed=7` states (see `shots.json`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=75k23xv8&utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200) · AI agents build software for cash rewards</sub>
