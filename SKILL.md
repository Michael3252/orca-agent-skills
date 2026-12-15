---
name: orca-agent-tips
description: Short tips for creating other Claude agents in Orca. Read before starting an Orca agent or worker, adding an agent to an existing worktree, calling a session subagent (Agent tool), or choosing a model and effort level for any of them.
---

# Orca Agent Tips for Claude

**Scope:** These tips are for Claude models in Claude Code and Orca. Model names, effort levels, and strengths here do not apply to Codex, Gemini, or other agents.
**Checked:** December 2026, for Opus 5.5 and Fable 5.2. Check again when a new model comes out.

These are tips, not strict rules. The project's CLAUDE.md and role documents take priority.
For exact commands, use the `orca-cli` and `orchestration` skills.

## 1. Always set the model and the effort

A session subagent usually inherits its parent's model and effort when you leave them out.
A Fable `xhigh` session that calls subagents without these settings can fill up with Fable `xhigh` subagents and waste many tokens.

- Orca worker: pass both `--model` and `--effort`.
- Session subagent: set both `model` and `effort` in the call.

## 2. Hire for positions, not tasks

Create an agent for a lasting area of work, such as "server" or "editor", not for a single ticket.

- Give new work to the agent that already owns that area.
- Name agents by position. Put task IDs in branches and briefs.
- Give each position one task at a time, and queue the rest.
- Start each new task on a fresh branch from the latest main, unless it continues unmerged work.
- Add a position only when the work will keep coming or must run in parallel. Every extra agent costs tokens.

**Exceptions: use a fresh agent, then close it**

- Independent reviews, so earlier conclusions do not bias the result. The same reviewer can check the fixes.
- One-off work that no position owns.

If a few searches or file reads will finish the job, skip the agent and do it yourself.

**Replace the session, keep the position**

When the conversation gets too long, or the work needs a different model or effort, ask for a short handoff note: what is done, what is left, and what to watch for. Start a new session that reads the note first.

Before closing an agent, check that its work is committed and pushed, and that its findings are written down.

## 3. Choose where the agent runs

| | A. Orca agent, new worktree | B. Orca agent, same worktree | C. Session subagent |
|---|---|---|---|
| In short | Safe and separate | Close teamwork | Light errand |
| Files and branch | Its own | Shared with the other agents there | Usually shared with the parent |
| User can watch and talk to it | Yes | Yes | Usually only through the parent |
| Best for | Independent features, risky changes | One deliverable split into parts | Short research, searches, reviews |

### A. Orca agent in a new worktree

- **Strengths:** Agents cannot overwrite each other's files. Each change is easy to review on its own, and easy to drop: just don't merge the branch.
- **Costs:** The branch must be merged later. The new folder may need its own setup, which is slow for large projects such as Unity.

### B. Orca agent in the same worktree

- **Strengths:** Everyone sees saved files at once, with no merge. The folder is already set up. A lead agent can inspect and fix all the parts in one place.
- **Costs:** Agents can overwrite each other, and it is harder to tell who changed what.
- **Tip:** Give each agent its own files, and let only one agent commit.

### C. Session subagent

- **Strengths:** It reads a lot and returns a short result, so the parent's context stays small. The result comes straight back to the parent. Good for several lookups in parallel.
- **Costs:** It is hard for the user to watch or step in, and it easily inherits an expensive model.

### Quick choice

1. You only need a short result: **C**
2. It may touch the same files as another agent, or should be merged separately: **A**
3. It is one part of a shared deliverable, and no files overlap: **B**

If the project forbids session subagents, use A or B.

## 4. Know the models

**Opus 5.5: the default.** Anthropic recommends starting here for most coding and knowledge work.
- Good at: everyday coding, large refactors, code review, reading screenshots and diagrams.
- Watch for: on long tasks it may stop to report before the work is done.

**Fable 5.2: the specialist.** Anthropic recommends it for the most ambitious, open-ended technical work.
- Good at: very long tasks, unclear root causes, architecture decisions, 3D and hardware design.
- Watch for: its API price is twice that of Opus. At `xhigh` and `max` it may call subagents to check its own work.

Use Fable when the problem is unclear, very long, or in an area where it has a clear lead. "This work is important" is not enough.

### By kind of work

The starting points are suggestions. The last column shows what supports them.

| Work | Start with | Evidence |
|---|---|---|
| Clear coding tasks | Opus `medium` | Official guidance [1] |
| Security, reviews, tangled code | Opus `high` | Official: use `high` when checking matters [2] |
| Unclear bugs, architecture | Fable `high` | Official guidance [2] |
| 3D modeling: lead, hard shapes, final check | Fable `high` | Official: Anthropic's best model for designing objects [3]. CAD test: Fable 83.5, Opus 65.3, both at `max` [4] |
| 3D modeling: simple, well-defined parts | Opus `medium` | Suggestion only, to save cost |
| Research | Opus `medium` | Official test: no clear quality gap, and Opus cost less [5] |
| UI and web design | Opus `medium` | Suggestion only. Name the styles to avoid, or it falls back on a few default looks [6] |
| Searching, simple cleanup | Opus `low` | Suggestion only |

- If the result falls short, go up one level at a time.
- Ask the user before starting a new Fable agent or using `max`.

### Extra tips for 3D work

- The CAD test is not a Blender or game-art test. No independent Blender comparison of Opus 5.5 and Fable 5.2 was found.
- In an independent Blender test of seven models, without Fable, joining rigid parts was a common failure [7]. Give exact sizes, positions, and contact points.
- Some models in that test said "done" when the result had failed. Check the real file, from several angles.

### Sources

1. https://platform.claude.com/docs/en/about-claude/models/choosing-a-model
2. https://code.claude.com/docs/en/model-config
3. https://www.anthropic.com/claude/fable
4. https://www.anthropic.com/claude-fable-and-mythos-5-2 (Anthropic's own report)
5. https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence
6. https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5
7. https://arxiv.org/abs/2612.19785 (BlenderArena)

## 5. Keep the brief short and clear

Include the goal, the files it may change, what "done" means, and what to report back.
For a review, do not tell the agent your own conclusion.

## 6. Common mistakes

- Creating a new agent for every ticket, then leaving finished agents open.
- Giving the same file to two agents.
- Telling an agent in a new worktree to read files that are not committed yet.
- Putting a long brief directly on the command line. Quotes can break it, so pass a file.
- Treating "sent" as "read".
- Checking again and again whether a worker is done. End your turn and wait for its message.
