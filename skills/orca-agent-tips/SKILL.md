---
name: orca-agent-tips
description: Guides how to create, reuse, and close Claude agents in Orca. Covers positions, worktrees, session subagents, model and effort choice, and how to write the prompt. Use before starting an Orca agent or worker, calling a session subagent (Agent tool), choosing a model or effort level for another agent, or cleaning up idle agents.
---

# Orca Agent Tips for Claude

These are tips for Claude models in Claude Code and Orca, not strict rules. Adapt them to the work. The project's CLAUDE.md and role documents take priority.
For exact commands, use the `orca-cli` and `orchestration` skills. For running several agents as a team, see the `orca-team-tips` skill if it is installed.

## Before you create an agent

- [ ] A few searches or file reads will not finish the job
- [ ] No existing position already owns this work
- [ ] The place is chosen: new worktree, same worktree, or session subagent
- [ ] Model and effort are both set
- [ ] The prompt covers the position (role, limits, what to read) and the task (goal, background, files, "done" conditions, report)

## 1. Hire for positions, not tasks

Create an agent for a lasting area of work, such as "server" or "editor", not for a single ticket. It already knows the area, and finished agents do not pile up.

- Give new work to the agent that already owns that area.
- Name agents by position. Put task IDs in branches and prompts.
- Give each position one task at a time, and queue the rest.
- Start each new task on a fresh branch from the latest main, unless it continues unmerged work.
- Add a position only when the work will keep coming or has to run in parallel. Every extra agent costs tokens.

**Use a fresh agent, then close it, for:**

- Independent reviews, so earlier conclusions do not bias the result. The same reviewer can check the fixes.
- One-off work that no position owns.

**Replace the session, keep the position.** When the conversation gets too long, or the work needs a different model or effort, ask for a short handoff note: what is done, what is left, and what to watch for. Start a new session that reads the note first.

**Before closing an agent,** you must check that its work is committed and pushed, and that its findings are written down. Removing a worktree can delete anything that exists only there.

## 2. Choose where the agent runs

| | Use it when | Strength | Watch for |
|---|---|---|---|
| **Orca agent, new worktree** | The work is independent, risky, or may touch the same files as another agent | Files are separate, and a branch is easy to review or drop | Needs a merge later, and the folder may need its own setup |
| **Orca agent, same worktree** | Agents build parts of one deliverable, and no files overlap | Everyone sees saved files at once, with no merge | Agents can overwrite each other. Give each one its own files, and let only one commit |
| **Session subagent** | You only need a short result, such as a search or a quick check | Keeps your own context small | Hard for the user to watch, and can inherit an expensive model |

If the project forbids session subagents, use an Orca agent.

## 3. Choose the model and effort

Set both every time. A session subagent usually inherits its parent's settings when you leave them out, so a Fable `xhigh` session can fill up with Fable `xhigh` subagents.

- **Opus** is the default for most work.
- **Fable** is for problems that are unclear or very long, and for demanding 3D design. Its API price is about twice that of Opus, so "this work is important" is not enough of a reason.

These are suggested starting points, not rules. Choose differently when the work, the budget, or the user's preference calls for it.

| Work | Start with |
|---|---|
| Searching, simple cleanup | Opus `low` |
| Clear coding tasks, research, UI design | Opus `medium` |
| Simple, well-defined 3D parts | Opus `medium` |
| Security, reviews, tangled code | Opus `high` |
| Unclear bugs, architecture | Fable `high` |
| 3D lead, hard shapes, final 3D check | Fable `high` |

- If the result falls short, go up one level at a time.
- Unless the user has already agreed, ask before starting a new Fable agent or using `max`, because both can raise the cost sharply.

For the sources and limits behind this table, or for 3D work, read [references/model-evidence.md](references/model-evidence.md).

## 4. Write the prompt

The new agent has not seen your conversation. Write down what you know and it does not.

**When you create the agent: the position**

```text
Role: You own the server: login, API, and database.
Do not change: Anything in `web/`. The editor agent owns it.
Read first: CLAUDE.md, docs/api.md
Report to: The PM, when a task is done or you are blocked.
```

**Each time you give it work: the task**

```text
Goal: Add search to the order API.
Background: Users cannot find old orders.
Files: Only `server/orders/`.
Done when: Searching by order number works, and all tests pass.
Report: What changed, the test results, and anything left undone.
```

For the first task, or for a one-off agent, send both together. After you replace a session, send the position again.

- Describe what the role owns, not how talented it is. "You own the server" helps more than "You are a world-class engineer".
- Explain why when a rule is not obvious. The agent can then handle cases you did not list.
- Point to existing documents instead of copying them.
- For a review, leave out your own conclusion, so the reviewer can reach its own.

## 5. Common mistakes

- Creating a new agent for every ticket, then leaving finished agents open.
- Giving the same file to two agents.
- Telling an agent in a new worktree to read files that are not committed yet.
- Putting a long prompt directly on the command line. Quotes can break it, so pass a file.
