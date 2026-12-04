# 0005: Access levels 1-5 and who may control a bot

## Status
accepted

## Date
2026-11-20

## Context
Free bots need a rule for who may order them. Source: docs/ROADMAP.md "Owner decisions (2026-11-20): bots and access levels", security review 2026-11-20 noted there.

## Options considered
- Creator only.
- Creator, then access level 3+, then an allow list, else anyone at the action's minimum.

## Decision
We will give each account an access level 1-5 (`accounts.access_level`, set by devs on the admin page; never the character level; everyone 1, admins count as 5), with per-action minimums in `shared/accesslevels.js` `ACTION_MIN` and `ACCESS.overrideBots` = 3. Who may control a bot: the creator; else access 3+; else, if the bot has an allow list, only those on it; else anyone at the action's minimum, in one pure function `canControlBot`. Allow lists hold saved characters' ids, never display names.

## Consequences
Raising a minimum is one line. Renaming / skill / behaviour / Dismiss stay with the creator (or access 3+).
