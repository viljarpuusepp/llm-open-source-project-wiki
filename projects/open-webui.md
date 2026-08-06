# Open WebUI

## Purpose

Open WebUI is a self-hosted interface for working with LLMs and a document knowledge base. It can either inject an entire small document into a chat or retrieve relevant chunks from a larger collection using RAG.

## Best for

- An optional private chat interface over this Markdown wiki and other documents.
- Asking questions across a growing collection without making the wiki dependent on a proprietary service.
- A Docker deployment alongside existing self-hosted services.

## Constraints and risks

- RAG adds extraction, chunking, embedding, index, and answer-quality maintenance.
- Do not make the vector index the only copy of knowledge: preserve the Markdown and original documents.
- Access controls and model-provider settings need deliberate configuration before sharing sensitive information.

## Alternatives

- AnythingLLM — simpler workspace-oriented knowledge/chat application.
- WeKnora — LLM knowledge platform explicitly including a self-maintaining wiki.
- RAGFlow — stronger fit for complex and document-heavy RAG.

## Deployment and operations

- Hosting approach: Docker container, optionally through Coolify.
- Data location: persistent volume for configuration and knowledge-base data.
- Backup needs: back up the persistent volume; preserve the Markdown wiki separately in Git or another backup target.
- Authentication: enable authentication before exposing it outside a private network.

## Sources

- Official documentation: https://docs.openwebui.com/features/workspace/knowledge/
- Repository: https://github.com/open-webui/open-webui

## Last reviewed

2026-08-06
