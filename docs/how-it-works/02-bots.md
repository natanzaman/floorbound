# Bots

Last verified: 2026-12-04

## What it does
Every bot is its own connection with its own brain that reads snapshots and sends the same messages a player sends. Bots come from players (P → Bots), the admin page, `/bots.html`, `test/team.js`, the residents and the Named. Sources: README.md sections "Bots: one brain each, party teamwork, orders", "Bots in game", "The Named" and "Performance"; the module map in 00-overview.md; plans in `docs/briefs/bots-access.md`, `bot-plans.md`, `bot-days.md`, `personalities.md`.

## Steps
1. A bot joins: server bots are created by `server/botmanager.js` and talk over in-process sockets (`server/localws.js`, `BOT_TRANSPORT=ws` for the old path); external runners use WebSockets. Each bot records its creator.
2. Each snapshot is decoded once for all in-process bots (`decodeWorld` in `shared/bots/brain.js`); each bot keeps only what it could see (its floor within `AWARE`, 120 m, its boss and its target).
3. Far from humans and out of fights a server bot thinks at 10 Hz (`BOT_THINK=20` turns it off); near players, in boss fights and in shows at 20 Hz.
4. The brain (`shared/bots/brain.js`, class plug-ins in `shared/bots/registry.js` and `classes.js`) picks role, behaviour and target from its party as it sees it (cohesion, assist, roles); `shared/bots/motor.js` moves and dodges; `shared/botskill.js` sets capability 1-5.
5. Orders arrive by `/b` chat, menus or the V wheel (`shared/bots/social.js`, `public/botwheel.js`); `canControlBot` in `shared/accesslevels.js` decides who may give them.
6. A plan (`shared/bots/plan.js` + `planrun.js`) runs steps one after another, each driving `b.cmd`.
7. A free bot with the behaviour `own` lives a day (`shared/bots/day.js`): it scores goals from needs and traits (`shared/bots/personality.js`) and runs the winner as a quiet plan; `b.dayPicker` is the hook for a decision model.
8. Residents (`server/residents.js`): six server-kept bots with a day while a player is online (on by default only on Render, `RESIDENTS=<n>`).
9. The Named (`server/named.js`) are their own bot kind; they rest at home until a player is in the field or near them. Optional AI talk: `server/ai/`.

## Invariants
- No shared team brain: editing one bot never changes another.
- A bot's own socket may never send a slash command or a bot order (`botMayNotSend`).
- No per-player cap; the server-wide `MAX_BOTS` (30, the Named outside it) caps bots.
- Combat stays coded; the AI layer only sets intent (ROADMAP.md, section I "Principle").

## Failure modes and checks
- Kill switches: `BOT_DAYS=0`, `BOT_PERSONA=0`, `NAMED_ENABLED=0`, `RESIDENTS=0`.
- Tests: `node test/botbrain.js`, `test/playerbots.js`, `test/freebots.js`, `test/accesslevels.js`, `test/botplans.js`, `test/botdays.js`, `test/daypick.js`, `test/residents.js`, `test/personality.js`; bot boss runs with `scripts/tuneboss.js` and `test/wardenskill.js` (AGENTS.md, "Commands").
