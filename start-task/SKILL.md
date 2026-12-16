---
name: start-task
description: Start one task from a plan discussed earlier — a task in a /orchestrate plan file (e.g. "T3") or a step of a plan agreed in this conversation — by handing it to a fresh implementer agent (Harrison, Claudette or Dexter), then, when the change warrants it, having Charley, a separate read-only reviewer on Opus, check and test it, with findings sent back until it passes. Use when the user says "/start-task X", "start task X", "do step X of the plan", or "run task X in a fresh agent".
---

# Start task

You are the coordinator for **one** task. A fresh agent does the work; a different agent reviews it when needed. **Do not write or fix code yourself**, and don't read the implementer's changes in detail: that is the reviewer's job. This skill is the user's explicit request to start subagents.

The argument names the task: an id (`T3`, `3`), a title or part of one (`rate limiter`), or a step of a plan in this conversation (`step 2`). It may also carry options:

| Option | Effect |
|---|---|
| `with harrison` / `with claudette` / `with dexter` | Use this implementer instead of the plan's choice. |
| `--review` | Always review. |
| `--no-review` | Never review. |
| `from <path>` | Use this plan file. |

## 1. Find the task

Look in this order and stop at the first match:

1. **A plan file.** The path given with `from`, otherwise the most recently changed file in `.claude/plans/`. Match the argument against task ids and titles.
2. **A plan in this conversation**: a plan the user approved (plan mode, an earlier `/orchestrate` summary, or a numbered list of steps you agreed on). Match the argument against its steps.

If nothing matches, or several tasks match and it's unclear which one, ask. If the task depends on others that aren't done, say which and ask whether to go ahead anyway.

## 2. Check the working tree

Run `git status --short`.

- **Staged changes** are earlier tasks' work: fine, leave them.
- **Unstaged or untracked changes** would be mixed up with this task's work and the reviewer couldn't tell them apart. Ask the user to commit, stash or stage them first.

## 3. Write the brief

The implementer starts with no memory of this conversation, so the brief must stand on its own:

```
Task <id>: <title>

Goal of the overall plan: <the plan's Goal, in one or two sentences>

Context:
<conventions to follow, how to run tests (exact command), decisions made with
the user, things not to touch — from the plan's Context or from this conversation>

What earlier tasks changed (only what matters for this task):
<one line per relevant done task, or "none">

Your task:
<what to build and how it fits in; name the functions, classes and endpoints>

Files: <files to change>

Done when:
<checkable criteria>
```

From a plan file, copy the task's Brief, Files and Done when. From a conversation plan, write them yourself from what was agreed, and if the step has no checkable "Done when", write two to four criteria a reviewer could verify (behaviour, tests passing, an API shape). Don't paste the conversation.

## 4. Implement

Pick the agent: the `with` option if given; else the task's **Agent:** field; else the cheapest that fits:

| Agent | Model | Give it |
|---|---|---|
| `harrison` | Haiku | Mechanical, fully specified work: renames, boilerplate, config, simple tests. |
| `claudette` | Sonnet | The default. Features from a clear spec, contained refactors, bug fixes with a known cause. |
| `dexter` | Opus | Ambiguous design, unknown root cause, many modules, security, concurrency, data migrations. |

In a plan file, set the task's **Status:** to `in-progress`. Start the agent with the brief and tell the user in one line which agent is on which task.

If the implementer stops to say the brief is unclear or wrong, don't guess: ask the user, fix the brief (and the plan file), and start a fresh agent.

## 5. Decide whether to review

Run `git status --short` and `git diff --stat` to see the size of the change (not its content).

- `--review` → review. `--no-review` → skip.
- Otherwise **review** if any of these hold: the implementer was Claudette or Dexter; the change touches more than ~3 files or ~50 lines; it touches logic (not only docs, comments, config values or renames); the implementer reported failing tests, skipped criteria or doubts.
- **Skip** only for small mechanical changes that the implementer reports as tested and complete. Say in one line why you skipped.

## 6. Review and fix loop

Start a **new** `charley` (don't override its model):

```
Review task <id>: <title>

Brief: <the brief's "Your task" section>
Files expected to change: <Files>
Done when:
<criteria>
Run tests with: <test command>
```

Do **not** include the implementer's report: the reviewer judges the result, not the explanation.

- **PASS:** go to step 7.
- **FAIL:** send the reviewer's FINDINGS and failed criteria, word for word, to the **same implementer** with SendMessage ("The reviewer found these problems. Fix them and report again."), then ask the **same reviewer** with SendMessage to review again. If an agent can't be continued, start a fresh one of the same kind with the brief plus the findings.
- **After 2 failed fix rounds:** escalate Harrison → Claudette → Dexter: start the stronger agent fresh with the brief plus the latest findings, then review again (one more round). If Dexter still fails, stop and show the user the findings. In a plan file, set the task to `blocked`.

## 7. Finish

- Stage the task's changes so the next task's review only sees new work: `git add -A -- . ':!.claude/plans'`.
- In a plan file, set the task's **Status:** to `done` and add `- **Summary:** <what changed>` under it, noting escalations, e.g. `(escalated to dexter)`.
- Report to the user: what changed (from the implementer's report), which agent did it, the review result (`passed on round 1`, `skipped: one-line config change`, or the open findings), and the next task in the plan, if any, as `/start-task <id>`.

Nothing is committed. Don't ask about committing after every task; ask only when it was the plan's last task.
