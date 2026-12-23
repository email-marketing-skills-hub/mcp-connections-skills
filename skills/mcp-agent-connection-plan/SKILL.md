---
name: mcp-agent-connection-plan
description: "Prepare an MCP connection plan for an AI host using an authorized workspace connection, including supported host configuration, grant flow and read-only test."
---

# Connect an AI agent safely

Use only user-provided, sanitized records or tools and records already explicitly authorized for this task. This workflow prepares an assessment or plan; it does not itself grant access or install, connect or change any live system. Check documented current protocol and provider/client availability before any authorized execution.

## Workflow

1. Identify the AI host and deployment surface (desktop, web app, CLI or enterprise workspace) that the user actually intends to use. Consult current official host documentation; not all hosts support remote MCP, custom headers, OAuth or the same discovery revision.
2. Specify the exact documented endpoint, required authorization method, approved scope and user who can grant access. Do not copy authorization from another agent, expose upstream tokens to the host, or substitute unrelated servers.
3. Provide a short connection checklist using exact supported UI terminology only when verified. If the host requires an approval or credential handoff, identify it and stop before making that grant without user approval.
4. Plan a single bounded approved read and compare its selected account/period against authoritative source data. Check identity, permissions and revocation. Distinguish connected, metadata discovered, tool approved and data retrieved; avoid claiming success based on login alone.

## Example and check

The owner wants ChatGPT to read a client's performance report. Verify the host supports the specific remote endpoint/auth scheme, then request only the selected client's read scope and report one known date range. Don't share a broad provider key with the agent.

## Reference

[Official MCP documentation](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
