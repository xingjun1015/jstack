---
name: sequential
description: "jstack:sequential - plan-build-review-test pipeline for tasks whose steps depend on each other. Opus plans, then for each step a Sonnet builder and a fresh Sonnet verifier run in order; Opus runs Open Code Review; tests run with a machine-load check; results go to a report file (a private artifact only on request). Use when the user types /jstack:sequential."
---

# jstack:sequential

**Opus plans -> for each step in order: builder + fresh verifier (Sonnet) -> Opus review (Open Code Review) -> load-checked tests -> report (artifact only on request).**

The task is the skill args (or the conversation). Set `<repo>` = `basename "$(git rev-parse --show-toplevel)"` (or the working folder name) and `<task-name>` = short kebab-case. Output folder `<out>`: `$HOME/claude-code-works/<repo>/<task-name>/` (create it).

**Optional tools (the pipeline must work without them):** the workflow is plan -> build -> verify -> review -> test. Everything below is a nice-to-have. Before using one, check that it exists (listed skills, tools, file). If it is missing, use the fallback and tell the user in one line. Never stop because one is missing.
- `open-code-review-delegate` skill -> fallback: an Opus reviewer reads the full diff and returns findings (see Phase 3).
- `asd-ste100` skill -> fallback: a short, plain summary with short sentences.
- claude-artifacts tools -> fallback: write the report to `<out>/report.md`, no link.
- `~/.claude/browser-recording-reference.js` -> fallback: write the Playwright script from the rules in Phase 4.
- `codegraph_explore` -> fallback: Read and Grep.

**State file:** keep `<out>/jstack-plan.md` up to date: mode, goal, acceptance criteria, and the ordered steps, each with a status (`todo`, `building`, `passed`, `failed`) and the check commands. Update it after every step. If it already exists for this task (for example after `/clear`), read it and resume from the first step that is not `passed`; do not re-plan.

**Diff method (used by every verifier and by the `parallel` and `pick-best` skills):** in a git repo use `git diff -- <owned files>`. If the folder is not a git repo, before Phase 2 copy it once to `<out>/.baseline` (`rsync -a --exclude node_modules --exclude .git --exclude dist --exclude build`), and use `diff -ru .baseline/<file> <file>` instead. Delete `.baseline` at the end only if the user approves (see the cleanup list).

## Phase 1 - Plan (Opus)
1. Spawn one agent (`Plan`, or `general-purpose` if it must run commands) with `model: "opus"`. Give it the task, repo path, constraints and what your earlier spot-read found (treat that as input; do not redo it). If `.codegraph/` exists and `codegraph_explore` is available, tell it to use it first.
2. It returns: goal and acceptance criteria; files to touch; an ORDERED list of steps, each with the files it owns, what it needs from earlier steps, its acceptance criteria and exact check commands; test strategy; risks. Prefer fewer, larger steps: merge steps that touch the same files or the same interface, so fewer verifier runs are needed. Keep the dependency order.
3. Do not do an extra spot-read of key files. Read files only if the plan looks wrong, then fix the gaps.
4. Show the user a short summary and wait for approval, unless they said to proceed without asking.

## Phase 2 - Build loop (Sonnet, one step at a time)
For each step, in order:
1. **Builder** (`model: "sonnet"`, fresh agent). Self-contained brief: goal of the step; the result of earlier steps (what changed, interfaces it must use); files it owns and files it must not touch; acceptance criteria and check commands; machine rules (below); no commit or push. Report: files changed, commands run with real output, anything not done.
2. **Verifier** (`model: "sonnet"`, a NEW agent, never the builder, never given the builder's reasoning). Brief it with the step's acceptance criteria and the file list only. It reads the diff (see Diff method), confirms no file outside the step changed, re-runs the check commands, and returns PASS or FAIL with evidence.
3. FAIL -> send the exact problem back to the builder (SendMessage), then use a fresh verifier. Max 3 rounds per step, then stop and tell the user.
4. Do not start step N+1 until step N passes. Spot-check the diff yourself.

Machine rules for every agent that runs heavy work: `nice -n 10` (+ `ionice -c3` for I/O-heavy); cap workers (`--max-workers=2`, `-j 2`, `NODE_OPTIONS=--max-old-space-size=2048`); timeout on long commands; no watch mode or dev servers left running; kill its own leftovers.

## Phase 3 - Review (Opus)
1. If the `open-code-review-delegate` skill exists, invoke it on the workspace changes, with an Opus reviewer (`model: "opus"`). Use `open-code-review` only if the user has an OCR provider configured. If neither skill exists, spawn one Opus reviewer (`model: "opus"`, never the builder or verifier) that reads the full diff and the code around it, and returns findings as file, line, problem, and why it matters. It checks for bugs, missing tests, edits outside the plan, and unsafe code. Say in the report that OCR was not used.
2. Check each finding against the code. Drop false positives with a one-line reason.
3. Send real issues to Sonnet builders, then a fresh verifier. Round 2 reviews only the fix diff, not the whole diff. Stop when clean or after 2 rounds. List what remains.

## Phase 4 - Tests (load-checked) and report
1. **Machine load gate, before every heavy command:** `cat /proc/loadavg`, `nproc`, `free -m`, `ps -eo pid,pcpu,rss,etime,args --sort=-pcpu | head`. If the 1-minute load is above 12, available memory is below 6 GB, or swap use is above 50%: wait (check again every 30-60 s, up to 10 min), tell the user, and do not start. If it stays high, stop and report the top consumers. Never kill processes you did not start.
2. Run tests, typecheck and lint on the changed area only, one heavy job at a time, with `nice -n 10`, capped workers and a timeout. Keep the real output. Re-check the gate between jobs.
3. Browser or UI tests: Playwright + headless Chrome (`channel: 'chrome'`, `headless: true`) from a scratch folder, not the repo. Viewport 1600x900 (web) or 440x956 (mobile app). Recordings use `recordVideo` at the same size with burned-in captions (fixed bottom bar, updated before each action). Screenshot on failure. Base on `~/.claude/browser-recording-reference.js` if it exists; otherwise write the script from these rules.
4. Save screenshots, recordings, logs and reports to the output folder.
5. Report: by default write `<out>/report.md` and give its path. Publish a PRIVATE artifact instead only if the user asked for a link or the task asks for sharing (and claude-artifacts tools exist; call its `guide`, topic `pages`, then `design`, and give the user the link). Content: task summary; plan; per step builder result and verifier verdict; review findings and resolutions; test results with real counts and output (failures shown as failures); machine load readings taken; evidence file paths.

## Rules
- Report only what you saw. Never claim a pass you did not see.
- No commit or push unless asked.
- Do not touch processes you did not start; report them (PID, command, usage).
- At the end, kill your own leftovers (node, test runners, dev servers, headless Chrome, Playwright) and check with `ps`.

## Cleanup list
Under "Pending your decisions", list what this run left behind, each with size and a recommendation (delete or keep): scratch and `/tmp` files, `<out>/.baseline`, worktrees and branches, Docker containers, images and volumes (and their `docker-data` folders). Kill your own processes without asking. Delete nothing else before the user answers.

## Final response
Short summary (use `asd-ste100` if installed): what changed, review outcome, test counts, artifact link or report path. End with the standard block (omit empty sections):

```
---
Pending your decisions:
1. <choice> - recommendation: <option>

Pending your actions:
1. <step>

Output files
1. $HOME/claude-code-works/<repo>/<task-name>/<file>
```
