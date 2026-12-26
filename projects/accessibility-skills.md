# A11y Skills Collection

Category: LLM agent skills and capability extensions

## Purpose

An AGPL-3.0 collection of reusable Agent Skills derived from accessibility guidance. It offers component-specific instructions for design, implementation, and testing rather than a single automatic accessibility scanner.

## Best for

- Reviewing forms, navigation, and keyboard behavior in AI-generated web applications.
- Checking chart summaries, data-table alternatives, interaction, and export accessibility with the [Charts and Graphs skill](https://github.com/mgifford/accessibility-skills/blob/main/skills/charts-graphs/SKILL.md).
- Developing repeatable accessibility acceptance checks with [Manual Testing](https://github.com/mgifford/accessibility-skills/blob/main/skills/manual-testing/SKILL.md).

## Constraints and risks

- Instructions and automated scans cannot certify accessibility. Test actual user tasks with keyboard navigation and assistive technology.
- The repository includes scripts and separate automation workflows; inspect them and their dependencies before use. The chart-review guidance itself does not require a separate service.
- Review AGPL-3.0 terms before redistributing modified skill content. External references may have different licensing conditions.

## Alternatives

- [Impeccable](impeccable.md) for broader visual design and interface critique.
- The [study resources](../study-resources.md#chart-interpretation-and-critique) for chart literacy and interpretation rather than software accessibility.

## Deployment and operations

- Begin with a project-local, read-only review using a single relevant skill and a public test fixture. No installation or script execution is necessary to read the guidance.
- For testing, use a browser and the appropriate assistive technology; the optional CLI audit workflows use Playwright and axe. Review browser permissions, dependency downloads, test credentials, and any screenshot or data sharing. Do not send private application data to external tools without authorization.
- Record findings and verify fixes manually before release.

## Sources

- [Repository and AGPL-3.0 terms](https://github.com/mgifford/accessibility-skills)
- [Charts and Graphs SKILL.md](https://github.com/mgifford/accessibility-skills/blob/main/skills/charts-graphs/SKILL.md)

## Last reviewed

2026-12-23
