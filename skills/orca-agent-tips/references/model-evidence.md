# Model evidence

Checked in December 2026 for Opus 5.5 and Fable 5.2. Check again when a new model comes out.

## Contents

- Evidence by kind of work
- Model habits to watch for
- Tips for 3D work
- Sources

## Evidence by kind of work

| Work | Start with | Evidence |
|---|---|---|
| Clear coding tasks | Opus `medium` | Official guidance [1] |
| Security, reviews, tangled code | Opus `high` | Official: use `high` when checking matters [2] |
| Unclear bugs, architecture | Fable `high` | Official guidance [2] |
| 3D lead, hard shapes, final 3D check | Fable `high` | Official: Anthropic's best model for designing objects [3]. CAD test: Fable 83.5, Opus 65.3, both at `max` [4] |
| Simple, well-defined 3D parts | Opus `medium` | Suggestion only, to save cost |
| Research | Opus `medium` | Official test: no clear quality gap, and Opus cost less [5] |
| UI design | Opus `medium` | Suggestion only |
| Searching, simple cleanup | Opus `low` | Suggestion only |

Scores in [4] are Anthropic's own report.

## Model habits to watch for

- **Opus 5.5:** On long tasks it may stop to report before the work is done. For UI work, name the styles to avoid, or it falls back on a few default looks [6].
- **Fable 5.2:** At `xhigh` and `max` it may call subagents to check its own work [7].

## Tips for 3D work

- The CAD test is not a Blender or game-art test. No independent Blender comparison of Opus 5.5 and Fable 5.2 was found.
- In an independent Blender test of seven models, without Fable, joining rigid parts was a common failure [8]. Give exact sizes, positions, and contact points.
- Some models in that test said "done" when the result had failed. Check the real file, from several angles.

## Sources

1. https://platform.claude.com/docs/en/about-claude/models/choosing-a-model
2. https://code.claude.com/docs/en/model-config
3. https://www.anthropic.com/claude/fable
4. https://www.anthropic.com/claude-fable-and-mythos-5-2
5. https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence
6. https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5
7. https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2
8. https://arxiv.org/abs/2612.19785
