# 0008: Weapon field of view values; target limits kept

## Status
accepted

## Date
2026-11-21

## Context
Targeting modes and Cleave (ROADMAP K5) left the per-weapon field of view and target limits open for the owner. Source: docs/ROADMAP.md "Owner decisions (2026-11-21)"; values and reasoning in docs/briefs/targeting.md.

## Options considered
- Same field of view for every weapon.
- Wider swings for slower weapons, narrower for quicker ones.

## Decision
We will use the recommended `mods.fov` values in `shared/styles.js`: Mace & Shield, Halberd x1.15; Warhammer x1.2; Dual Blades, Twin Daggers x0.85; Twin Axes, Rapier x0.9; the rest 1. Kept as is: target limits (basic swings 4, finishers 6, Berserker Cleave 8, thrusts 3); bots keep the old behaviour; the Ranger crosshair pick; Aimed mode's lock still turns the camera; Cleave doesn't cover spins, slams or chords; no per-player cap on free bots.

## Consequences
Tuning is data in `shared/styles.js` and `shared/targeting.js`.
