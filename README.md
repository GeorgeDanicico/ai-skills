# ai-skills

Reusable [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) and [subagents](https://docs.claude.com/en/docs/claude-code/sub-agents).

## Agent team: `orchestrate` + `execute-plan` / `start-task`

Plan a coding task once, then have it implemented task by task. Each task goes to a fresh agent on the cheapest model that can do it, and a separate agent that didn't write the code reviews it.

| Piece | Kind | Role |
|---|---|---|
| `orchestrate` | skill | Splits the task into subtasks with "Done when" criteria, picks an implementer for each, writes `.claude/plans/<slug>.md`. Changes no code. |
| `execute-plan` | skill | Runs the plan: for each task, writes a brief, starts the implementer, starts Charley, sends findings back until it passes, stages the result. Ends with a review of the whole change. |
| `start-task` | skill | Runs **one** task, from a plan file (`T3`) or from a plan agreed in the conversation (`step 2`): fresh implementer, then Charley when the change warrants it (skipped only for small mechanical changes), same fix loop and escalation. Stages the result. |
| `harrison` | agent (Haiku) | Light implementer: mechanical, fully specified work. |
| `claudette` | agent (Sonnet) | Standard implementer: the default. |
| `dexter` | agent (Opus) | Deep implementer: hard or risky work, and escalations. |
| `charley` | agent (Opus, read-only) | Reviewer: checks each task against its criteria, runs the tests, returns PASS/FAIL with findings. Has no Edit or Write tools. |

How a task runs:

```
implementer ──▶ charley ──PASS──▶ stage changes, next task
     ▲               │
     └───findings────┘ FAIL (2 rounds, then escalate Harrison → Claudette → Dexter)
```

#### Install

```bash
cp -R orchestrate execute-plan start-task ~/.claude/skills/
```

```bash
mkdir -p ~/.claude/agents && cp agents/*.md ~/.claude/agents/
```

#### Use

```
/orchestrate add rate limiting to the public API     # writes the plan; review or edit it
/execute-plan                                         # runs the most recent plan
/execute-plan .claude/plans/rate-limiting.md          # or a specific one
/start-task T2                                        # or run one task at a time
/start-task step 3 with dexter --review               # a step of a plan discussed in chat, chosen agent, forced review
```

Start `/execute-plan` or `/start-task` with a clean working tree (staged changes from earlier tasks are fine): the reviewer tells tasks apart by what is staged. Nothing is committed; you decide at the end.

## Skills

### `interactive-topic-tutor`

Teaches one short topic (20 minutes max) from a topics file you provide: a clear explanation, a concrete worked example, a real company tech-blog post showing the idea in use, a common pitfall, then 2–3 questions to check your understanding. Where it helps, it builds small learning artifacts such as flashcards, step-through diagrams or mini quizzes. At the end it asks whether it can wrap up the session (a Markdown summary file) and mark the topic completed (if your file uses `- [ ]` checkboxes).

#### Install

1. Copy the folder into your personal skills directory (or a project's `.claude/skills/`):

   ```bash
   cp -R interactive-topic-tutor ~/.claude/skills/
   ```

2. Open `~/.claude/skills/interactive-topic-tutor/SKILL.md` and replace the placeholders:

   | Placeholder | Meaning | Example |
   |---|---|---|
   | `{{TOPICS_FILE}}` | Absolute path to your topics Markdown file | `/Users/me/Learning/kubernetes-topics.md` |
   | `{{NOTES_DIR}}` | Where wrap-up files are saved | `/Users/me/Learning/session-notes` |
   | `{{SUBJECT}}` | Short subject name | `Kubernetes` |

   Placeholders you leave unfilled have a fallback: the skill will ask for the topics file, save notes next to it in `session-notes/`, and infer the subject from the file title.

3. Optionally rename the folder and the `name:` field (e.g. `kubernetes-tutor`) if you want several tutors for different files.

#### Use

```
/interactive-topic-tutor               # suggests 3 unlocked topics (prerequisites done)
/interactive-topic-tutor topic 42      # teaches a specific topic
teach me the next topic                # natural language works too
```

#### Topics file format

Anything readable works, but this format gets the most out of the skill:

```markdown
# My subject

## 01. Area name
- [ ] 001. Topic title — the exact scope of the lesson.
- [x] 002. Already-learned topic — its scope.
```
