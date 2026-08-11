# Open Agent Skills

Category: LLM agent skills and capability extensions

## Purpose

An open specification for portable Agent Skills. A skill is a directory with a required `SKILL.md` file containing YAML frontmatter and Markdown instructions; it may also contain scripts, references, and assets.

## Best for

- Defining reusable project or organization workflows for Codex and compatible agents.
- Keeping instructions, checklists, and supporting resources version-controlled with a project.

## Constraints and risks

- The skill body may be loaded into an agent’s context; keep it focused and move detail into referenced files.
- Scripts and tools in a skill are executable supply-chain inputs. Review them and their permissions before use.
- Compatibility can vary across agents even when the basic format is shared.

## Alternatives

- `AGENTS.md` or repository documentation for simple, always-on project instructions.
- Model Context Protocol servers when the missing capability is an external tool or data connection rather than a repeatable procedure.

## Sources

- Specification: https://openagentskills.dev/docs/specification

## Last reviewed

2026-08-11
