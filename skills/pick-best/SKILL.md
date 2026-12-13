---
name: pick-best
description: "jstack:pick-best - build N different versions (default 3) of the same goal with separate Sonnet subagents in isolated copies, test each, let Opus judge and pick the winner, review it with Open Code Review, and write a report (artifact only on request). Use when the user types /jstack:pick-best or wants alternative solutions compared."
---

# jstack:pick-best

**Opus plans N approaches -> N builders (Sonnet) build in isolation -> fresh verifiers -> load-checked tests per candidate -> Opus judge picks -> Open Code Review on the winner -> report (artifact only on request).**

N = 3 by default (the user may set another number, e.g. `/jstack:pick-best 5 <task>`). Set `<repo>`, `<task-name>`, the output folder `<out>` (`$HOME/claude-code-works/<repo>/<task-name>/`), the `jstack-plan.md` state file (approaches, rubric, per-candidate status) and the Diff method as in `jstack:sequential`.

## Phase 1 - Plan (Opus)
1. Spawn an Opus agent (`Plan`) to read the code and return: goal and acceptance criteria (the SAME for all candidates); N clearly different approaches (different design, library or trade-off, not small variations); scoring rubric (correctness, tests, simplicity/diff size, risk, fit with the codebase); check commands.
2. Show the user the N approaches and rubric. Wait for approval unless told to proceed.

## Phase 2 - Build N candidates (Sonnet)
1. Each candidate works in its OWN isolated copy so they never collide: `isolation: "worktree"` in a git repo; otherwise a copy of the project in `<out>/candidates/<n>`. Candidates never share files and never touch the original.
2. Spawn the N builders in one message (`model: "sonnet"`), at most 5 at a time. Brief: the shared goal, ITS approach only, acceptance criteria, check commands, machine rules (`nice -n 10`, capped workers, timeouts, no watch mode, kill own leftovers), no commit or push. Report: files changed, real output, anything not done. Do not show builders each other's work.
3. For each candidate, a fresh Sonnet verifier (not the builder) reads the diff and re-runs the check commands: PASS or FAIL with evidence. One fix round per FAIL, via SendMessage to the builder.
4. Load throttle: before starting each builder, read `/proc/loadavg` and `free -m`. If load is above 12, available memory is below 6 GB or swap is above 50%, run fewer builders at a time and tell the user. Builders that run builds or tests: max 2 at the same time.

## Phase 3 - Test each candidate (load-checked)
1. **Load gate before every heavy command:** `cat /proc/loadavg`, `free -m`, `ps -eo pid,pcpu,rss,etime,args --sort=-pcpu | head`. If load is above 12, available memory is below 6 GB or swap is above 50%: wait, tell the user, never pile on.
2. Test the candidates ONE AT A TIME with the same commands: tests, typecheck, lint on the changed area, `nice -n 10`, capped workers, timeout. Add Playwright UI checks if needed (headless Chrome, 1600x900 web / 440x956 mobile, burned-in captions, screenshot on failure; scratch folder; base on `~/.claude/browser-recording-reference.js` if it exists). Keep real output per candidate in the output folder.

## Phase 4 - Judge (Opus) and review
1. Spawn an Opus judge (`model: "opus"`) with the rubric, each candidate's diff, verifier verdict and test output. It scores each candidate and picks a winner, with reasons and the main weakness of each loser. It may name pieces from a loser worth porting.
2. Apply the winner to the original workspace (and any ported piece). Do not commit.
3. Review the winner as in `jstack:sequential` Phase 3 (`open-code-review-delegate` if installed, otherwise an Opus reviewer that reads the diff). Check findings, send real issues to a Sonnet builder, fresh verifier, max 2 rounds. Re-run the winner's tests (load gate first) only if something changed since Phase 3 (review fixes or ported pieces); otherwise use the Phase 3 results.

## Phase 5 - Publish
Write `<out>/report.md`. Only if the user asked for a link or sharing and claude-artifacts tools exist, call its `guide` (topic `pages`, then `design`) and publish a PRIVATE artifact with the same content. Content: goal; the N approaches; a comparison table (score, tests pass/fail counts, diff size); judge verdict; review findings; final test results with real output; load readings; evidence paths. Give the user the report path (or the link, if you published one).

## Rules and final response
Report only what you saw. No commit or push unless asked. Touch only your own processes; kill leftovers at the end and check with `ps`. Use the Cleanup list from `jstack:sequential`; include the candidate worktrees and `<out>/candidates` (recommend delete). Final response: short summary (use `asd-ste100`) and the standard `---` block (omit empty sections).
