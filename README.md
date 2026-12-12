# jstack

Claude Code plugin: a plan-build-review-test pipeline (Opus plans and reviews, Sonnet builds and verifies, tests run behind a machine-load gate).

| Command | Use |
|---|---|
| `/jstack:start` | Router. Picks simple, sequential or parallel. |
| `/jstack:simple` | Small task (about 3 files, 50 lines): one builder, one verifier. |
| `/jstack:sequential` | Steps depend on each other. |
| `/jstack:parallel` | Independent chunks in isolated copies, up to 5 lanes. |
| `/jstack:pick-best` | Build N different versions, judge, keep the winner. |

State is kept in `jstack-plan.md` in the output folder, so a run can resume after `/clear`.

## Install
```
/plugin marketplace add xingjun1015/jstack
/plugin install jstack@jstack
```

## Optional extras
The workflow (plan, build, verify, review, test) needs nothing but Claude Code. These add polish, and each has a built-in fallback:

| Extra | Without it |
|---|---|
| `open-code-review-delegate` skill | An Opus reviewer reads the diff and returns findings. |
| `asd-ste100` skill | Plain short summary. |
| claude-artifacts tools | Report written to `<out>/report.md`. |
| `~/.claude/browser-recording-reference.js` | Playwright script written from the rules in the skill. |
| `codegraph_explore` | Read and Grep. |

## Notes
Skills write outputs to `$HOME/claude-code-works/<repo>/<task-name>/` and use a load gate tuned for a 16-core machine (load above 12, memory below 6 GB). Edit the skill text to suit yours.
