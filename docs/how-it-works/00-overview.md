# Overview

Last verified: 2026-12-04

## What the system is
Floorbound is a Sword Art Online-inspired co-op 3D browser game: players (Natan and friends, play-testing, not public) are stuck in a 100-floor tower and clear it floor by floor (Floors 1-3 built). One authoritative Node server runs the world at 20 Hz and sends snapshots over WebSockets; the browser client is Three.js ES modules with no build step and predicts its own player. Bots (player-added, admin, residents and the Named) play through the same messages as players. Players' and builders' guide: README.md; specs and owner decisions: docs/ROADMAP.md.

## Map by module
Moved verbatim from the old CLAUDE.md "Stack" section (2026-12-04). The full file list is README.md, section "Project layout"; tuning and test aids are README.md, sections "Tuning bosses", "Performance" and "Testing". Deploy facts live in AGENTS.md ("Rules for this repo") and 03-deploy.md.

- **Server:** Node 20, `ws`, authoritative at 20 Hz (`server/index.js` → `server/game.js`).
  - Feature modules install themselves onto `Game.prototype`: combat, twists, floor2, floor3, arenas, bossteam, rescue, revive, threat, teamplay, chains (skill chains), mvp, poses, looks, openings (J3 combos, after states, melee openings), mastery, talents, styles, classes-a, classes-b, smith, hall, ground, playerbots, life (life classes: `docs/briefs/life-classes.md`), towns (floor towns, raids, Stewards: `docs/briefs/towns.md`), guilds (`docs/briefs/guilds.md`), academy (Initiates, weapons, class trials: `docs/briefs/academy.md`), subclasses (`docs/briefs/subclasses.md`), bossparts, mobroles, weaponswap, clutch (`docs/briefs/combat-quickwins.md`).
  - Boss timings live in tables (`shared/bosstiming.js`, `shared/pace.js`); `scripts/tuneboss.js` runs bot fights for tuning (README → Tuning bosses).
  - The Named (`shared/named.js`, `server/named.js`): NPC heroes (the Hearthward) and the loner Cairn, a separate bot kind (`e.named`), off with `NAMED_ENABLED=0`. Several may join one party (up to 6); each is unique and can be despawned/respawned.
  - Bots and access levels: bots record a creator and can roam free (not in a party); no per-player cap (`MAX_BOTS` global). `accounts.access_level` 1–5 ("access level", never character level; admins count as 5); per-action minimums and `canControlBot` in `shared/accesslevels.js` (creator → access ≥ 3 → allow list of saved character ids → empty list = anyone). Plan: `docs/briefs/bots-access.md`.
  - Targeting and Cleave (`shared/targeting.js`, `server/targeting.js`): four player modes (nearest, locked or nearest, cone, aimed), per-attack field of view and target limits, weapon `mods.fov` in `shared/styles.js`; prefs arrive in a `tprefs` message, skills carry the camera yaw (`look`). Bots send no prefs and keep the old behaviour. Plan: `docs/briefs/targeting.md`.
  - Floor travel: each town's centrepiece is its waypoint (`WAYPOINTS` in `shared/floor2.js`; old waystone names are aliases). Floor 1's well sleeps until the character unlocks Floor 2, then `public/wellwake.js` plays the "well awakens" shot. Plans: `docs/briefs/waypoint.md`, `docs/briefs/well-awakens.md`.
- **Client:** Three.js ES modules with no build step (`public/`).
  - `main.js` wires everything together: HUD, input, prediction, snapshot handling.
  - `world.js`, `floor2world.js` and `floor3world.js` build the scenery.
  - Input: `shared/controls.js` (actions, bindings, rules) → `public/input.js` (keys, mouse, pad; `__fb.input`), `shared/gamepad.js`, `public/focusnav.js` (pad menus), `public/controlsui.js` (Controls screen), `public/controlsync.js` (account copy), `public/keyname.js` (prompts name the active device's key), `public/xboxusb.js` (WebUSB wired pads on Mac).
  - Feature modules mirror the server ones. Visuals pass (`docs/briefs/combos-visuals.md`): `public/vfx.js` (trails, 3D skill effects, camera kick, chain counter), `public/post.js` (bloom + tone mapping, Medium/High), `public/sparks.js`.
- **Shared** (`shared/`): data and tuning, item, talent, style, mastery and twist tables, and the bot code.
  - `shared/bots/`: brain, motor, registry, social, classes, style.
  - `shared/botskill.js`: capability levels 1–5.
  - `shared/bots/plan.js` (menu, parsing, cleaning; no bot code, the client loads it) + `shared/bots/planrun.js` (the runner): plans, a list of steps a bot runs one after another (`/b farm 10 boars then go smith then come`, the AI mind's `plan`, `b.setPlan`); every step drives `b.cmd`. The `lever` step and `leverHelp` (brain.js) work a labyrinth's second lever for the player. A bot's own socket may never send a slash command or a bot order (`botMayNotSend`). Plan: `docs/briefs/bot-plans.md`.
  - `shared/bots/day.js`: bot days. A free bot with the behaviour `own` (the default out of a party) scores goals from its needs and traits and runs the winner as a quiet plan (`plan.day`); `b.day` holds the goal and why; `b.dayPicker` is the hook for a decision model, `b.dayPeers` (set in `server/botmanager.js`) lists the other bots with a day. Company: `inTrouble`/help, the `group` goal and day groups (a party of bots), `askAlong` + `dayChat`, `dayInvite`. `BOT_DAYS=0` = `own` farms the field. Plan: `docs/briefs/bot-days.md`.
  - Residents (`shared/residents.js`, `server/residents.js`, `game.residents`): six server-kept bots with a day while a player is online, nobody's, on by default only on Render (`RESIDENTS=<n>` anywhere, 0 = none).
  - `shared/bots/personality.js` + `shared/bots/idle.js`: personalities (archetype + traits rolled from the name; idle habits); `BOT_PERSONA=0` = neutral, the old behaviour. Plan: `docs/briefs/personalities.md`.
- **Persistence:** Postgres (Neon in production). Characters carry JSONB columns `inv`, `stats`, `mastery`, `talents`, `life`, `town`, `path` (the Academy and subclass) (plus the `guilds`/`guild_members` tables and the server-wide `towns` table). Migrations live in `server/db.js`. Without `DATABASE_URL` the game runs in anonymous mode.
- **Admin:** `/admin.html`, for admin accounts only (account id 2, "Jewsy"). Play stats: `/stats.html`.

## Invariants
- The server is authoritative: clients and bots send intents (moves, skills, orders); the server decides hits, loot and state (README.md, "Project layout": `server/game.js`).
- Data and tuning live in `shared/` tables (data-driven over per-case hardcoding); new skills are a `case` in `Game.useSkill` plus an entry in `CLASSES` (README.md, "Project layout").
- Server feature modules mix into `Game.prototype` and are installed in `server/game.js` (ROADMAP.md, F "Shared contracts").
- Bot orders come only from `/b` chat, the clickable menus or the V wheel; ordinary chat never triggers one; a bot's own socket may never send a slash command or a bot order (docs/decisions/0002-bot-orders-only-via-b.md; `botMayNotSend`).
- Without `DATABASE_URL` the game runs in anonymous mode; production is Neon, tests never point at it (AGENTS.md).
- The subclasses brief's last part stays out of the UI, guide, README, docs/STATUS.md and docs/OPEN_ITEMS.md (ROADMAP.md, owner decisions 2026-11-22; checked by `test/subclasses.js`).

## Feature and process files
- `01-server-tick-and-snapshots.md`: the 20 Hz tick, per-browser snapshots, client prediction and interpolation.
- `02-bots.md`: how a bot thinks and acts: brains, in-process sockets, orders, plans, days, residents.
- `03-deploy.md`: push to main, Render deploy, the shutdown drain and reconnect.
- Feature specs: `docs/briefs/<feature>.md` (one per feature) and docs/ROADMAP.md sections A-K.
