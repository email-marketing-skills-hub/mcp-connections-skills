---
name: mcp-oauth-connection-review
description: "Plan or review an MCP OAuth authorization flow using resource and authorization-server metadata, issuer/resource binding, PKCE and explicit account selection."
---

# OAuth discovery and account binding

Use only user-provided, sanitized records or tools and records already explicitly authorized for this task. This workflow prepares an assessment or plan; it does not itself grant access or install, connect or change any live system. Check documented current protocol and provider/client availability before any authorized execution.

## Workflow

1. Start from the operator-documented MCP endpoint. For the supported revision, discover protected resource metadata and the listed authorization server metadata; validate HTTPS endpoints, issuer identity, and allowed origins. Reject metadata mismatches.
2. Use the client registration mechanism actually supported by the host and provider. Do not presume dynamic registration is accepted. Request the minimum scopes for the task. Use the authorized resource indicator, PKCE S256 and per-flow anti-CSRF/callback protection appropriate to the selected protocol revision.
3. Record the exact redirect URI, issuer, intended resource, selected user/tenant/subaccount, permitted scopes and grant status before considering setup complete. Validate callback correlation and token audience; do not copy provider access tokens between servers.
4. An account-picker is provider-specific; if multiple accounts are returned, request the user's explicit selection and persist only that authorized account mapping. Confirm capability availability with a bounded metadata test if requested and authorized.
5. Return the connection plan, consent review, account binding, scopes and reauth path; avoid handling raw tokens or revealing authorization codes in output.

## Example and check

A provider offers three stores under one OAuth identity. Document the grant scope, allow only explicitly selected store A, keep B and C unselected, and test listing approved A records. An identity grant is not permission to query every store.

## Reference

[Official MCP documentation](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
