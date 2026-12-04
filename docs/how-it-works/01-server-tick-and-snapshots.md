# Server tick, snapshots and client prediction

Last verified: 2026-12-04

## What it does
One Node process owns the world. It steps the game 20 times a second and sends each browser a snapshot of what is near it; the client predicts its own player and draws everyone else a little in the past so motion stays smooth. Sources: README.md sections "Project layout", "Performance" and "Testing"; docs/ROADMAP.md "Known issues and backlog".

## Steps
1. `server/index.js` serves the static files (`server/static.js`) and the WebSocket server, and runs the tick at 20 Hz.
2. Each tick `server/game.js` (`Game`, with the feature modules mixed into `Game.prototype`) applies the players' and bots' messages, runs combat, mob and boss AI, XP and parties. Mob AI runs only on active floors (`Game.activeFloors`): a floor with a human on it, a server bot out of the safe zones, a boss mid-fight or a director show.
3. Events of the tick go into `this.events` and travel with the snapshot.
4. `Game.viewFor` (`VIEW` in `server/game.js`) builds each browser's view: players and mobs on its floor within 150 m (kept until 180 m), its party and duel, its floor's boss and rare, a once-a-second `pl` list of everyone online, everything during a director show.
5. The snapshot carries `st`, a wall clock stamped at tick time, so a server stall leaves a gap instead of stutter.
6. The client (`public/main.js`) applies the snapshot: its own player is predicted locally (the shared air step and movement rules; the server checks movement, `test/aircontrol.js`) and corrected by the server; other entities play out about 100 ms behind with an adaptive buffer (`shared/netsmooth.js`), which resyncs if every snapshot for a second arrives over 2 ticks late.
7. Server bots get the same snapshot as an object through in-process sockets (`server/localws.js`); see 02-bots.md.

## Files
`server/index.js`, `server/game.js`, `server/static.js`, `server/localws.js`, `shared/netsmooth.js`, `public/main.js`, `shared/data.js` (tuning).

## Invariants
- The server is authoritative; the client only predicts its own movement and the server corrects it.
- A browser never gets mobs from another floor.
- The game clock steps at most 0.2 s a tick; `st` is wall time.

## Failure modes and checks
- Bad network: test with `?netsim=120,60,2`; `?interp=0` puts back the old smoothing (README.md, "Testing").
- CPU: `/status` shows tick p50/p95/max, CPU, bytes per second and who is online; `node scripts/perfbench.js` measures it (README.md, "Performance"). Render's free plan has 0.15 vCPU.
- Tests: `node test/netsmooth.js`, `node test/quality.js`, `node test/aircontrol.js`, `node test/collision.js`.
