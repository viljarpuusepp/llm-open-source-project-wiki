# MCP Servers

Category: LLM agent skills and capability extensions

## Purpose

Official Model Context Protocol server examples that let an LLM client access external tools and data through a standard interface.

## Best for

- Adding a deliberately scoped integration to files, Git, GitHub, databases, or another external system.
- Building an LLM application that needs live tools rather than only written instructions.

## Constraints and risks

- An MCP server can expose sensitive data or actions. Use least-privilege credentials, narrow allowed paths and operations, and avoid broad production access.
- Treat tokens and connection strings as secrets; keep them out of repository files and logs.
- A skill explains how to work; an MCP server grants tool access. Use the smaller mechanism that solves the need.

## Alternatives

- Agent Skills for repeatable instructions without an external integration.
- A project API or automation webhook when an agent does not need direct interactive tool access.

## Sources

- Repository: https://github.com/modelcontextprotocol/servers
- Protocol documentation: https://modelcontextprotocol.io/

## Last reviewed

2026-08-11
