# Handoff: F7 polish hub (camera chat), 2026-11-18 (updated for chat 4)
Purpose: F7 films Ep 1-3 of Floorbound with the scene director (cue sheets, bot actors) and the film camera, for Natan and his
friends. This hub ran the F7 polish (dialogue, ability pacing, 60 fps recorder; all on main) and the Ep 1 fixes. Next: a smooth
full Ep 1 retake, then Ep 2/3 cue sheets (F7 rest). Full picture: docs/ROADMAP.md (F7, F8),
docs/story/FILMING.md, docs/story/. Progress log (append-only): docs/handoffs/f7-camera-progress.md (section "hub chat 3" at the end).

Git (chat 3 end): worktree ~/floorbound/.claude/worktrees/episode-1-camera-framing-pov-2a66d4, branch
claude/episode-1-camera-framing-pov-2a66d4 (docs only, not merged to main, need not be), HEAD = this handoff commit, status clean.
origin/main e0a31fa (Pell cue merge). Main checkout ~/floorbound: local main = e0a31fa, clean.
Take worktree (detached at e0a31fa, for retakes): ~/floorbound/.claude/worktrees/floorbound-ep1-take
(node_modules -> ~/floorbound/.claude/worktrees/floorbound-film-dialogue-e55008/node_modules, has playwright+ws+pg).

Push procedure (learned chat 3): push to main only from the main checkout: `git fetch`, `git merge --ff-only origin/main`,
`git merge --no-ff <branch>`, then
`git -c credential.helper= -c 'credential.helper=!gh auth git-credential' push --force-with-lease --force-if-includes origin main`
(sandbox off; osxkeychain has no GitHub login). --force-if-includes checks the reflog of local refs/heads/main, so feat:main from a worktree is refused.

Done in chat 3: Pell cue (9c4a263, merge e0a31fa); full take ~/Movies/floorbound-ep1/take-full-polish-1/film.mp4 (265.8 s run, 0 `!`,
Pell 31.67 -> Juno 35.48, voices audible (+9.5 dB on Corvin's first line), sent to Natan) BUT choppy: srcFps 37.4, 9.6-22.7 distinct fps,
load average 44 during the take. Ep 2/3 cue sheets proposed as a session card (task_45d73219; Natan has not started it).

Sessions: dialogue local_ff016ec3-b85c-4a56-ac7b-5811895e845c, pacing local_51ee40fd-891f-4e90-b65e-37cfe7a69de2, recorder
local_1645e714-ffda-4b19-b5f1-f80ebd2ea813: all idle, done; archive on Natan's yes. Dialogue noted the Pell issue as known; it is fixed now.

Next chat, in order:
1. Retake the full Ep 1 when the machine is quiet (check `uptime` load < ~8 first): fresh server in the take worktree,
   `PORT=3822 nohup node server/index.js > /tmp/claude-501/fb-take-3822.log 2>&1 & echo $!`, then from the take worktree
   `node scripts/film/record.mjs 3822 ~/Movies/floorbound-ep1/take-full-polish-2 docs/story/ep1-first-line.yaml 0 480 ""` (sandbox off,
   run in background), check distinct fps (`ffmpeg -ss 20 -t 10 -i film.mp4 -vf 'mpdecimate,showinfo' -f null - 2>&1 | grep -c "Parsed_showinfo.*pts_time"`, want ~600),
   kill the server by PID, send Natan the film.mp4 with SendUserFile.
2. Small docs fix on main: docs/story/FILMING.md:33 still says record.mjs takes have no sound; the new recorder captures game audio.
3. Ep 2/3: if Natan starts card task_45d73219, track it; otherwise remind him once.
Report recipient: Natan (this is the hub).
