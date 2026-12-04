# 0006: The Named's invites need no friendship tier

## Status
accepted

## Date
2026-11-20

## Context
Inviting one of the Named used to need a friendship tier. Source: docs/ROADMAP.md "Owner decisions (2026-11-20)".

## Options considered
- Keep the tier gate.
- Drop the gate behind a flag.

## Decision
We will let anyone invite the Named without a tier (`INVITE_NEEDS_TIER = false` in `shared/named.js`; the old gate is one flag away). Friendship is otherwise unchanged and Sworn calls keep their tier.

## Consequences
Flipping the flag restores the gate.
