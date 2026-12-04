# Deploy

Last verified: 2026-12-04

## What it does
A push to `main` deploys the live game on Render; the old server drains, saves and exits while clients reconnect to the new one. Sources: AGENTS.md "Rules for this repo", README.md "Play with friends over the internet", `render.yaml`, `server/shutdown.js`.

## Steps
1. An agent merges into `main` and pushes with lease (AGENTS.md "Commands").
2. Render (free plan, service `floorbound`, runtime docker) auto-deploys every push to `main`: it builds the `Dockerfile` and runs its CMD. No health check path is set on the service (checked on Render 2026-12-04). `render.yaml` (`npm install`, `node server/index.js`, health check `/status`) is a Blueprint the service does not use (OI-27).
3. Render keeps the old instance serving while the new one starts, then sends it SIGTERM.
4. `server/shutdown.js` tells everyone "Update incoming: you'll reconnect in a moment"; if a boss fight with players in it is running it waits for the fight to end, at most 4 minutes (`maxShutdownDelaySeconds: 300` in `render.yaml`, not live on the service, see OI-27; `SHUTDOWN_HOLD_MS` overrides), then saves every character and exits.
5. Clients auto-reconnect (`reconnect()` in `public/main.js`).

## Files
`render.yaml`, `Dockerfile`, `server/index.js`, `server/shutdown.js`, `public/main.js`.

## Invariants
- Every push to `main` restarts the live server.
- Stay on the free plan (docs/decisions/0001-stay-on-render-free-plan.md).
- Production data is Neon Postgres: tests never point at it; destructive SQL on production needs Natan's OK.

## Failure modes and checks
- Off Render (no `RENDER` env var) Ctrl+C saves and exits at once.
- `maxShutdownDelaySeconds` only applies if the service is managed by the Blueprint.
- Test: `node test/shutdown.js`. Live site check: the Render connector needs Natan to pick a workspace first.
