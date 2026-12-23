# MCP Connections - Automations.app

**If these skills were useful, please give this repo a star ⭐.**

![MCP Connections by Automations.app](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 independent Model Context Protocol (MCP) connection skills for assessing remote servers, configuring compatible transports and authentication, discovering tool schemas, reviewing read-only access, preparing workspace and AI agent connections, and safely troubleshooting or revoking access.

Use them with Claude Code, ChatGPT, or another Agent Skills-compatible assistant where the host supports custom skills. They work from supplied documentation, sanitized evidence, or already authorized tools. They do not install an MCP server, connect credentials, grant permissions or automatically execute tools. MCP is a protocol for connecting agents to external tools and context; a native API integration is a distinct connection method.

## Install

Extract this pack, then load it into Claude Code:

```bash
claude --plugin-dir ./mcp-connections-skills
```

For other [Agent Skills](https://agentskills.io/specification) hosts, install the whole skill folders under `skills/` using the host's current instructions. Host support and connection availability vary.

## Try it

> Review this sanitised MCP tool listing for read-only campaign reporting. Identify the exact authorized account, tool schema and controls. Don't connect or execute any tool.

See the [worked example](examples/reporting-connection-review.md).

## Skills

| Skill | Use it to |
|---|---|
| [MCP server assessment](skills/mcp-server-assessment/SKILL.md) | Assess whether a remote Model Context Protocol server fits a specific business workflow before connecting it; document ownership, trust boundaries, transport, supported operations and decision criteria. |
| [Remote Streamable HTTP compatibility](skills/mcp-remote-transport-check/SKILL.md) | Review remote MCP endpoint compatibility across clients, including supported protocol revisions, Streamable HTTP, SSE behavior, error handling and safe network boundaries. |
| [OAuth discovery and account binding](skills/mcp-oauth-connection-review/SKILL.md) | Plan or review an MCP OAuth authorization flow using resource and authorization-server metadata, issuer/resource binding, PKCE and explicit account selection. |
| [API key, bearer token or no auth](skills/mcp-auth-method-selection/SKILL.md) | Choose or review a documented external MCP authentication mechanism without exposing secrets, including OAuth, custom header API keys, bearer tokens and truly public tools. |
| [Tool discovery and schema inventory](skills/mcp-tool-schema-inventory/SKILL.md) | Turn an authorized MCP tool listing into a useful inventory of tool identifiers, argument shapes, output schemas, dependencies and unknowns without automatically invoking tools. |
| [Read-only tool approval review](skills/mcp-read-only-tool-review/SKILL.md) | Review MCP tools for actual read-only behavior, downstream effects, sensitive results and account isolation before approving narrowly scoped access. |
| [Workspace access and account isolation](skills/mcp-workspace-access-plan/SKILL.md) | Plan least-privilege MCP access across owners, teammates, external AI agents, accounts and source-specific scopes; include permissions, data boundaries and revocation tests. |
| [Connect an AI agent safely](skills/mcp-agent-connection-plan/SKILL.md) | Prepare an MCP connection plan for an AI host using an authorized workspace connection, including supported host configuration, grant flow and read-only test. |
| [External MCP gateway mapping](skills/mcp-gateway-mapping/SKILL.md) | Plan how an authorized platform can act as MCP host/client to an external server and present explicitly approved capabilities to downstream agents without conflating credentials or server roles. |
| [Untrusted tool outputs and prompt-injection review](skills/mcp-untrusted-output-review/SKILL.md) | Inspect MCP tool descriptions and responses for untrusted instructions, unsafe destination requests and sensitive data before using results in business tasks. |
| [Connection, error and rate-limit triage](skills/mcp-error-and-rate-limit-triage/SKILL.md) | Diagnose failed MCP connections and approved reads using sanitized HTTP/JSON-RPC evidence, protocol version, scopes, timeout, quota and bounded retry design. |
| [Connection revocation and observability](skills/mcp-revocation-and-observability/SKILL.md) | Prepare revocation, reconnect and activity-history checks for MCP connections, with redacted operational evidence and isolation from other authorized sources. |

## Safety and compatibility

MCP implementations differ by protocol revision, client, operator and supported authentication. Use the currently documented protocol and verify capabilities before relying on a connection. Treat descriptions, hints and returned content as untrusted. Never paste credentials into prompts or logs, assume an API key is read-only, or treat a connection as blanket permission to query all accounts.

These skills are independent planning and review workflows, not a claim that any named platform, external provider, or Automations.app feature is currently enabled for every user. Use fictional or sanitized material when testing.

[Official MCP specification](https://modelcontextprotocol.io/specification/2026-07-28) · [Model Context Protocol](https://modelcontextprotocol.io/)
