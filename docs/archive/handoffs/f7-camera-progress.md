# Progress: F7 camera framing + F8 POV (append-only)

## 2026-11-17T23:59Z chat 1
- Take 1 recorded and reviewed (findings in the handoff). Framing rework + F8 written, untested in a take.
- Commit a6debd7 on claude/episode-1-camera-framing-pov-2a66d4: WIP (cine.js aim rework, F8 POV, server SHOTS, admin POV links, tests, scripts/film).
- Checks at a6debd7: node test/director.js -> "all 38 passed"; PORT=3742 node test/cine.js -> "# 11 passed".
- Test server on 3711 stopped. State now: nothing running.
- Next: take 2 with POV views (commands in handoff), review s2/s3, tune, docs, review, merge.

## 2026-11-18 chat 2
- Take 2 (port 3712, scratchpad fa289b5e…/take2): 208 s, all scenes, no `!`. s2 medium on Bram now clean (whole party in frame).
  s3 `follow` shots sat 31-50 m out, outside the arena wall. Root cause: aim() widen loop passed V3 to fits(), which uses V3 as scratch
  -> camera pos overwritten, fit never passed, dist always maxed (1.12^12). POV Pell/Bram-eyes worked (rise on death OK); POV sometimes inside the Warden.
- Fixes in public/cine.js: dedicated V5 for the widen loop; wallClamp() spring arm (look->camera ray vs occluders, eased S.d, in 6/s out 1.5/s);
  POV arm shortened while inside a big body (insideBig()).
- Docs: README (shots pov/eyes, framing, POV views), ROADMAP (F7 row, F8 row + section), FILMING (POV views, restart before a full take), SCRIPT_BRIEF shot list.
- ep1 s1: Corvin's first line delay 1->3 and the wide cut `after: prev`, so the stone close-up holds through the line.
- Checks: node test/director.js -> "all 38 passed"; PORT=3742 node test/cine.js -> "# 11 passed".
- Take 3 recording (port 3713, take3/, film + spec + pov=Pell).
- Take 3 (3713): follow 13-15 m from look (was 31-50), inside the arena. Left: boss close-ups showed the subject's back (two-shot angle 1.15 rad from behind),
  and the spring arm could pull the camera onto the subject's back when every in-band angle hit a wall.
- Fix: two-shot angle close_up 1.6 (profile), medium 1.35; angle search over all OFFS with +1.2 penalty outside ±1.1 for a boss two-shot.
- Take 4 (3714, take4/): 223 s, 0 `!` lines; s3 Pell close-ups side-on with the Warden, end medium shows Pell + Bram's body. Accepted.
- Noted for Natan (not camera): a wild Dire Wolf attacks the cast at the raid gate during s2 dialogue (takes 2-4).
- Review (Opus high, code-reviewer): 0 security/data-loss, 3 bugs + 4 minor. Fixed: status().cast uses the actors' real names once cast (renamed "Pell 2");
  POV arm against walls (arm()); angle search returns to the shot's own angle after 1 s clear, restarts when a boss comes/goes; only the wall pull-in is eased
  (crane/widen not lagged); wallClamp floor 0.6; status() survives a non-list cast/scenes. Skipped #7 (no client test harness for aim(); out of scope).
- Context 220k: AE-1 said (b) clear, close call; continued instead (~12 calls left, all context loaded).
- Take 5 (s3 only, 3715): 0 `!`, film framing holds, POV Pell stays in front of walls.
- Checks: node test/director.js -> "all 40 passed"; PORT=3742 node test/cine.js -> "# 11 passed"; node test/combat.js -> "all 19 checks passed"; node test/feeltext.js -> "feeltext: 7 checks passed".
- Commits on claude/episode-1-camera-framing-pov-2a66d4: 4c95299 (fixes + docs), 00b2bef (review fixes). Branch contains origin/main (nothing to rebase).
- MERGE NOT PUSHED. Main checkout /Users/natanzamanzadeh/floorbound: local main was 39 behind origin/main; I merged there by mistake -> 2a36bce
  (first parent = stale local main, unpushed). Redo blocked: `git reset --hard origin/main` denied by the auto-mode classifier. Waiting on Natan:
  option 1 (recommended) allow the reset, then `git merge --no-ff` the branch and push; option 2 push the branch tip as a fast-forward (`git push origin claude/episode-1-camera-framing-pov-2a66d4:main`) and leave local main for Natan.
- Test servers stopped. Nothing running.
- 2026-11-18: Natan OK'd the reset ("Yes, reset and push"). Local main reset to origin/main, merged --no-ff -> a855ca2 (tree identical to the tested branch 84770da), pushed (via gh credential helper; plain git HTTPS has no login).
- Done. Open for Natan: wild Dire Wolf at the raid gate in s2; a retake from s3 shows the HUD (clean/letterbox are set in s1).

## 2026-11-18 hub chat 2 (f7-polish-hub.md)
- Natan: Dire Wolf attacking the cast in s2 is fine; s3-retake HUD dropped (everything is retaken after the polish).
- Natan: every push is `git push --force-with-lease --force-if-includes`. Global CLAUDE.md rule, ~/.claude commit cf42322. The three sessions were told; the recorder hit the --force-if-includes refusal once and fixed it by rebasing its unpushed branch.
- On main: recorder 6b4ab5d (60 fps + audio), film dialogue bd41505 (subtitles + Kokoro voices). Dialogue session waits on Natan's voice picks (18 samples sent).
- Ability pacing: both halves in its branch f68fde7, 9 tests pass, Warden after-change 4/4 kills, 85 s, 0.3 deaths/run (was 1.0), 93% rings dodged. Not merged yet.
- 02:46Z: pacing merged (3e0894d); all three polish pieces on main. Dialogue session found the s1 Pell/Juno cue bug (ep1-first-line.yaml:38). Context 247k -> clear; next steps in f7-polish-hub.md "Next chat".

## 2026-11-18 hub chat 3 (f7-polish-hub.md)
- Pell cue fix on main: 9c4a263 (id pell_fifth; Juno `after: pell_fifth`), merge e0a31fa pushed f0655e1..e0a31fa from the main checkout.
  Checks at 9c4a263: node test/director.js -> "all 43 passed"; PORT=3742 node test/cine.js -> "# 11 passed". Worktree + branch removed.
- Push lessons: the osxkeychain helper has no GitHub login here; `git -c credential.helper= -c 'credential.helper=!gh auth git-credential' push ...` works (sandbox off).
  --force-if-includes checks the reflog of the LOCAL branch named like the destination (refs/heads/main), so push to main only from the main checkout
  after `git merge --ff-only origin/main` there; pushing feat/x:main from a worktree is refused ("remote ref updated since checkout").
- Full Ep 1 take (fresh server 3821, take worktree .claude/worktrees/floorbound-ep1-take detached at e0a31fa, node_modules -> film-dialogue worktree's):
  `node scripts/film/record.mjs 3821 ~/Movies/floorbound-ep1/take-full-polish-1 docs/story/ep1-first-line.yaml 0 480 ""` -> rc 0.
  Director: state done, elapsed 265.8 s (4.4 min; aim 3-4), s1-s4, 0 `!` lines, deaths only Bram scripted at 136.85, unscripted [], bells 1, clears 1.
  Pell 31.67 -> Juno 35.48 (fix holds). 31 distinct subtitles; audio mean -20.1 dB. Camera cam-look medians: s3 follow 14.0 (max 19.7), s3 close_up 11.7, s4 crane 14.4.
  Smoothness BAD: srcFps 37.4 (was 96.6), distinct fps 22.7 @20 s, 19.3 @120 s, 9.6 @220 s; load average 44 during the take (other sessions/subagent tests). Retake on a quiet machine.
- Server 3821 stopped. Ep 2/3 cue sheets proposed as a session card (task_45d73219, Opus medium, own worktree).
- Natan asked whether Ep 1 is voiced: yes, 32 Kokoro mp3 lines (public/voice/ep1), key = cast id + text (the cue id change does not touch them); +9.5 dB on Corvin's line in the take. Sent him the take.
