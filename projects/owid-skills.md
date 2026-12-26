# Our World in Data skill

Category: LLM agent skills and capability extensions

## Purpose

Our World in Data publishes this CC BY 4.0 Agent Skill to help assistants discover its charts, explorers, and articles, retrieve the data and metadata behind charts, and link to or embed visualizations. Upstream documents support for Codex and Claude, among other hosts.

## Best for

- Finding public datasets for coursework, research, dashboards, and reproducible reports.
- Tracing a chart to its original data producer and checking what the indicator measures before comparing countries or periods.
- Recreating a published chart or embedding the original with attribution.

## Constraints and risks

- The skill's license is separate from the data's. Third-party datasets retain their own terms, and some charts have no data download. Confirm reuse rights and cite the original producer as well as OWID where appropriate.
- Results depend on the chart's coverage and filters. Check units, locations, dates, and missing values against the metadata rather than trusting an agent's summary.
- The skill uses public HTTPS endpoints and includes a usage tag on OWID URLs. Review what the agent sends in queries; keep private identifiers and unpublished data out of them. An embedded chart can also make a third-party request from the reader's browser.

## Alternatives

- Use OWID's chart download controls or [Chart Data API](https://docs.owid.io/projects/etl/api/) directly if you already know the chart or don't want to install a skill.
- Use [Vega-Altair](vega-altair.md) to create a chart from the retrieved data and [Quarto](quarto.md) to publish a reproducible report.

## Deployment and operations

- The skill consists of instructions and references, with no bundled runtime scripts. It needs a web-fetch capability but no OWID account or API key. Review the upstream files and permissions before enabling it in an agent.
- Start with one published chart. Save the source link, retrieval date, metadata, filters, and citation alongside your analysis so it can be reproduced later.
- See the [study exercise](../study-resources.md#find-and-cite-data-for-a-visualization-project) for a first use.

## Sources

- [Official repository](https://github.com/owid/skills) and [CC BY 4.0 license](https://github.com/owid/skills/blob/main/LICENSE)
- [Upstream SKILL.md](https://raw.githubusercontent.com/owid/skills/main/plugins/owid/skills/owid/SKILL.md)
- [Skill FAQ](https://github.com/owid/skills/blob/main/FAQ.md) and [OWID reuse and citation guidance](https://ourworldindata.org/faqs)

## Last reviewed

2026-12-24
