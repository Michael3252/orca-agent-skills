# Orca Agent Tips for Claude

**English** | [한국어](README_ko.md)

A short Claude Code skill that helps Claude decide how to create other agents in Orca: where to run them, which model to use, and how much effort to set.

It contains tips, not strict rules. Your project's `CLAUDE.md` and role documents always take priority.

## Why

A session subagent usually inherits its parent's model and effort when you don't set them. In one of our projects, 12 of the subagents called by a Fable `xhigh` session also ran on Fable `xhigh`. Those 12 produced more than 1.1 million output tokens in four days.

This skill reminds Claude to choose these settings on purpose.

## What it covers

- Setting the model and effort every time
- Deciding whether a new agent is needed at all
- Choosing between three ways to run an agent
- The strengths of Opus 5.5 and Fable 5.2, by kind of work
- Writing a short, clear brief
- Common mistakes

### Three ways to run an agent

| Way | Best for | Main risk |
|---|---|---|
| Orca agent, new worktree | Independent features, risky changes | Needs a merge later |
| Orca agent, same worktree | One deliverable split into parts | Agents can overwrite each other |
| Session subagent | Short research, searches, reviews | Can inherit an expensive model |

## Install

You need Claude Code and Orca. The skill refers to Orca's `orca-cli` and `orchestration` skills for exact commands, so install those too.

**Windows (PowerShell)**

```powershell
git clone https://github.com/Michael3252/orca-agent-tips.git "$HOME\.claude\skills\orca-agent-tips"
```

**macOS / Linux**

```bash
git clone https://github.com/Michael3252/orca-agent-tips.git ~/.claude/skills/orca-agent-tips
```

This makes the skill available in all your projects. To use it in one project only, put the folder in that project's `.claude/skills/` instead.

If Claude doesn't see the skill, start a new session.

## Use

Claude can load the skill by itself when it is about to create an agent. You can also call it directly:

```text
/orca-agent-tips
```

A skill is guidance, so Claude may not always load or follow it. If you need a firm default for subagent models, set it in your Claude Code settings as well.

## Scope and limits

- **Claude only.** The model names, effort levels, and strengths do not apply to Codex, Gemini, or other agents.
- **Checked in December 2026** for Opus 5.5 and Fable 5.2. Check again when new models come out.
- **Mixed evidence.** The table of work types gives a source where one was found, and says "Suggestion only" where none was. Some scores are Anthropic's own reports.
- **Not benchmarked.** We have not measured how much this skill changes token use or quality.

## Files

| File | Contents |
|---|---|
| [`SKILL.md`](SKILL.md) | The skill, with its sources |
| `README.md` | This page |
| [`README_ko.md`](README_ko.md) | This page in Korean |
| [`LICENSE`](LICENSE) | MIT License |

## Contributing

Corrections and new findings are welcome. For claims about a model, please include a source and the model version.

---

This is an unofficial community project. It is not affiliated with Anthropic or Orca.
