# Findings

What was learned: a measurement, a root cause, a refuted assumption, a limit, a surprise. Not routine results. Append only; a later finding names the one it supersedes.

- F-2026-11-17-1: Before the pacing change, player cooldowns started on the press and boss repeat timers at the wind-up start; clients and bots read wind-ups from event `d`, so server-side pacing carries over to them. Evidence: docs/archive/handoffs/ability-pacing-table.md
- F-2026-11-17-2: `git push --force-if-includes` checks the local main reflog, so a push from a checkout whose local main is stale is refused even when the branch is current; merge and push from the checkout that owns main. Evidence: docs/archive/handoffs/film-dialogue-progress.md
- F-2026-11-18-1: Recording two views at once (film + one POV) dropped each to ~33 fps because the pages share the renderer; one view per run gave 96.6 fps source and 600/600 unique frames per 10 s at 60 fps. Evidence: docs/archive/handoffs/film-recorder-progress.md
- F-2026-11-19-1: Server bots on in-process sockets, 10 Hz brains away from humans and resting Named cut CPU from 0.084-0.098 to 0.040-0.057 s/s with players in town (about -11% in the field); empty floors sleeping then cut idle CPU 0.028 -> 0.005 s/s. Evidence: README.md "Performance"
- F-2026-11-19-2: Many third-party wired Xbox pads (SCUF, vendor 2e95) are invisible to Chrome on macOS (no driver) and only answer power-on after a USB reset; a WebUSB GIP driver makes them work. Evidence: docs/briefs/progress-controller-validation.md
- F-2026-11-20-1: A Sovereign 3-player run showing 3.0 deaths per fight at n=2 was noise: a recheck at n=4 gave 0.8 deaths per fight and 4/4 kills in 144 s. Evidence: docs/briefs/progress-batch-2026-11-19.md; docs/briefs/j3-runs/hardfix/sov3-recheck.txt
- F-2026-11-21-1: Bots hugging the Sovereign rolled too early in the Riptide (the boss blocks the roll, the band outlasts the i-frames), so the second wall hit them; rolling later cut wave hits 22 -> 12 and deaths 10 -> 5 per fight. Evidence: docs/archive/NEXT.md "Owner calls waiting"
- F-2026-11-21-2: Flaky browser tests (keys.mjs 3/6, padtest 0/3) were the test player being bitten down by wolves on slow runs; a test ward made them 6/6 and 3/3. Evidence: docs/archive/NEXT.md "Small follow-ups"
