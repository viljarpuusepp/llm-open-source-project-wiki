# Kaval.AI

Category: Data, analytics, and AI-enabled apps

## Purpose

Apache-2.0 Python library for building typed, testable agentic workflows, chatbots, retrieval-augmented generation (RAG), and tool integrations. It supports model providers, Python and YAML workflow graphs, MCP servers, and a backoffice UI for inspecting runs.

## Best for

- A custom Python intelligence layer when a workflow needs structured outputs, validation, tests, and an audit trail rather than a visual workflow builder.
- Internal prototypes such as invoice classification and extraction review, evidence-backed research, or approval-gated client operations.
- Small, scoped assistants that use read-only or narrowly permissioned MCP tools.

## Constraints and risks

- This is an early-adoption candidate: the repository showed low public adoption and no published releases when reviewed. Pilot it before relying on it for a production-critical workflow.
- Treat LLM output as untrusted input: validate Pydantic output, enforce deterministic business rules, and require human approval before email, payment, record changes, or other consequential actions.
- RAG and run-observability data can contain client or financial information. Define retention, access control, export, deletion, and backup requirements before deployment.
- Review provider credentials, MCP-server permissions, package dependencies, upgrade procedure, and rollback plan before exposing an application publicly.

## Alternatives

- [Dify](dify.md) or [Flowise](flowise.md) for visual AI-app and agent-workflow construction.
- [Open WebUI](open-webui.md) for a self-hosted LLM chat interface and knowledge base.
- [n8n](n8n.md) for conventional integrations and deterministic automation; use Kaval.AI only for the AI reasoning and validation stage when needed.

## Deployment and operations

- Hosting approach: Containerize the Python service and run it on a VPS through Coolify or an equivalent deployment layer. Keep development and production credentials separate.
- Data location: Use SQLite only for small, single-instance prototypes; use PostgreSQL with pgvector where shared, persistent RAG data is justified.
- Backup needs: Back up workflow configuration, database volumes, and required document indexes with encrypted, tested backups. Do not depend on rebuilding indexes as the only recovery plan.
- Authentication: Put the backoffice and any application API behind authenticated access; grant MCP and provider credentials the least privilege needed.

## Sources

- Official repository: https://github.com/Kaval-AI/kavalai
- Official documentation: https://docs.kaval.ai/
- License: https://github.com/Kaval-AI/kavalai/blob/main/LICENSE.txt

## Last reviewed

2026-09-03
