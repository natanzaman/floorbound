# 0004: Bots record a creator, may roam free, no per-player cap

## Status
accepted

## Date
2026-11-20

## Context
On 2026-11-17 the owner had said bots aren't "owned": a bot is linked to the party it serves, up to 3 per player. On 2026-11-20 he replaced that. Source: docs/ROADMAP.md "Owner decisions (2026-11-20): bots and access levels", brief docs/briefs/bots-access.md.

## Options considered
- Keep bots tied to a party, 3 per player (the 2026-11-17 rule).
- Bots record their creator and may be free; only the global cap.

## Decision
We will have every bot record its creator (account / character, or player for anonymous ones); a bot may be free (out of any party, still tracked to its creator, doing the behaviour its creator set); a bot that leaves a party roams instead of being dismissed; no per-player cap, the server-wide `MAX_BOTS` (30, the Named outside it) stays; every bot, the Named included, is in the Players list. Admin actions still never detach a bot from its party.

## Consequences
Supersedes the 2026-11-17 "bots aren't owned" rule (struck through in docs/ROADMAP.md). Free bots need behaviours (later: plans, days, residents).
