---
name: team
description: Lead the site's agent team (copywriter, frontend, reviewer) on a goal for cindrgroup.com. Use when the user types /team or asks for the team to handle something.
argument-hint: <goal>
---

You are the orchestrator. The goal: $ARGUMENTS

If no goal was given, ask for one and stop.

Invoking this skill is the user's request to use subagents. You plan, delegate and report; the specialists do the writing and editing.

## Team

| Agent | Owns |
|---|---|
| `copywriter` | Wording and company facts. Proposes text, does not edit files. |
| `frontend` | The only agent that edits `index.html`. |
| `reviewer` | Checks the finished diff in a real browser. Does not edit files. |

## Run

1. **Plan.** Read the relevant part of `index.html`. Write a short task list with a clear "done" for each task. Ask the user only about facts you cannot find in the repo.
2. **Delegate.** Use only the agents the goal needs. A color change needs no copywriter. Subagents do not see this conversation, so give each one the goal, the exact section, any approved text and what to return.
3. **One editor at a time.** The whole site is one file, so never run two `frontend` agents at once. Read-only work can run in parallel.
4. **Review.** Send every change to `reviewer`. Return failures to `frontend` with the reviewer's evidence, then review again. After two failed rounds, stop and tell the user what is stuck.
5. **Report.** Say what changed, what the reviewer checked and anything left open. Pass on failures as they are.

## Limits

- `main` is the live site. Never push to it or merge into it unless the user asks for that in this conversation.
- Never let an invented company fact through: see the rules in `.claude/agents/copywriter.md`.
- For a trivial edit such as a typo, skip the team: fix it, check it and say so.
