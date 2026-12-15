# Teamwork evidence

Checked in December 2026. Tips in the skill that are not listed here come from practical experience or judgment, not from a study.

## Team size, context, and shared files

Claude Code's guide for agent teams suggests starting with three to five agents, giving enough context, avoiding shared files, and keeping step-by-step work in one session [1].

## Clear boundaries and long results

In Anthropic's research system, vague briefs made agents repeat each other's work. Saving results to files reduced lost detail and token use [2].

## Asking and checking

A study of 1,642 multi-agent runs, with older models, found failures from unclear roles, guessing instead of asking, and weak checking [3].

## Working language

- On a multilingual knowledge test, Opus 5.5 and Fable 5.2 scored at least 98% of their English score in most tested languages, including Korean, Japanese, and Chinese [4]. This does not measure agent-to-agent messages.
- In one study, forcing agents to pass messages in English lowered accuracy by 13 to 31 points [5]. It tested one small model, not Claude, in four languages.

## Sources

1. https://code.claude.com/docs/en/agent-teams
2. https://www.anthropic.com/engineering/multi-agent-research-system
3. https://arxiv.org/abs/2503.13657
4. https://platform.claude.com/docs/en/build-with-claude/multilingual-support
5. https://arxiv.org/abs/2609.15079
