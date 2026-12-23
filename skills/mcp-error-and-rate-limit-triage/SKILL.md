---
name: mcp-error-and-rate-limit-triage
description: "Diagnose failed MCP connections and approved reads using sanitized HTTP/JSON-RPC evidence, protocol version, scopes, timeout, quota and bounded retry design."
---

# Connection, error and rate-limit triage

Use only user-provided, sanitized records or tools and records already explicitly authorized for this task. This workflow prepares an assessment or plan; it does not itself grant access or install, connect or change any live system. Check documented current protocol and provider/client availability before any authorized execution.

## Workflow

1. Collect observed status/error code, sanitized message, request time, client/server version, endpoint origin, connection identity (non-secret ID), approved tool and parameters. Distinguish transport, auth, protocol, tool error and provider downstream error.
2. For 401 inspect expiry/issuer/resource and supported reauthorization; for 403 inspect access/scopes and selected account; for 404 check documented route; for 429 and provider-specific quota review documented retry/reset guidance. Do not guess new endpoints or add permissions.
3. Check the actual protocol revision and SDK semantics for session or stream interruption. For approved idempotent reads, retry only within explicit bounded limits, honor Retry-After when present, use backoff/jitter, and stop on authorization failure or quota exhaustion. Never retry an uncertain mutation automatically.
4. Present likely cause, evidence, one next safe check, retries already attempted and status. Never convert repeated failures into “empty data,” disable TLS, expose credentials or silently switch accounts.

## Example and check

A report call returns 429 and Retry-After: 60. Record throttling, wait per policy if approved and within budget, then make at most one bounded retry; don't infer zero conversions from absent output.

## Reference

[Official MCP documentation](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)
