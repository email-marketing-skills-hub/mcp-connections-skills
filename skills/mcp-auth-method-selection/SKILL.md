---
name: mcp-auth-method-selection
description: "Choose or review a documented external MCP authentication mechanism without exposing secrets, including OAuth, custom header API keys, bearer tokens and truly public tools."
---

# API key, bearer token or no auth

Use only user-provided, sanitized records or tools and records already explicitly authorized for this task. This workflow prepares an assessment or plan; it does not itself grant access or install, connect or change any live system. Check documented current protocol and provider/client availability before any authorized execution.

## Workflow

1. Compare official operator documentation with actual supported authentication modes in the host. Prefer OAuth where the operator and client support the necessary resource binding and scope. Some MCP servers use custom headers or bearer credentials; those schemes are provider-specific and not universally interchangeable.
2. For a user-supplied API key or bearer token, specify expected header scheme, resource origin, credential purpose, privilege and expiry. Ask the user to enter it in an approved secret input; never request it in ordinary conversation or include it in a URL, example, screenshot, log or repo.
3. For none, confirm the operator explicitly offers the intended public capability and that sending input does not disclose non-public business records. Public endpoints may still be rate-limited and are not necessarily safe from malicious output.
4. Return a fit matrix, chosen scheme, setup requirements, secret storage location (reference only), validation and revocation path. Mark incompatible where requested auth or account scoping is unsupported.

## Example and check

An operator specifies Authorization: Bearer for a read-scoped key. Record only “bearer credential in secure connector settings,” the exact authorized origin and scope. Don't test against a generic HTTP echo site.

## Reference

[Official MCP documentation](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
