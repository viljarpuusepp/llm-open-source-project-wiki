# Microsoft SkillOpt

Category: LLM agent skills and capability extensions

## Purpose

SkillOpt is an MIT-licensed Python framework for improving an agent's written instructions without changing the model weights. An optimizer proposes edits based on scored task runs. The default research workflow checks edits against a validation set and saves the best skill text as `best_skill.md` for review.

## Best for

- Improving an existing skill for repeated, clearly scored tasks, such as checking chart captions or classifying public sample documents.
- Comparing a hand-written skill with an optimized version on the same model and test conditions.

## Constraints and risks

- Results depend on the examples and scoring criteria. Keep a final test set untouched by both editing and validation, and check for regressions before adoption.
- Replays require model calls and can consume API or subscription quota. Hosted backends may receive examples, traces, or excerpts. Use public or synthetic inputs for the first trial.
- SkillOpt-Sleep is a separate workflow that can mine local session history. Review and redact any task exports before using a real backend, inspect the runner and its tool permissions, and keep scheduled runs and automatic adoption off for an initial evaluation.

## Alternatives

- Manually revise the skill and rerun a small regression suite when the workflow is new or examples are scarce.
- Use the [Agent Skills format](open-agent-skills.md) to structure and share instructions; SkillOpt helps evaluate edits to those instructions.

## Deployment and operations

- Start with one project-local skill and synthetic examples. For a chart-caption skill, score whether each caption names the unit, period, and source without inventing evidence. Compare both versions on unseen examples and review the diff before replacing the original.
- The Python package requires Python 3.10+; model-driven research runs need a configured backend. Pin the version and confirm which features require the source checkout.
- Upstream also publishes a [SkillOpt-Sleep Agent Skill](https://github.com/microsoft/SkillOpt/blob/main/plugins/codex/skills/skillopt-sleep/SKILL.md) under the MIT-licensed repository. The documented Codex integration uses Python and the Codex CLI. Review it separately; the local mock backend makes no provider calls and does not demonstrate a real performance gain.

## Sources

- [Official repository](https://github.com/microsoft/SkillOpt) and [MIT license](https://github.com/microsoft/SkillOpt/blob/main/LICENSE)
- [Installation and backends](https://github.com/microsoft/SkillOpt/blob/main/docs/guide/installation.md)
- [Codex integration and privacy considerations](https://github.com/microsoft/SkillOpt/blob/main/plugins/codex/README.md)

## Last reviewed

2026-12-27
