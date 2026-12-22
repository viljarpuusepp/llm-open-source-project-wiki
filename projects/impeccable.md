# Impeccable

Category: LLM agent skills and capability extensions

## Purpose

Apache-2.0 design toolkit for coding agents, including Codex. It provides workflows for shaping and refining user interfaces, reviewing usability, and auditing implementation quality.

## Best for

- Creating distinctive, brand-specific websites rather than repeating generic AI-generated landing page layouts.
- Reviewing hierarchy, typography, spacing, responsiveness and accessibility in existing web apps.
- Recording reusable design decisions for consistency across screens.

## Constraints and risks

- Automated pattern detection is heuristic and cannot establish design quality or accessibility compliance by itself.
- Review the installer, engine binaries, lifecycle hooks and network behavior. The upstream project documents optional telemetry, update checks, and remote design catalog access.
- The engine may download on first use; review the version and permissions before execution. The automatic scan and live editing features are web-oriented.

## Alternatives

- [avoid-ai-design](avoid-ai-design.md) for a narrower, lower-dependency design review.

## Deployment and operations

- Start with a pinned, project-local skill and manual critique. Avoid enabling automatic hooks until reviewed. Node is needed for the npx installer; the execution engine is a separate binary.
- Preserve the existing brand and functionality. Review the rendered result at mobile and desktop sizes and test keyboard navigation before accepting edits.

## Sources

- [Repository and license](https://github.com/pbakaus/impeccable)
- [Codex SKILL.md](https://github.com/pbakaus/impeccable/blob/main/.agents/skills/impeccable/SKILL.md)
- [Official documentation](https://impeccable.style/docs/)

## Last reviewed

2026-12-21
