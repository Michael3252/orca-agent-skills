# Orca Agent Skills for Claude

**English** | [한국어](README_ko.md)

Two short Claude Code skills for working with agents in Orca. Install one or both.

| Skill | What it helps with |
|---|---|
| [`orca-agent-tips`](skills/orca-agent-tips/SKILL.md) | Creating agents: when, where, and with which model and effort |
| [`orca-team-tips`](skills/orca-team-tips/SKILL.md) | Running several agents as a team: shared work, messages, checks, and handoffs |

If you already have your own way of running a team, install only `orca-agent-tips`.

They contain tips, not strict rules. Your project's `CLAUDE.md` and role documents always take priority.

## Why

These skills help Claude create agents clearly and efficiently: only when they are needed, in the right place, and with a model and effort level that fit the work. They also help those agents work together.

## What they cover

**`orca-agent-tips`**

- Creating agents by position, not by task, and reusing them
- Choosing between three ways to run an agent
- Choosing a model and effort level by kind of work
- Writing the prompt: one template for the position, one for each task

**`orca-team-tips`**

- Dividing files and agreeing on shared APIs
- Bringing an idle agent up to date
- Messages, languages, and long results
- Checking finished work and handing over

### Three ways to run an agent

| Way | Best for | Main risk |
|---|---|---|
| Orca agent, new worktree | Independent features, risky changes | Needs a merge later |
| Orca agent, same worktree | One deliverable split into parts | Agents can overwrite each other |
| Session subagent | Short research, searches, reviews | Can inherit an expensive model |

## Install

You need Claude Code and Orca. The skills refer to Orca's `orca-cli` and `orchestration` skills for exact commands, so install those too.

**Windows (PowerShell)**

```powershell
git clone https://github.com/Michael3252/orca-agent-skills.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force orca-agent-skills\skills\* "$HOME\.claude\skills\"
```

**macOS / Linux**

```bash
git clone https://github.com/Michael3252/orca-agent-skills.git
mkdir -p ~/.claude/skills
cp -r orca-agent-skills/skills/* ~/.claude/skills/
```

These commands install both skills for all your projects. To install only one, copy just that folder from `skills/`. To use them in one project only, copy into that project's `.claude/skills/` instead.

To update, run `git pull` in the cloned folder and copy again.

If Claude doesn't see the skills, start a new session.

## Use

Claude can load the skills by itself when they fit the work. You can also call them directly:

```text
/orca-agent-tips
/orca-team-tips
```

A skill is guidance, so Claude may not always load or follow it. If you need a firm default for subagent models, set it in your Claude Code settings as well.

## Scope and limits

- **Claude only.** The model names, effort levels, and strengths do not apply to Codex, Gemini, or other agents.
- **Checked in December 2026** for Opus 5.5 and Fable 5.2. Check again when new models come out.
- **Mixed evidence.** [`model-evidence.md`](skills/orca-agent-tips/references/model-evidence.md) gives a source where one was found, and says "Suggestion only" where none was. Some scores are Anthropic's own reports.
- **Not benchmarked.** We have not measured how much these skills change token use or quality.

## Files

```text
orca-agent-skills/
├── skills/
│   ├── orca-agent-tips/
│   │   ├── SKILL.md
│   │   └── references/model-evidence.md
│   └── orca-team-tips/
│       ├── SKILL.md
│       └── references/teamwork-evidence.md
├── README.md
├── README_ko.md
└── LICENSE
```

The `references` files hold the evidence, limits, and sources.

## Contributing

Corrections and new findings are welcome. For claims about a model, please include a source and the model version.

---

This is an unofficial community project. It is not affiliated with Anthropic or Orca.
