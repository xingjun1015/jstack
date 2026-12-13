---
name: parallel
description: "jstack:parallel - plan-build-review-test pipeline for independent chunks. Opus plans; many builder+verifier pairs (Sonnet) run in parallel, max 5 at a time with the rest queued; Opus runs Open Code Review; tests run with a machine-load check; results go to a report file (a private artifact only on request). Use when the user types /jstack:parallel."
---

# jstack:parallel

**Opus plans -> queue of independent chunks, each a builder + fresh verifier pair, up to 5 at a time -> Opus review (Open Code Review) -> load-checked tests -> report (artifact only on request).**

The task is the skill args (or the conversation). Set `<repo>`, `<task-name>`, the output folder `<out>` (`$HOME/claude-code-works/<repo>/<task-name>/`), the `jstack-plan.md` state file (one status per chunk and lane, plus resume rules) and the Diff method as in `jstack:sequential`.

## Phase 1 - Plan (Opus)
1. Same as `jstack:sequential` Phase 1, but the plan must return INDEPENDENT chunks: each owns a disjoint set of files, needs nothing from another chunk, and has its own acceptance criteria and check commands. A chunk that needs another chunk's output is not independent: merge them into one chunk, or run them in a later wave (mark it `after: <chunk>`). Prefer fewer, larger chunks: merge chunks that touch the same files or the same interface, so fewer verifier runs are needed.
2. Show the user the chunk list with file ownership and wait for approval, unless told to proceed.

## Phase 2 - Build queue (Sonnet)
0. **Isolation:** every lane works in its OWN copy so a half-written chunk never breaks another lane's checks: `isolation: "worktree"` in a git repo, otherwise a scratch copy of the project in `<out>/lanes/<chunk>`. When the verifier returns PASS, apply the lane's diff to the real workspace (`git apply`, or copy the owned files) and mark the chunk `passed` in `jstack-plan.md`. Chunks own disjoint files, so this must not conflict; if it does, stop and tell the user. A chunk marked `after:` starts its copy only after its parent is applied. Never touch the original workspace from inside a lane.
1. Concurrency limit: **5 lanes** by default (the user may set another number). A lane = one chunk = builder then fresh verifier. Put all chunks in a queue. Start up to 5 lanes. When a lane finishes (verifier PASS, or 3 failed rounds), start the next queued chunk at once. Chunks marked `after:` wait until their parent passes.
2. **Builder** (`model: "sonnet"`, fresh agent): self-contained brief with the chunk goal, files it owns and must not touch, acceptance criteria, check commands, machine rules, no commit or push. Report: files changed, real command output, anything not done.
3. **Verifier** (`model: "sonnet"`, NEW agent, never the builder): gets criteria and file list only. Reads the diff for the owned files (see Diff method), confirms nothing outside them changed, re-runs the check commands, returns PASS or FAIL with evidence. FAIL -> the builder fixes via SendMessage, fresh verifier, max 3 rounds. Then mark the chunk failed and carry on with the rest.
4. Spawn lanes in one message so they run concurrently. Agents are background tasks: wait for notifications, do not poll.
5. **Load throttle:** before starting each new lane, read `/proc/loadavg` and `free -m`. If the 1-minute load is above 12, available memory is below 6 GB, or swap is above 50%, reduce to fewer active lanes (down to 1) until it recovers, and tell the user. Lanes that run builds or tests: max 2 at the same time, whatever the lane limit is.
6. Machine rules for every lane: `nice -n 10` (+ `ionice -c3`), capped workers, timeouts, no watch mode, kill own leftovers.
7. When all lanes end, check the combined workspace diff for overlapping edits and spot-check it. Run one combined typecheck or build on the merged workspace, changed area only (load gate first). Tests stay in Phase 4.

## Phase 3 - Review (Opus)
Same as `jstack:sequential` Phase 3, on the combined changes. Fixes go to Sonnet builders grouped by file ownership, then a fresh verifier. Max 2 rounds.

## Phase 4 - Tests (load-checked) and report
Same as `jstack:sequential` Phase 4:
- **Run the load gate before every heavy command** (load above 12, available memory below 6 GB or swap above 50% -> wait, tell the user, never pile on). One heavy job at a time, `nice -n 10`, capped workers, timeout.
- Tests on the combined changes (changed area only), plus Playwright UI checks if needed. Save evidence to the output folder.
- Write `<out>/report.md` by default; publish a PRIVATE artifact only if the user asked for a link or the task asks for sharing (see `jstack:sequential` Phase 4). Content: summary; plan; per chunk builder result, verifier verdict and lane timing; queue/throttle events; review findings; test results (real output, failures shown); load readings; evidence paths. Give the user the path (or the link).

## Rules and final response
Same as `jstack:sequential`: report only what you saw, no commit or push unless asked, touch only your own processes, kill leftovers at the end and check with `ps`. End with the Cleanup list from `jstack:sequential` (include lane worktrees and `<out>/lanes`). Final response: short summary (use `asd-ste100`) and the standard `---` block (decisions, actions, output files with full paths; omit empty sections).
