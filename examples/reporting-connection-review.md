# Worked example: a safe reporting connection review

This scenario and all identifiers are fictional. Nothing was connected or invoked.

## Request

A workspace owner wants their reporting AI to retrieve weekly campaign totals for Store A from a remote MCP server. Store B uses the same sign-in but must not be shared. The user provides an operator-documented endpoint and a sanitized listing: `campaign_totals` accepts account ID, start and end dates; `campaign_export` produces a sharing link; `send_campaign` sends a campaign.

## Review

| Item | Finding | Decision |
|---|---|---|
| Remote compatibility | Operator states Streamable HTTP; host/version not yet verified | Verify documentation first |
| Authorization | Provider OAuth documented with explicit audience and account selection | Review scopes; user grants only after approval |
| `campaign_totals` | No mutation documented; report fields and account checks still need implementation evidence | Candidate; test only after approval |
| `campaign_export` | Creates a share link outside the requested report | Keep disabled |
| `send_campaign` | Sends messages to recipients | Keep disabled |
| Store B | Not part of requested scope | Deny |

## Acceptance checks

- Discovery retrieves schema only, not private report data.
- One authorized read covers Store A and the explicit reporting week.
- A request for Store B returns denial before upstream access.
- No recipient records or secrets appear in output/logs.
- Revoking the approved grant stops reads and does not affect an unrelated connection.

**Current status:** assessment complete; compatible transport, consent, actual tool behavior and real read remain unverified. No public feature claims or live connection.
