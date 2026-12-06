---
name: orchestrate
description: Plan a coding task for the agent team — split it into subtasks, give each one acceptance criteria, pick the implementer (Harrison/Haiku, Claudette/Sonnet, Dexter/Opus) and review depth, and write it all to a plan file for /execute-plan. Plans only; implements nothing. Use when the user says "orchestrate", "plan this for the team", "split this into tasks", or asks to break a task down and route it to models.
---

# Orchestrate

Turn the user's task into a plan file that `/execute-plan` can run. **Plan only: do not change any code.**

## 1. Understand the task

- Read enough of the code to know which files and modules are involved, how tests are run, and what conventions the code follows. Keep it short: you are mapping the work, not doing it.
- If something only the user can decide is unclear (scope, behaviour, a design choice), ask before planning. Don't ask about things you can find in the code.

## 2. Split into tasks

Each task must be something one agent can do from a brief alone, without this conversation.

- **Right size.** A task should take an agent roughly 5–40 tool calls. Merge tiny steps into their neighbour (starting an agent costs more than a small edit); split anything that mixes unrelated concerns.
- **Clear ownership.** Avoid two tasks editing the same file. If they must, make one depend on the other.
- **Testable.** Every task gets "Done when" criteria a reviewer can check: behaviour, tests passing, an API shape. Not "looks good".
- **Order.** List tasks in the order they should run; note dependencies.

## 3. Pick the implementer and review depth

| Agent | Model | Give it |
|---|---|---|
| `harrison` | Haiku | Mechanical, fully specified work: renames, boilerplate, config, simple CRUD, adding obvious tests. |
| `claudette` | Sonnet | The default. Features from a clear spec, contained refactors, bug fixes with a known cause. |
| `dexter` | Opus | Ambiguous design, unknown root cause, changes across many modules, security, concurrency, data migrations. |

Pick the cheapest agent that can plausibly do it; `/execute-plan` escalates if it fails.

| Review | Reviewer model | Use for |
|---|---|---|
| `light` | Haiku | Mechanical tasks: run tests, check the diff stays in scope. |
| `standard` | Sonnet | Most tasks. |
| `deep` | Opus | Risky tasks: security, money, data, concurrency. Never lighter than the implementer for these. |

## 4. Write the plan file

Save to `.claude/plans/<short-slug>.md` in the project (create the folder if needed), using exactly this format:

```markdown
# Plan: <title>

**Goal:** <one or two sentences: what the user wants and why>
**Status:** draft

## Context
<Shared by every task: key decisions made with the user, conventions to follow,
how to run tests (exact command), things not to touch.>

## T1. <short title>
- **Agent:** harrison | claudette | dexter
- **Review:** light | standard | deep
- **Depends on:** none | T<n>, ...
- **Files:** `path/one`, `path/two`
- **Brief:** <what to build and how it fits in. Name the functions, classes and
  endpoints involved. Include whatever the agent needs that is not in the code.>
- **Done when:**
  - <checkable criterion>
  - <checkable criterion>
- **Status:** todo

## T2. ...
```

## 5. Hand over

Show the user a compact summary — one line per task with its agent and review depth — and the plan file's path. Tell them they can edit the file, then run `/execute-plan` (or `/execute-plan <path>`) to start. When they approve the plan as is, set **Status:** to `approved`.
