# skills

Category: LLM agent skills and capability extensions

## Purpose

The open `npx skills` CLI discovers, installs, updates, and manages Agent Skills for Codex and many other coding agents.

## Best for

- Installing a reviewed skill project-locally so it can be committed and shared with a team.
- Listing and updating an intentionally small set of skills from known sources.

## Constraints and risks

- Skills downloaded from registries or repositories are third-party supply-chain inputs; inspect their instructions and scripts before installation.
- The CLI can install globally or project-locally. Prefer project-local scope for reproducibility and easier review.
- Disable telemetry if that is required for the environment, using the project’s documented opt-out settings.

## Alternatives

- Copy a small, audited skill directory directly into the project.
- Write a custom skill using the Open Agent Skills format.

## Sources

- Repository: https://github.com/vercel-labs/skills
- Skills directory: https://skills.sh/

## Last reviewed

2026-08-11
