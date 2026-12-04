# floorbound

A Sword Art Online-inspired co-op 3D browser game. The owner (Natan) builds it with a few friends who play-test.
Node 20 authoritative server (`ws`, 20 Hz) + Three.js client with no build step; Postgres (Neon) persistence; deployed on Render.

Shared rules for every agent: `docs/agents/core.md` (read it first).

## Read first
- `docs/STATUS.md` (where things stand, the next step) and `docs/OPEN_ITEMS.md` (open work and owner calls waiting).
- `docs/how-it-works/00-overview.md` (module map, invariants), then the file for the area you touch.
- `docs/ROADMAP.md` (full specs, the owner's decisions and the task trackers) and `docs/decisions/`.
- Deploy: `docs/how-it-works/03-deploy.md`. Feature plans: `docs/briefs/<feature>.md`. Filming: `docs/story/FILMING.md`, cue format `docs/SCRIPT_BRIEF.md`.
- Old handoffs (2026-11-17 to 2026-11-20): `docs/archive/INDEX.md`.

## Commands
Local on the Mac (`~/floorbound`):
- `npm install`, then `npm start` (anonymous mode, no DB) and open http://localhost:3000.
- **DB tests:**
  1. `brew install postgresql@17 && brew services start postgresql@17`
  2. `createdb fb_x`
  3. set `DATABASE_URL=postgresql://localhost/fb_x`

  Production is Neon: never point tests at it.
- **Browser tests:** Python Playwright (`pip install playwright && playwright install chromium`). The Node Playwright version for `.mjs` tests is `npm i --no-save playwright`.
- **Avoid these test ports:** 6665–6669 and 6679, which Node's fetch refuses.
- **Push from the Mac:** see "Rules for this repo" (push with lease, credential helper).

Any box (cloud workspace included):
- **Tests:** `node test/<name>.js`. DB tests need `DATABASE_URL`, e.g. a local Postgres database (`su postgres -c "createdb fb_x"`, `postgresql://postgres:pg@localhost/fb_x`; `service postgresql start` if it's down).
  - Bot boss runs: `ROLES=guardian,ranger,... BOT_SKILL=5 RUNS=2 PORT=36xx node test/wardenskill.js`. Also accepts `START_STYLE`, `STATS=1`, `LOG_TALENTS=1`.
  - Browser checks: Python Playwright with swiftshader. Start a server with `PORT=xxxx START_LEVEL=10 SPAWN_AT=0,150 node server/index.js`. Headless rendering is slow, so judge by game state, not by frame timing.
  - Use unique ports and kill test servers by PID (use `nohup node … &` with `$!`, not a `cd && …` subshell).
  - New feature tests: `itemcards`, `selfbar` (browser, `.mjs`), `accesslevels`, `freebots`, `targeting` (+ `targeting.py`), `wellwake` (+ `wellwake.py`), `guilds` (+ `guilds.py`), `academy`, `subclasses`, `life`, `towns` (each + `.py`), `combatqw`, `crossfeature`, `personality`, `botplans`, `botdays`, `daypick`, `residents`, `awaytab` (`.mjs`, browser).
- Tests after merging (ROADMAP F "Shared contracts"): your own new test, the existing tests for the files you touched, and `node test/combat.js` and `node test/feeltext.js` as a smoke check.
- Boss tuning runs: `scripts/tuneboss.js` (README.md, "Tuning bosses"). CPU bench: `node scripts/perfbench.js` (README.md, "Performance"). More test aids (`START_LEVEL`, `SPAWN_AT`, `TEST_HOOKS=1`, `?spectate=1`, film view): README.md, "Testing".

## Rules for this repo
Where a rule here differs from `docs/agents/core.md`, this file wins.
- **Deploy:**
  - Render free plan, service `floorbound` (Docker), with auto-deploy on every push to `main`.
  - Checked on Render 2026-12-04: the service runs from the `Dockerfile` (runtime docker, auto-deploy on commit). `render.yaml` is a Blueprint the service does not use, so settings only there (for example `maxShutdownDelaySeconds`) are not live (OI-27).
  - The owner wants to stay on the free plan.
  - Every push restarts the live server; clients auto-reconnect.
- **Parallel work:** each agent works in its own git worktree on its own branch.
  - Create one with `git worktree add -b feat/<name> /home/claude/wt/<name> main`, then `ln -s <repo>/node_modules <wt>/node_modules`.
  - Merge straight into `main` (no PRs), resolving conflicts by keeping both sides.
  - After merging, run all tests, push, then remove the worktree and branch.
  - **Always push with lease** (the older repo rule; use the `HEAD:main` form below in worktrees on the Mac or where the global hooks require `--force-if-includes`): `git push --force-with-lease origin main` (never a bare `--force`). If the lease is rejected, someone else pushed: pull, re-merge, re-test, push again. (In the cloud workspace a lease push may be blocked by the sandbox; a plain fast-forward `git push origin main` is the safe fallback.) This cloud fallback overrides core.md's "never a plain push".
  - **Pushing** (worktrees on the Mac / global hooks): `git push --force-with-lease --force-if-includes origin HEAD:main`, which auto-deploys to Render (a free plan that the owner wants to stay on). On this Mac git has no GitHub login in the keychain: add `-c credential.helper= -c credential.helper='!gh auth git-credential'` (gh is signed in). The global pre-push hook refuses a merge on main's first-parent line whose merged branch doesn't contain its first parent: when an integration branch holds its own merges, merge it with `--no-ff` onto a detached `origin/main` and push that (as e2fb80c did).
  - When origin (https) has no credentials, push via `git@github.com:natanzaman/floorbound.git` (SSH) instead.
  - Several agents merging at once: merge and push under the `flock` lock in docs/ROADMAP.md, F "Shared contracts" ("Merging").
  - **Feature flow the owner expects:** plan each feature (a brief in `docs/briefs/`), build, independent code review, fix, merge into `main`, deploy.
- **Commits:** the owner has granted standing commit and push access. Commit messages end with the session's attribution lines.
- **Safety:**
  - Never type passwords, keys or tokens.
  - The owner solves CAPTCHAs.
  - Accepting terms or OAuth needs his explicit OK.
  - Destructive SQL on production needs his OK.
  - Live site check: the Render connector needs Natan to pick a workspace first; ask him.
- **Style:** small, focused diffs that respect existing patterns. Data-driven over per-case hardcoding. Keep the in-game guide (`public/guide.js`) and README in step with mechanics.
- **Talking to the owner:** concise and outcome-first, in plain words. He reads on his phone.
- **Owner rules for content:** the subclasses brief's last part is deliberately unadvertised: keep it out of the UI, guide, README, `docs/STATUS.md` and `docs/OPEN_ITEMS.md` (`test/subclasses.js` checks). Boss rebalances: only if harder and cleaner (Natan, 2026-11-21).
- **Owner decisions** bind: `docs/decisions/` and the dated "Owner decisions" sections of `docs/ROADMAP.md`. Owner calls waiting are in `docs/OPEN_ITEMS.md` with owner `[Natan]`.

## Gotchas
- Test traps (Neon, ports Node's fetch refuses, slow headless rendering, killing servers by PID) are under Commands.
- Without `DATABASE_URL` the game runs in anonymous mode.
- Some DB suites (playerbots, botbrain) need `?sslmode=disable` on a local `DATABASE_URL` (docs/briefs/progress-batch-2026-11-19.md, full sweep).
- Merge and push from the checkout that owns main: `--force-if-includes` checks the local main reflog, so a stale local main refuses the push (docs/archive/handoffs/film-dialogue-progress.md).
- Feature modules mix into `Game.prototype` (installed in `server/game.js`); keep the F/J contract names in docs/ROADMAP.md exactly.
- Run the film recorder from a dir with playwright installed (`scripts/film` has no package.json): copy `record.mjs` next to a playwright install (docs/archive/handoffs/film-recorder-progress.md).

## End of task
- Update `docs/STATUS.md` (date, state, next step) and `docs/OPEN_ITEMS.md` (add new items, delete finished ones).
- Add real findings to `docs/FINDINGS.md`; a decision record in `docs/decisions/` for any hard-to-reverse choice (owner decisions included).
- Update the `docs/how-it-works/` file if a module or flow changed, and the module map in `00-overview.md` for new modules.
- Keep the in-game guide (`public/guide.js`) and README.md in step with mechanics; update the task tracker row in `docs/ROADMAP.md` when a tracked task merges.
