---
name: mcp-workspace-access-plan
description: "Plan least-privilege MCP access across owners, teammates, external AI agents, accounts and source-specific scopes; include permissions, data boundaries and revocation tests."
---

# Workspace access and account isolation

Use only user-provided, sanitized records or tools and records already explicitly authorized for this task. This workflow prepares an assessment or plan; it does not itself grant access or install, connect or change any live system. Check documented current protocol and provider/client availability before any authorized execution.

## Workflow

1. Define the data owner, workspace, permitted teammate roles, approved AI-host identity, provider connection, selected resource IDs and purpose. The identity used to authorize an external provider is not the same grant as an agent's access to a workspace.
2. Create an actor × source/account × tool × action matrix: allow/deny, scope, consent source and expiry. Include explicit denies for paused connections, guests, cross-workspace IDs and inactive subscriptions where relevant.
3. Require enforcement before each operation and after material changes to authorization or selection; prevent mixed-result responses from leaking paused or unselected account rows. Partition caches, sessions, rate limits and audit attribution by actual tenant/connection as appropriate.
4. Verify expected denies in a test environment with two distinct resource IDs and simulated revocation; don't expose actual other-tenant data to demonstrate isolation.
5. Return permission matrix and a plan for owner approval, grant expiry, membership change and reconnect. No new permissions are granted by this skill.

## Example and check

A teammate may retrieve site A analytics through an authorized AI agent but not site B, even when both belong to the same OAuth identity. Test a rejected B request with fictional IDs, and revoke A to verify access stops.

## Reference

[Official MCP documentation](https://modelcontextprotocol.io/specification/2026-07-28)
