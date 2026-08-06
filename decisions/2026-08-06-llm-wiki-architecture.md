# Decision: Markdown-first LLM wiki

## Status

Accepted

## Date

2026-08-06

## Context

The wiki is intended to help an LLM find suitable open-source projects before it begins fresh web research. It needs to remain simple to maintain, portable, and readable by a person without depending on a hosted search system.

## Decision

Keep `open-source-project-atlas.md` as the concise discovery index and use one structured page per project in `projects/`. Treat these Markdown files as the canonical source. Use direct file reading and search for ordinary questions.

RAG or an LLM knowledge-base service may index a copy later, but it must not become the only copy or the editing surface.

## Consequences

- Codex can start with the atlas, then read only relevant project pages.
- Git history makes changes and decisions reviewable.
- Obsidian and other Markdown tools remain compatible.
- Project records need consistent headings and review dates.
- RAG becomes worthwhile only when the collection grows into many long, unstructured documents, PDFs, scans, or meeting notes.

## Review trigger

Revisit when direct file search stops finding relevant material reliably, or when the wiki gains a substantial document archive.
