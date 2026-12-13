---
name: start
description: "jstack:start - router for the plan-build-review-test pipeline. Reads the task, then runs jstack:simple (small, contained), jstack:sequential (steps depend on each other) or jstack:parallel (independent chunks). Never routes to pick-best. Use when the user types /jstack:start or asks to plan, build, review and test a task with this pipeline."
---

# jstack:start

The task is the skill args. If there are no args, take it from the conversation. If it is still unclear, ask one question.

## Pick the mode (simple, sequential or parallel only)
1. User named `simple`, `sequential` or `parallel` -> use it.
2. Otherwise spot-read the code (use `codegraph_explore` if `.codegraph/` exists and the tool is available) and split the task into chunks:
   - Small and contained: one area, at most about 5 files and 100 changed lines, no schema change, auth, money or security logic, nothing the user would want a written plan for -> `jstack:simple`.
   - Chunks need each other's output (schema before API before UI, one file feeds the next), or there is only one chunk and it is not small -> `jstack:sequential`.
   - Two or more chunks own disjoint files and need nothing from each other -> `jstack:parallel`. If only part of the task is independent, use `jstack:parallel`; its plan puts dependent chunks in later waves.
   - Unsure between sequential and parallel -> `jstack:sequential` (safer). Unsure whether it is small -> not small.
3. Never pick `jstack:pick-best`. If the user asks to compare alternative solutions, tell them to type `/jstack:pick-best`.
4. Tell the user the mode and the reason in one line. Invoke the chosen skill with the Skill tool and pass the task as args. Do not ask for approval of the mode.
