---
name: simple
description: "jstack:simple - light pipeline for small, contained tasks (about 5 files or fewer, 100 lines or fewer, no schema, auth, money or security logic). One Sonnet builder, one fresh Sonnet verifier, load-checked checks, no Opus plan, no review pass, no artifact. Use when the user types /jstack:simple or jstack:start routes a small task here."
---

# jstack:simple

**Short plan in chat -> one Sonnet builder -> fresh Sonnet verifier -> load-checked checks -> short answer.** No Opus plan, no Open Code Review, no artifact, no state file.

The task is the skill args (or the conversation).

## Steps
1. **Plan in chat (you, 3-6 lines):** goal, files to touch, acceptance criteria, exact check commands (changed area only). If `.codegraph/` exists and `codegraph_explore` is available, use it. Do not wait for approval unless the task is unclear; then ask one question.
2. **Too big?** If the plan needs more than about 5 files or 100 lines, or touches schema, auth, money or security logic, stop and say so. Tell the user to run `/jstack:sequential` (or `/jstack:parallel`). Do not carry on in this mode.
3. **Builder** (`model: "sonnet"`, fresh agent): self-contained brief with the goal, files it owns and must not touch, criteria, check commands, machine rules, no commit or push. Report: files changed, real command output, anything not done.
4. **Verifier** (`model: "sonnet"`, NEW agent, given criteria and file list only): reads the diff (`git diff -- <files>`; if not a git repo, snapshot the owned files before the builder starts and use `diff -u`), confirms nothing else changed, re-runs the check commands, returns PASS or FAIL with evidence. FAIL -> builder fixes via SendMessage, fresh verifier. Max 2 rounds, then stop and tell the user.
5. **Load gate before every heavy command:** `cat /proc/loadavg`, `free -m`. If load is above 12, available memory is below 6 GB or swap is above 50%: wait, tell the user, never pile on. Use `nice -n 10`, capped workers, a timeout, no watch mode.
6. Read the final diff yourself once. UI work: one Playwright check as in `jstack:sequential` Phase 4, with a screenshot saved to `$HOME/claude-code-works/<repo>/<task-name>/`.

## Rules and final response
Report only what you saw. No commit or push unless asked. Touch only your own processes and kill leftovers (check with `ps`). Final response: short summary (use `asd-ste100` if installed): what changed, files, check results with real counts. Add the standard `---` block only if there is something to list (scratch files, outputs, decisions).
