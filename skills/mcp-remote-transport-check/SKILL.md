---
name: mcp-remote-transport-check
description: "Review remote MCP endpoint compatibility across clients, including supported protocol revisions, Streamable HTTP, SSE behavior, error handling and safe network boundaries."
---

# Remote Streamable HTTP compatibility

Use only user-provided, sanitized records or tools and records already explicitly authorized for this task. This workflow prepares an assessment or plan; it does not itself grant access or install, connect or change any live system. Check documented current protocol and provider/client availability before any authorized execution.

## Workflow

1. Use the documented MCP resource URL and host-supported protocol version; do not assume every web API, webhook, SSE route or JSON-RPC endpoint is MCP. Distinguish remote Streamable HTTP from localhost STDIO and legacy transports.
2. Check the protocol revision in official documentation and client support. Match its actual discovery and framing contract; older revisions use initialization and may issue session IDs, while newer stateless revisions differ. Do not fabricate headers, session IDs or capabilities.
3. If authorized, design a metadata-only compatibility check using an official client or SDK with a bounded timeout. Capture status, content type, negotiated version and whether the returned framing is JSON or an SSE stream. Never send secrets to a domain not verified against the intended resource.
4. Reject arbitrary redirects, insecure TLS, private/internal targets or unapproved network hops; do not convert a failed check into a request to disable safeguards. Report exact unsupported element, observed evidence, whether a compatible mode exists and safe next step.

## Example and check

The operator documents Streamable HTTP at https://tool.example/mcp; the host only accepts local STDIO. Status: not compatible in this host today; no invented URL or transport conversion.

## Reference

[Official MCP documentation](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)
