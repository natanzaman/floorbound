# 0003: Hit-stop only when a boss's big hit lands on you

## Status
accepted

## Date
2026-11-17

## Context
A freeze frame on hits can feel heavy for the whole party. Source: docs/ROADMAP.md "Owner decisions (2026-11-17)".

## Options considered
- Hit-stop on every hit or for the whole party.
- Hit-stop local to the victim of a boss's big hit.

## Decision
We will use hit-stop (freeze frame) only when a boss's big hit lands on *you*: local to the victim, never shown to the whole party, never on player hits.

## Consequences
`test/feeltext.js` checks which boss hits hit-stop their victim.
