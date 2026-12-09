# Quarto

Category: Data, analytics, and AI-enabled apps

## Purpose

Quarto is an MIT-licensed publishing tool built on Pandoc. It combines Markdown, executed code, and generated figures in reproducible reports and presentations. It integrates with Jupyter and knitr, among other execution engines.

## Best for

- Turning a Python or R analysis into a standalone report or presentation without maintaining a dashboard server.
- Keeping the narrative and the code that generates the charts together, so both can be revised and reviewed in Git.

## Constraints and risks

- Rendering can execute code. Review unfamiliar documents and extensions before running them, and use only data approved for the intended audience. Hiding a code cell does not make its outputs private.
- Pin the toolchain and analysis dependencies for reproducibility. Test the final output format early, especially if interactive charts also need a static equivalent.

## Alternatives

- [Typst](typst.md) for precise document layout when the charts are already generated. Quarto can also use Typst for PDF output.
- [Metabase](metabase.md) for shared, ongoing exploration of live data rather than a versioned report.

## Deployment and operations

- Start locally with one `.qmd` report, one chart, and an HTML render. Verify that it renders from a clean environment before expanding or sharing it.
- Keep sources and dependency definitions under version control. Keep credentials and private datasets outside the repository and inspect rendered files before sharing.

## Sources

- [Official repository and license](https://github.com/quarto-dev/quarto-cli)
- [Getting started](https://quarto.org/docs/get-started/)

## Last reviewed

2026-12-09
