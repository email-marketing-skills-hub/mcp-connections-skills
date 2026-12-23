---
name: mcp-gateway-mapping
description: "Plan how an authorized platform can act as MCP host/client to an external server and present explicitly approved capabilities to downstream agents without conflating credentials or server roles."
---

# External MCP gateway mapping

Use only user-provided, sanitized records or tools and records already explicitly authorized for this task. This workflow prepares an assessment or plan; it does not itself grant access or install, connect or change any live system. Check documented current protocol and provider/client availability before any authorized execution.

## Workflow

1. Sketch trust boundaries: provider data and external MCP server, intermediary as separate MCP client, intermediary as MCP server to agents, and AI host. Document native API adapters separately; they do not gain MCP authorization merely by being exposed through a gateway.
2. Review separate grants for user→intermediary provider connection and agent→workspace intermediary access. Never forward downstream agent bearer tokens to unrelated external endpoints. Scope upstream credentials to the approved workspace/provider/resource.
3. Discover external tool metadata using actual supported protocol. Map reviewed exact tool IDs to stable namespaced catalog entries and constrained input/output models, not arbitrary passthrough of unapproved tools.
4. For a proposed read, check role/plan/account and approval revision before dispatch; verify current grant before returning results. Redact secrets and unnecessary fields; retain provenance distinguishing native API vs external MCP, original account, time range and freshness.
5. Produce mapping diagram/table and acceptance tests (two sources, naming collision, revoked grant mid-call, unknown tool, stale schema). Mark unsupported gateway features as design only. No actual external connection is created by these notes.

## Example and check

A workspace uses a native analytics API and a compatible external reporting MCP. A downstream agent sees approved tools only; each request carries its own reviewed source/account ID. Revoking the external connection cannot remove unrelated native access or leave stale external output accessible.

## Reference

[Official MCP documentation](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
