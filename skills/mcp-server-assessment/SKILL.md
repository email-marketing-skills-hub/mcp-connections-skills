---
name: mcp-server-assessment
description: "Assess whether a remote Model Context Protocol server fits a specific business workflow before connecting it; document ownership, trust boundaries, transport, supported operations and decision criteria."
---

# MCP server assessment

Use only user-provided, sanitized records or tools and records already explicitly authorized for this task. This workflow prepares an assessment or plan; it does not itself grant access or install, connect or change any live system. Check documented current protocol and provider/client availability before any authorized execution.

## Workflow

1. Write down the intended decision or data need, desired freshness, exact tenant or account, and operations required. Determine if a native provider API or existing approved connection is sufficient; MCP is a protocol for tool/context access, not itself the provider API.
2. Inspect the operator's official documentation, exact HTTPS endpoint, intended client types, protocol versions, authorization choices, data-handling terms, tenancy model, quotas and known limitations. Separate published claims from verified evidence. Check origin ownership and whether the user is entitled to expose the records to their chosen AI host.
3. For each needed capability, classify read-only, mutation, external communication, or unknown. Unknown tools aren't candidates until reviewed; a tool name alone proves nothing.
4. Produce a comparison table: use case, existing API coverage, MCP coverage, trust evidence, permissions needed, setup effort, blockers, status (candidate/approved for testing/not supported). No connection or permission changes are implied.

## Example and check

A team wants newsletter campaign performance, not subscriber lists. Prefer a report-only native API if available. Mark an MCP server that exposes arbitrary customer searches as unsuitable unless exact account and field-level constraints are demonstrated.

## Reference

[Official MCP documentation](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
