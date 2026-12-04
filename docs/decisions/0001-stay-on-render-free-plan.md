# 0001: Stay on Render's free plan

## Status
accepted

## Date
2026-11-17

## Context
The game deploys to Render (service `floorbound`), whose free plan has 0.15 vCPU. Source: docs/ROADMAP.md "Owner decisions (2026-11-17)" (Later: "a paid Render plan (stay on free)") and the old CLAUDE.md Deploy line "The owner wants to stay on the free plan."

## Options considered
- Paid Render plan: more CPU, costs money.
- Stay on free: keep CPU work small (README.md "Performance").

## Decision
We will stay on Render's free plan; performance work keeps the server inside 0.15 vCPU.

## Consequences
Every push restarts the live server; CPU budgets (empty floors sleep, 10 Hz bot brains) matter. See docs/how-it-works/03-deploy.md.

## Revisit if
Natan decides to pay for a plan.
