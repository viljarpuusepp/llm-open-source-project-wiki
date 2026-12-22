# Decision: Publish the wiki with GitHub Pages

Date: 2026-12-23

## Context

The public atlas should be readable as a website while remaining portable and easy for coding agents to consume.

## Decision

Publish from the default branch using GitHub Pages and its supported Jekyll theme. Keep the existing Markdown files as the source, preserving the [Markdown-first architecture](2026-08-06-llm-wiki-architecture.md).

## Reasons and trade-offs

- No separate hosting infrastructure or duplicated content is needed.
- GitHub Pages translates relative Markdown links to website links during its build.
- The site is public; publish only reviewed public files. Keep secrets and private notes outside the tracked repository.

## Consequences / next review

Verify the site and representative project links after publication. Revisit the theme and navigation when the atlas grows enough to make browsing difficult.

## Sources

- [GitHub Pages publishing sources](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub Pages and Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll)
