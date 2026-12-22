# avoid-ai-design

Category: LLM agent skills and capability extensions

## Purpose

MIT-licensed frontend review skill that looks for repetitive AI design conventions and helps tailor an interface to its actual subject and users.

## Best for

- Auditing an existing AI-built website or app before publishing it.
- Identifying formulaic layouts, repetitive decorative components, or superficial styling that does not support the task.

## Constraints and risks

- Smaller community project; independently verify its findings. Common patterns are not automatically wrong.
- The optional source scanner requires Node 18 or newer. Review the scanner and any optional hook before running them.
- Its default workflow includes rewriting. Explicitly select detect mode for a review without source edits.

## Alternatives

- [Impeccable](impeccable.md) for broader design direction and technical audits.

## Deployment and operations

- Start with the skill instructions and a screenshot-based review of one screen. Review its references before selecting any changes.
- Keep the review within the project, preserve working functionality and approved brand assets, and check responsive and keyboard behavior after any later redesign.

## Sources

- [Repository and license](https://github.com/funboy322/avoid-ai-design)
- [SKILL.md](https://github.com/funboy322/avoid-ai-design/blob/main/SKILL.md)

## Last reviewed

2026-12-21
