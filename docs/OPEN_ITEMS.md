# Open items

The one list of unfinished work. One line each: id, date added, owner, an action, and a link to its source. Delete an item when it is done. Owner `[Natan]` = an owner call; `[agent]` = work an agent can do.

- OI-1 (2026-11-22) [Natan] Combat quick wins: decide boss part sizes (8% / 8% / 6% of the boss's health), the Horn Sweep fully off vs a short sweep, and whether bots should swap weapons (they don't yet) -> docs/archive/NEXT.md "Combat quick wins, phase 1"; docs/briefs/combat-quickwins.md
- OI-3 (2026-11-22) [Natan] Duels: decide the default rule (Half Health was a guess), `DUEL.pvp` 0.25, the 2 / 3 min clock, whether knockback and stuns move players in duels, a duel ladder; hard mode was pushed off -> docs/archive/NEXT.md "Duels"; docs/briefs/duels.md
- OI-4 (2026-11-22) [Natan] Guilds: decide the fee (300), quest list and rewards, perks, whether the Registrar is the only place to found one, whether bots may hold Officer rank -> docs/archive/NEXT.md "Guilds"; docs/briefs/guilds.md
- OI-5 (2026-11-22) [agent] Build the guild hall plot (`guilds.plot`; towns have only a hook, guilds can't claim a plot yet) -> docs/archive/NEXT.md "Guilds" and "Floor towns and Stewards"; docs/briefs/towns.md
- OI-6 (2026-11-22) [Natan] Life classes: decide growth times (20 min to 6 h), meal strength, whether the Life Hall moves under the Academy, Smith-level perks (none yet), whether bots / the Named gather (not built) -> docs/archive/NEXT.md "Life classes"; docs/briefs/life-classes.md
- OI-7 (2026-11-22) [Natan] Academy: confirm the first-guess numbers (trial medal marks, training enemy health, x0.85 power, change fee 100 + 20/level, drill rewards, rank thresholds) and whether Initiates should keep the Break skill -> docs/archive/NEXT.md "The Academy"; docs/briefs/academy.md
- OI-8 (2026-11-22) [agent] Academy small things: a classmate's join line names its base class (bots join before they become Initiates); bots following you wait at the Academy's door during a trial -> docs/archive/NEXT.md "The Academy"
- OI-9 (2026-11-22) [Natan] Floor towns: confirm the first-guess numbers (stage XP, XP per deed, project costs, raid size and interval, tax limits, discounts, vote weights); raids use existing mobs -> docs/archive/NEXT.md "Floor towns and Stewards"; docs/briefs/towns.md
- OI-10 (2026-11-22) [Natan] Subclasses: confirm the 14 cooldowns and strengths, the fee and the brief's 80%; signature skills have no mastery, evolutions or outside cooldown cuts -> docs/archive/NEXT.md "Subclasses"; docs/briefs/subclasses.md
- OI-11 (2026-11-21) [Natan] Confirm the boss rebalance (Horn Sweep combo in Warden phases 2-3, Colossus HP x0.80, bots roll later in the Riptide) under the rule "only if harder and cleaner" -> docs/archive/NEXT.md "Owner calls waiting"
- OI-12 (2026-11-21) [Natan] Melee share on bosses is still open: a bigger `OPENING.dmg` was not done (easier fights); remaining option: bots use openings more (bot-only) -> docs/archive/NEXT.md "Owner calls waiting"; docs/ROADMAP.md "J3"
- OI-13 (2026-11-20) [Natan] Decide whether the Smith, Hall and Players windows get controller navigation (mouse-only now; the Controls picture stays mouse-only by owner decision) -> docs/archive/NEXT.md "Owner calls waiting"; docs/ROADMAP.md "K validation with the owner"
- OI-14 (2026-11-18) [Natan] F7 film work, paused by the owner: tune Episode 1 scene 3 dialogue vs the live Warden, the Eclipse-vs-floor-switch check, Episode 2/3 cue sheets -> docs/ROADMAP.md "F7. Episode 1 dress rehearsal"
- OI-15 (2026-11-18) [agent] Episode 1 sheet fixes found in takes: a wild Dire Wolf at the raid gate in s2; a retake from s3 shows the HUD (clean/letterbox are set in s1); s1 Pell's line is replaced 0.3 s later by Juno's (give Pell's line an id, Juno `after: <id>`) -> docs/archive/handoffs/f7-camera-progress.md; docs/archive/handoffs/film-dialogue-progress.md
- OI-16 (2026-11-18) [agent] Not verified: lip-level A/V sync of `scripts/film/record.mjs` takes (audio aligned by wall clock, offset ~0.1 s) and speechSynthesis voices -> docs/archive/handoffs/film-recorder-progress.md
- OI-17 (2026-11-17) [agent] Not verified: paced skill clips in a browser (slash clips paced 0.65 s vs 0.55 s cooldown; the next swing cuts the tail) -> docs/archive/handoffs/ability-pacing-handoff.md "Not verified"
- OI-18 (2026-11-18) [agent] Live check of the Named's AI talk (no key locally: admin "Test Named talk") -> docs/ROADMAP.md "I. The Named" tracker, I3
- OI-19 (2026-11-18) [agent] The Named: Floor 2 and 3 boss attempts are wired but only bot-tested on Floor 1 -> docs/ROADMAP.md "I1. Named characters + friendship" ("Left for later")
- OI-20 (2026-11-19) [agent] Give the Warden and the Sovereign multi-area fights through the generic `arenas` list -> docs/ROADMAP.md "J2. Multi-area boss fights"
- OI-21 (2026-11-20) [agent] Mark the K5 tracker row done in docs/ROADMAP.md (it says "built, awaiting merge"; targeting merged 2026-11-20) -> docs/archive/NEXT.md "Batch of 2026-11-20"; docs/ROADMAP.md "K. Controls" tracker
- OI-22 (2026-11-19) [agent] Performance, if needed: fewer draw calls (merge or instance static scenery; ~700 in a boss fight) -> docs/ROADMAP.md "Known issues and backlog"
- OI-23 (2026-11-17) [agent] Check whether bots ignore Floor 2 specifics -> docs/ROADMAP.md "Known issues and backlog"
- OI-24 (2026-11-20) [Natan] J3 phase rest default is 2 s (an agent's pick); confirm or change -> docs/briefs/progress-batch-2026-11-19.md (boss fixer)
- OI-25 (2026-11-17) [Natan] Skipped for now: achievements, dailies / the weekly board, cosmetics; deeper loot beyond H2 (armor builds) -> docs/ROADMAP.md "Owner decisions (2026-11-17)"; docs/archive/NEXT.md "Still open from earlier"
- OI-26 (2026-12-04) [Natan] Longer term: Floors 4-5 and zone servers for hundreds of players -> README.md "Next steps"
- OI-27 (2026-12-04) [Natan] Render runs floorbound from the Dockerfile, not the render.yaml Blueprint: decide whether to set `maxShutdownDelaySeconds` (300) in the dashboard or link the Blueprint, else the boss-fight shutdown wait is cut short -> render.yaml, docs/how-it-works/03-deploy.md

## Waived

- OI-2 (2026-11-22) [agent] WAIVED (Natan 2026-12-03 rule: real-device checks waived by default): Measure the visuals pass's frame cost on a real GPU and eye-check trails on the 2H axe and spear, the attack accents and bloom on the Mac (headless: Medium/High +9-12% frame time) -> docs/archive/NEXT.md "Combos 2.0 and the visuals pass"; docs/briefs/combos-visuals.md
