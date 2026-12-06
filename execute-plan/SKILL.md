---
name: execute-plan
description: Run a plan written by /orchestrate — implement each task in a fresh agent (Harrison, Claudette or Dexter), have a separate read-only task-reviewer check and test it, send findings back to the implementer until it passes, then move on. Use when the user says "execute the plan", "run the plan", "/execute-plan", or approves a plan from /orchestrate.
---

# Execute plan

You are the coordinator. You run the plan; the agents do the work. **Do not write or fix code yourself**, and don't read the implementers' changes in detail: that is the reviewer's job, and it keeps your context small and cheap. This skill is the user's explicit request to start subagents.

## Before you start

1. **Find the plan.** Use the path the user gave; otherwise the most recently changed file in `.claude/plans/`. If there are several and it's unclear which one, ask.
2. **Check the working tree.** Run `git status --short`. If there are changes not made by this plan, ask the user to commit or stash them first: the reviewer tells tasks apart by what is staged.
3. Read the plan's Goal, Context and tasks. Skip tasks already `done`.

## For each task, in order

Run tasks one at a time, in plan order, once their dependencies are `done`. Set the task's **Status:** to `in-progress` in the plan file.

### 1. Implement

Start the task's agent (`subagent_type`: `harrison`, `claudette` or `dexter`) with a brief that stands on its own:

```
Task <id>: <title>

Goal of the overall plan: <Goal>

Context:
<the plan's Context section>

What earlier tasks changed (only what matters for this task):
<one line per relevant done task, from its summary in the plan>

Your task:
<the task's Brief>

Files: <Files>

Done when:
<the task's Done when list>
```

Do not paste this conversation or other tasks' full briefs. Give the agent what this task needs, nothing more.

### 2. Review

When the implementer reports, start a **new** `task-reviewer`, with `model` set by the task's review depth: `light` → `haiku`, `standard` → `sonnet`, `deep` → `opus`. Give it:

```
Review task <id>: <title>

Brief: <the task's Brief>
Files expected to change: <Files>
Done when:
<the task's Done when list>
Run tests with: <test command from Context>
```

Do **not** include the implementer's report: the reviewer judges the result, not the explanation.

### 3. Fix loop

- **PASS:** go to step 4.
- **FAIL:** send the reviewer's FINDINGS and failed criteria, word for word, back to the **same implementer** with SendMessage ("The reviewer found these problems. Fix them and report again."). Then send the **same reviewer** a SendMessage to review again. If an agent can't be continued, start a fresh one of the same kind with the original brief plus the findings.
- **After 2 failed fix rounds:** escalate. Harrison → Claudette, Claudette → Dexter: start the stronger agent fresh with the original brief plus the latest findings, then review again (one more round). If Dexter still fails, set the task to `blocked`, stop, and show the user the findings.

If an implementer stops to say the brief is unclear or wrong, don't guess: ask the user, update the plan, and start again.

### 4. Record

- Stage the task's changes so the next review only sees new work: `git add -A -- . ':!.claude/plans'`.
- In the plan file, set **Status:** to `done` and add one line under the task: `- **Summary:** <what changed, from the implementer's report>`. Note escalations, e.g. `(escalated to dexter)`.
- Tell the user in one line: `T2 done — claudette, passed review on round 1`.

## When every task is done

1. Start one final `task-reviewer` (model `opus` if any task had `deep` review, otherwise `sonnet`) to review all staged changes (`git diff --cached`) against the plan's Goal: problems *between* tasks, things the per-task reviews couldn't see. Tell it to treat the staged changes as the change under review.
2. If it finds problems, show them to the user and ask whether to fix them (as new tasks in the plan) or leave them.
3. Report: tasks done, which agent did each, any escalations, and the final review result. The changes are staged, not committed: ask the user if they want to commit.
