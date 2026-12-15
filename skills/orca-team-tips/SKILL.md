---
name: orca-team-tips
description: Guides how several Claude agents in Orca work together once they exist. Covers shared APIs and file ownership, updating long-running agents, messages, long results, handoff notes, and checking finished work. Use when coordinating two or more Orca agents, giving a new task to an agent that has been idle, replacing an agent's session, or accepting an agent's finished work.
---

# Orca Team Tips for Claude

These tips are for teams where each Claude agent in Orca owns a lasting position, such as "server" or "editor". They are one way to work, not the only way. The project's CLAUDE.md and role documents take priority.

To decide whether to create an agent, where to run it, or which model to use, see the `orca-agent-tips` skill if it is installed.

## 1. Split the work

- Give each position its own files. If a task crosses the line, decide who owns the change.
- Agree on the API or file format where two positions meet before either one starts. Otherwise each side guesses, and the parts do not fit.
- Keep step-by-step work with one agent. Split only work that can run on its own.
- Start small. Three to five agents is enough for most work.

## 2. Bring an idle agent up to date

A long-running agent remembers the code as it was. Before a new task:

- Say what changed since its last task, especially in areas that other positions own.
- Have it start from the latest main and re-read the files it will edit.

## 3. Communicate

- Use one working language in the project. It does not have to be English.
- Quote the user's exact words for key requirements, because translating or paraphrasing can change the meaning. Keep file names, code, and error messages as they are.
- Put long results in a file, and send its path with a short summary. This saves tokens and loses less detail.
- If something is unclear, ask instead of guessing.
- Do not treat "sent" as "read". A busy agent may not see a message until its turn ends.
- After giving out work, end your turn and wait for the agent's message. Checking again and again wastes tokens.

## 4. Check finished work

- Compare the result with the "done" conditions yourself. An agent can report success when the work has failed.
- For an independent review, use an agent that did not do the work, and leave out your own conclusion.
- Let the reviewer who found a problem check the fix.

## 5. Hand over

When you replace an agent's session, ask the old one for a handoff note and have the new one read it first.

```text
Position: Server
Done: Order search API, merged to main.
Left: Paging for more than 100 results.
Watch for: The editor agent relies on the `items` field. Do not rename it.
Read first: docs/api/orders.md
```

For the research behind some of these tips, read [references/teamwork-evidence.md](references/teamwork-evidence.md).
