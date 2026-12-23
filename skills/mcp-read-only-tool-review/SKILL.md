---
name: mcp-read-only-tool-review
description: "Review MCP tools for actual read-only behavior, downstream effects, sensitive results and account isolation before approving narrowly scoped access."
---

# Read-only tool approval review

Use only user-provided, sanitized records or tools and records already explicitly authorized for this task. This workflow prepares an assessment or plan; it does not itself grant access or install, connect or change any live system. Check documented current protocol and provider/client availability before any authorized execution.

## Workflow

1. Record intended operation, exact server identity, tool version and scope. A tool named get, read or search may still mutate state or communicate outside the system; readOnlyHint and related annotations are advisory, not enforcement.
2. Compare tool documentation against trusted implementation/contract evidence where available. Check upstream request effects and whether a “read” creates durable reports, consumes paid quota, refreshes credentials, sends notifications or retrieves personal data. Mark unknown behavior unapproved.
3. Define an allowlist of exact tool IDs, permitted accounts, fields, date bounds, response limits and explicit no-write policy. Exclude tools accepting unrestricted URLs or arbitrary scripts unless separately authorized and safely constrained. Require server-side authorization, not UI hiding alone.
4. When approved for testing, use a disposable/sanitized environment, bounded report, and explicit negative tests across unselected accounts, unexpected input, revoked session and tool drift. Report what was verified, evidence, remaining assumptions and recommended approval decision. Never silently enable tools.

## Example and check

A tool called export_report downloads campaign totals but creates an external sharing link. Classify as mutation/disclosure, not ordinary read. Approve a separate bounded totals tool if its effects and scope are proven.

## Reference

[Official MCP documentation](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
