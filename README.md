# LLM-ready open-source project wiki

This is a Markdown-first knowledge base for choosing, comparing, and operating open-source software.

It is designed for people and LLMs to read. The files are the source of truth; no database, embedding model, or RAG service is required.

## Explore the wiki

- [Open-source project atlas](open-source-project-atlas.md) — discover reusable software by category and follow links to detailed project pages.
- [Study resources and public Agent Skills](study-resources.md) — practical learning exercises and reusable AI workflows.
- [Wiki maintenance SOP](prompts/wiki-update-sop.md) — keep the research current.
- [Browse the published wiki](https://viljarpuusepp.github.io/llm-open-source-project-wiki/) or [view its source on GitHub](https://github.com/viljarpuusepp/llm-open-source-project-wiki).

## Public-use disclaimer

This wiki is a research aid, not security, legal, financial, or deployment advice. Project status, licensing, security, pricing, and compatibility can change; verify them from official sources before making a decision. Listings are not endorsements.

## Reading order for Codex

1. Read `open-source-project-atlas.md` to identify likely candidates.
2. Read matching pages in `projects/` for details, trade-offs, and sources.
3. Read related records in `decisions/` before changing an agreed direction.
4. Research current facts only when this wiki is missing information or its review date is old.
5. Record a reusable result in the appropriate page, with sources and a review date.

## How to use this wiki with Codex

Describe the outcome you want, rather than asking Codex to design every component from scratch. For example:

> Read `open-source-project-atlas.md`. I need a low-cost client portal for a community organisation. Find the best existing open-source foundations, read their linked project pages, then check current official sources. Recommend whether to adopt, configure, extend, integrate, or use each only as reference.

Codex begins with the atlas, follows the links to the relevant fact sheets, and researches only the gaps or time-sensitive details. The result is a traceable shortlist of public-code foundations, trade-offs, and the smallest amount of new work needed to meet the specific need.

## Structure

- `open-source-project-atlas.md` — concise map of candidate software by problem.
- `projects/` — one focused page for every atlas candidate, with a stable fact-sheet format.
- `study-resources.md` — learning resources and companion public Agent Skills.
- `decisions/` — short records of decisions made, including context and trade-offs.
- `templates/` — consistent formats for new research and decisions.

## Chosen architecture

This wiki uses a **Markdown-first, direct-file architecture**:

1. `open-source-project-atlas.md` is the discovery index.
2. `projects/<project>.md` holds a small, structured fact sheet for each candidate.
3. `decisions/` records conclusions that affect a real deployment or operating choice.
4. An LLM reads the relevant files directly and uses normal file search. It should not infer that an unrecorded decision has been made.

This keeps content portable, reviewable in Git, and useful in Obsidian as well as Codex. RAG is an optional read-only layer over these files, never their replacement.

## How to maintain it

- Keep the atlas short; link out instead of putting all research into it.
- Use stable headings from the template so people and LLMs can scan pages predictably.
- Include official sources and `Last reviewed` dates.
- Do not overwrite a decision silently: add a new decision record when circumstances change.
- Review active choices every 3–6 months, and before deployment or a major upgrade.

Use `prompts/wiki-update-sop.md` as the repeatable prompt and procedure when updating this wiki.

GitHub Pages renders the same Markdown files from the default branch. The website updates automatically after changes are published to that branch; no separate copy of the atlas is needed.

## When to add RAG

Do not add RAG for this small Markdown wiki. Consider it when you accumulate many long pages, PDFs, scans, meeting notes, or other sources that are difficult to navigate through ordinary file search. If that happens, keep this folder as the canonical content and index a copy with Open WebUI, AnythingLLM, WeKnora, or RAGFlow.
