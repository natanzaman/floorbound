# Floorbound: what's next (handoff, 2026-11-20)

Superseded (2026-12-04): current state is docs/STATUS.md, open work and owner calls are docs/OPEN_ITEMS.md, local setup and pushing are in AGENTS.md. Text below is unchanged.

Start here, then use `docs/ROADMAP.md` for full specs and owner decisions. Everything in sections A–K is merged and live, except F7. The batch of 2026-11-19 (K1b gamepad + menu navigation, K2 Controls screen + account sync, K3 accessibility, K4 scripted pad tests, J3 boss timing tables + melee openings + `scripts/tuneboss.js`, small items) went out with a hard review (Opus high) and its fixes, plus a check on a real wired pad (SCUF on Mac Chrome, WebUSB). Batch log: `docs/briefs/progress-batch-2026-11-19.md`.

## Batch of 2026-11-20 (merged and pushed)
Plans: `docs/briefs/bots-access.md`, `docs/briefs/waypoint.md`, `docs/briefs/targeting.md`. Each branch had an independent review (Fable) and its fixes before merging.
- **Waypoints:** the waystone crystals are gone; the Floor 1 fountain, the Mirelight campfire and the Windbreak brazier are the warps (glow + "Press <key> to open the waypoint"). Old names stay as aliases. 2026-11-21: the well sleeps until a character unlocks Floor 2, then a short camera shot shows it waking ("A bright light emits from the well."; `public/wellwake.js`, plan `docs/briefs/well-awakens.md`); the story docs and `ep1-first-line.yaml` carry the beat (director verb `wake`, landmark `well`).
- **Targeting (ROADMAP K5):** Settings → Controls → Combat: Nearest / Locked or nearest (default) / Cone 120° / Aimed, Cleave on/off, max targets 1–8. Per-attack field of view and target limits in `shared/targeting.js`; skill messages carry the camera yaw (`look`) for the server's Cone filter. Bots send no prefs and play as before.
- **Bots + access levels:** Bots section in the Players list (invite, kick, Named despawn/respawn, creator allow-list editor), "Join my party" checkbox, free-roaming bots with a creator, no per-player cap (`MAX_BOTS` 30 global), `accounts.access_level` 1–5 (admins 5) with the admin-page picker, rules in `shared/accesslevels.js` (`canControlBot`). Allow lists hold saved character ids only. `INVITE_NEEDS_TIER = false` in `shared/named.js`.

## Combat quick wins, phase 1 (2026-11-22, branch `feat/combat`, plan `docs/briefs/combat-quickwins.md`)
- **Breakable boss parts** (`shared/bossparts.js`): Warden horns (front; broken: no Horn Sweep, slower horn charge),
  Sovereign trident hand (its right; slower trident, one geyser fewer), Colossus knees (sides / back; both: it kneels
  6 s taking +25%, once a fight). Melee hits count x1.5 toward a part, ranged x0.5. Each break: a callout and a bonus
  loot roll for everyone fighting. Pips under the boss bar. Melee bots at skill 4-5 work the parts. Off in director shows.
- **Role enemies** (`shared/mobroles.js`, existing models re-tinted): Ironhide Boar (F1, plated until Broken), Mire
  Bulwark (F2, front shield; a Break drops it 6 s), Mire Hexer (F2, channels a heal; interrupt = stunned), Gale Harrier
  (F3, melee can't touch it while it hovers; jump, swoop or range).
- **Two weapons:** a 2nd weapon slot (Bag → 2nd), swap with X / pad LB+Down (1 s apart, not mid-skill; a chain step).
  Bots don't swap yet.
- **Clutch:** Last Stand (a lethal hit within 10 s of a perfect dodge or parry: 1 HP, 1.5 s untouchable, once a
  fight); a 0.8 s slow-motion beat for the fight when a Team Burst or the Last Attack kills a floor boss.
- Bot runs (6 bots, skill 5, 3 each, `scripts/tuneboss.js`), main → this batch: Warden 110 s → 88 s with the horns, so its
  health went up x1.22 (`hpBase` 2880 → 3500, `hpPer` 816 → 995 in `shared/data.js`) → 119 s; Sovereign 171 s → 160 s
  (-6%); Colossus 131 s → 130 s. All 3/3 kills.
- **Owner calls:** part sizes (8% / 8% / 6% of the boss's health), the Horn Sweep fully off vs a short sweep, whether
  bots should swap weapons.

## Combos 2.0 and the visuals pass (2026-11-22, branch `claude/project-thread-2sti63`, plan `docs/briefs/combos-visuals.md`)
- Skill chains (x2-x4, named links), self-combos, a setup for every class (Cross Cut, Aftershock, Verdict, Downbeat;
  every pair of classes has a combo), bots that open setups and call them out, the **Set me up** order, class-flavoured
  Team Bursts (7 traits, 28 named finishers). Visuals by a Fable agent: weapon trails, pooled sparks, bloom on
  Medium/High, 3D skill effects, attack accents, camera kick. Fable review: 8 issues, all fixed.
- Bosses +20% health (Warden) / +35% (Sovereign, Colossus) so fights stay as long (owner's pick). Bot runs, 6 bots,
  skill 5, `scripts/tuneboss.js` 3 runs each, main → this batch: Warden 99 → 96 s, Sovereign 151 → 158 s, Colossus 137 → 150 s.
- 2026-11-22 fix: Rush, Whirl and other instant skills now count as chain steps on real presses (the press time was
  recorded after the skill had already hit). Bot runs after: Warden 94 s, Sovereign 161 s, Colossus 139 s (3/3 each).
  Filmed clips of every combo kind: `/mnt/project-files/combos/` (how: LOCKSTEP server + Playwright fake clock).
- Not measured: frame cost on a real GPU (headless software rendering: Medium/High frames +9-12%, draw calls +2%).
  Worth a look on the Mac: trails on the 2H axe and spear, the attack accents, bloom.

## Duels (2026-11-22, branch `claude/project-thread-yae5hc`, plan `docs/briefs/duels.md`)
- Solo or party vs party duels with players, bots and the Named: Players → Duel or `/duel <name>`. Rules First Strike,
  Half Health (default), Last Stand; nobody dies, health back after; ring, clock, `/yield`. Hard mode pushed off.
- **Owner calls waiting:** the default rule (Half Health was a guess), `DUEL.pvp` 0.25, the 2 / 3 min clock, whether
  knockback and stuns should move players in duels (not in v1), a duel ladder.

## Guilds (2026-11-22, branch `feat/guilds`, plan `docs/briefs/guilds.md`)
- Found a guild (Players → Guild or the Guild Registrar in town, 300 gold), ranks Leader / Officer / Member, invites
  (players get a card; bots and the Named accept by themselves), `/g` chat, `[TAG]` on nameplates, the Players list and
  the Hall, a shared bank and a 20-slot vault (atomic with your bag, one transaction), 3 weekly guild quests (bots count
  a quarter), guild levels 1-10 with perks, admin list + disband. Tables `guilds`, `guild_members`.
- **Owner calls waiting:** the fee (300), the quest list and rewards, the perks, whether the Registrar should be the only
  place to found one, whether bots may hold Officer rank (they can now; they do nothing with it).
- Not built: the guild hall plot (`guilds.plot`, Phase 5 floor towns).

## Life classes (2026-11-22, branch `feat/life`, plan `docs/briefs/life-classes.md`)
- Life skills 1-10 beside the combat class: Herbalist, Miner, Fisher, Farmer, Cook, Alchemist, plus Smith (levels from
  Smith actions). Learn free at the Life Hall in town. Gathering spots on Floors 1-3 (+6 rare ones in the labyrinths),
  spots refill per player (nobody can take yours), fishing has a strike-on-the-bite window. A 6-tile garden plot per
  character (real-time crops, across restarts; your bots near it or on `/b tend` speed it up 25%). Cooking fire (meals:
  one fight buff at a time), alchemy bench (the existing potions / tonics / draughts), ore recipes at the Smith.
  `characters.life` JSONB. Tests: `test/life.js` (DB part restarts a real server), `test/life.py`.
- **Owner calls waiting:** growth times (20 min to 6 h), meal strength (+6% damage, +12% posture, 0.4%/s regen), whether
  the Life Hall moves under the Academy, Smith-level perks (none yet), bots / the Named gathering (not built).

## The Academy (2026-11-22, branch `feat/academy`, brief `docs/briefs/academy.md`)
- New characters start as **Initiates** with a weapon (sword, spear, bow, staff, wand): the base class at x0.85, plain
  skill names, no level-3 skill, talents locked (points bank). The Academy (west of the square) runs class trials from
  level 5 in a walled yard (full kit on loan), graduation, paid class changes (mastery and talents kept per class),
  six drills with one-time rewards, ranks (Novice to Master) on nameplates, the Players list and the Hall, the Named as
  hall heads, and two bot classmates per Initiate who graduate with you. Old characters (path null) are unchanged.
- **Owner calls waiting:** every tuning number is a first guess (trial medal marks, training enemy health, x0.85 power,
  the change fee 100 + 20/level, drill rewards, rank thresholds). Initiates can't Break (the Break skill is the level-3
  skill) until they graduate: fine for levels 1-5, but say if Initiates should keep it.
- Known small things: a classmate's join line names its base class ("Tamsy the Swordsman entered the tower") because
  bots join before the Academy makes them Initiates. Bots following you wait at the Academy's door during a trial.
- Review fixes (same branch): Academy weapons (`it.ac`: the starter and every weapon a switch hands out) are worth
  nothing and can't be sold, salvaged, dropped or worked by the Smith, and go back when swapped out; a full bag refuses
  a switch or graduation instead of selling; 5 s between weapon changes, 4 s between head lines; ids are own-key only;
  admin edits wait until a trial ends; Guardian wolves never fall; the Lancer trial counts tip thrusts only.

## Floor towns and Stewards (2026-11-22, branch `feat/towns`, brief `docs/briefs/towns.md`)
- Each floor's town (Town of Beginnings, Mirelight Camp, Windbreak Camp) grows Camp → Village → Town → City from play
  on that floor (bots and the Named at a quarter) plus a slow trickle. A town board (F) per town: join as your home
  (free, 7 days between moves; 5% off and a vote), give gold and materials to the current project (bounty board, better
  stock, camp traders, irrigation, gate waystone, guild plot hook, market square), daily bounties, the election.
- Raids every 2.5-4 real days while a human is on the floor: warning, 3 telegraphed waves at the ward; win = town XP,
  lose = some XP (never more than a stage, never below Camp). Free bots and the Named hold the ward. Off in director shows.
- Stewards every 7 days: Floor 1 by vote, Floor 2 by contribution, Floor 3 by a duel tournament. Bot and Named
  candidates (platforms by the AI mind when on and in budget, else data lines); bots and the Named vote by rules.
  Steward powers: next project, tax -5%..+10% (to the treasury), a pinned message. Admin page: Towns card.
  `towns` table + `characters.town`. Tests: `test/towns.js` (DB part restarts a real server), browser shot in
  `docs/briefs/towns-shots/`.
- **Owner calls waiting:** every number is a first guess (stage XP, XP per deed, project costs, raid size and
  interval, tax limits, discounts, vote weights). Guild plots are a hook only (guilds have no way to claim a plot yet). Raids use existing mobs.

## Subclasses (2026-11-22, branch `feat/subclass`, brief `docs/briefs/subclasses.md`)
- Academy phase 3: graduates specialise at **level 15** in one of two subclasses per class (14 in all, Academy panel →
  Specialise). Each adds two talent nodes to one branch and a **signature skill in slot 5** (new rebindable control
  `skill4`: G, pad LB+RT; a gold HUD button). First pick free, a change costs 200 + 20/level. Premade bots pick by role
  and use slot 5 (`shared/bots/subclass.js`); the Named have their own. Admin editor: Subclass select.
- The owner's other Phase 3 request is in too: see the brief's last part (deliberately not described here).
- Balance (`scripts/tuneboss.js`, 6 bots at level 18+, skill 5, 3 runs each, before → after): Sovereign 153 → 147 s,
  Colossus 145 → 149 s (both within 5%, all kills); no skill needed tuning. Bots in the field use their signature skills.
- **Owner calls waiting:** every number is a first guess (the 14 cooldowns and strengths, the fee, the brief's 80%).
  Signature skills have no mastery or evolutions, and nothing else shortens their cooldown (chains, the Team Burst,
  Zeal, Encore, the Dual Blades switch cut and the Flow keystone all skip slot 5): only their own talents do.

## Owner calls from the 2026-11-20 batch: decided 2026-11-21 (`feat/tweaks`, brief `docs/briefs/tweaks-2026-11-21.md`)
- **Several of the Named per party: yes.** Any of the five can join one party, up to the normal 6 (open invites count);
  each is still one of a kind. Despawn / respawn rejoins a party that has other Named in it (room permitting).
- **Weapon field of view: done as recommended** (`mods.fov` in `shared/styles.js`): Mace & Shield and Halberd x1.15,
  Warhammer x1.2; Dual Blades and Twin Daggers x0.85, Twin Axes and Rapier x0.9; everything else 1. Values and reasoning:
  `docs/briefs/targeting.md`.
- **Unchanged (kept as is):** target limits (basic swings 4, finishers 6, Berserker Cleave 8, thrusts 3); bots keep the
  old behaviour (no limits); the Ranger crosshair pick in Locked or nearest; Aimed mode's lock still turns the camera
  (light aim assist); Cleave doesn't cover spins, slams or chords; no per-player cap on free bots.

## Owner calls waiting (nothing is blocked on them)
- **Boss rebalance, 2026-11-21 (`claude/project-thread-7n6amu`, owner rule: only if harder and cleaner):** the Horn Sweep now also ends a weighted combo in Warden phases 2 and 3 (slam or charge, then the Sweep): ~2.5 → ~3.7 per fight, Warden 95 s / 0 deaths → 120 s / 1 death (6 bots, skill 5). Colossus fight HP x0.80 (6400 / 5050). Riptide: bots hugging the Sovereign rolled too early (the boss blocks the roll, the band outlasts the i-frames), so the second wall hit them; bots now roll later there (`shared/bots/motor.js` waveDodge): wave hits 22 → 12 per fight, deaths 10 → 5. The boss itself is unchanged.
- **Melee share on bosses:** still open. A bigger `OPENING.dmg` was not done: it shortens fights (easier). Bots using openings more is the remaining option (bot-only).
- **Eye checks:** the colour-blind telegraph palettes; UI-scale caps for the Hall, Smith and skill-point windows; the opening glow and callout.
- **Controller:** the controller picture on the Controls screen is mouse-only; Smith, Hall and Players stay mouse-only.

## Small follow-ups (done 2026-11-21)
- Flaky browser tests: on slow runs the test player was bitten down by wolves mid-check, so `keys.mjs`, `padsmoke.mjs` and `padtest.mjs` sections 1-3 now send `{ type: 'test', ward: 1 }` (TEST_HOOKS: nothing hurts you). A pad press is held for exactly k polled frames inside the page (no d-pad repeat overshoot), joining by pad walks to the class card by where it is (`P.seek`), the V tap is retried when a long frame makes it look like a hold, and the jump and "frames kept polling" checks no longer assume a frame rate. With 6 runs at once: keys 6/6 (3/6 before), padsmoke 3/3, padtest sections 1-3 3/3 (0/3 before). Section 4 (the Warden fight) now times each jump from this box's measured press-to-echo delay (it was landing about a second late here); `filmsubs.mjs` takes `PLAYWRIGHT` like the other browser tests and warms its two voice files first (a slow box decoded the first one past the 1.2 s cutoff).
- Controls sync: newest change wins. Each change carries when it was made on the server's clock (`accounts.settings_at`); an older one that arrives late gets 409 and takes the newer copy.
- Forced boss swings (the Floor 3 hammerfall, staging's trident) use the fight table through `forceSwing` (server/openings.js): the cd with rage, the wind-up and the swing mark.
- `test/bots.js` retired.

## Still open from earlier
- **F7** film work (Episode 1 tuning, Episode 2/3 cue sheets). Paused by the owner.
- Skipped for now: achievements, the weekly board and cosmetics.

## Running locally on the Mac (`~/floorbound`)
- `npm install`, then `npm start` (anonymous mode, no DB) and open http://localhost:3000.
- **DB tests:**
  1. `brew install postgresql@17 && brew services start postgresql@17`
  2. `createdb fb_x`
  3. set `DATABASE_URL=postgresql://localhost/fb_x`

  Production is Neon: never point tests at it.
- **Browser tests:** Python Playwright (`pip install playwright && playwright install chromium`). The Node Playwright version for `.mjs` tests is `npm i --no-save playwright`.
- **Avoid these test ports:** 6665–6669 and 6679, which Node's fetch refuses.
- **Pushing:** `git push --force-with-lease --force-if-includes origin HEAD:main`, which auto-deploys to Render (a free plan that the owner wants to stay on). On this Mac git has no GitHub login in the keychain: add `-c credential.helper= -c credential.helper='!gh auth git-credential'` (gh is signed in). The global pre-push hook refuses a merge on main's first-parent line whose merged branch doesn't contain its first parent: when an integration branch holds its own merges, merge it with `--no-ff` onto a detached `origin/main` and push that (as e2fb80c did).
- **Live site check:** the Render connector needs Natan to pick a workspace first; ask him.
