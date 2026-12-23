---
name: mcp-revocation-and-observability
description: "Prepare revocation, reconnect and activity-history checks for MCP connections, with redacted operational evidence and isolation from other authorized sources."
---

# Connection revocation and observability

Use only user-provided, sanitized records or tools and records already explicitly authorized for this task. This workflow prepares an assessment or plan; it does not itself grant access or install, connect or change any live system. Check documented current protocol and provider/client availability before any authorized execution.

## Workflow

1. Identify the exact connection, upstream grant, agent-to-workspace grant, tool approvals, session(s), owner and dependent jobs. Separate temporary session teardown from disconnecting an account; each may have different provider semantics.
2. Specify desired scope of revocation before taking action: one tool approval, one agent, one provider connection or all workspace access. Do not revoke independent credentials, delete accounts, or change existing sharing outside the request.
3. Plan revocation at both enforcement and relevant provider grant boundaries, handling in-flight requests, caches and scheduled work. Verify no subsequent read is accepted; ensure sibling authorized connections are unaffected. Reconnect with a fresh approved grant and explicit account selection if necessary.
4. Define audit fields: workspace and connection ID (non-sensitive), actor, tool, timestamp, duration, outcome, sanitized rate/error code, approval revision and trace ID. Do not store tokens, authorization codes, raw sensitive output or personal data in logs.
5. Return a runbook with requested actions versus approvals still needed, validation steps, recovery path and retention boundary. A log or disabled switch alone does not prove revocation.

## Example and check

Revoke a temporary agent grant for an approved test. Verify its next report fails, the provider account remains connected when no provider disconnect was requested, and an unrelated agent remains unaffected.

## Reference

[Official MCP documentation](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
