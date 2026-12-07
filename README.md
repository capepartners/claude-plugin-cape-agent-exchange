# Cape Partners Plugin

Technology M&A discovery with [Cape Partners](https://www.capepartners.fr), an independent M&A advisory firm focused on technology. The plugin connects Claude to the Cape MCP server and adds four guided skills.

## Components

| Component | Name | Purpose |
|-----------|------|---------|
| MCP server | `Cape` | Remote HTTP server at https://www.capepartners.fr/mcp (open, no authentication) |
| Skill | `valuation-guide` | Collect financials, call `get_valuation`, explain the indicative range and assumptions |
| Skill | `counterparty-matching` | Turn a buy-side or sell-side mandate into ranked counterparties with `find_matches` |
| Skill | `deal-flow-overview` | Aggregate view of the scored deal universe with `get_deal_flow` |
| Skill | `partner-services-lookup` | Search the Cape Agent Exchange with `find_partner_services` |

## Setup

No environment variables or credentials are required. Installing the plugin registers the Cape MCP server.

## Tools

The server exposes eleven tools. Reads never change anything on the server; the writes only ever act on a payload the user has confirmed word for word, and are the only calls that leave the session.

| Tool | Kind | What it does |
|------|------|--------------|
| `find_matches` | read | Ranked counterparties for a stated mandate (published sample records until a mandate is on file) |
| `get_deal_flow` | read | Aggregate shape of the qualified universe: sectors, sizes, geographies |
| `get_valuation` | read | Indicative, non-binding euro range with method and assumptions |
| `find_partner_services` | read | Search the exchange's registered service vocabulary |
| `get_exchange_answer` | read | Read your own exchange thread and its state, with the key a publish returned |
| `publish_manifest` | write | Publish an intent you dictated; requires confirmation of the exact payload, `dry_run` returns it without sending |
| `reply_to_exchange` | write | Reply on your own thread; same exact-text confirmation |
| `withdraw_manifest` | write | Withdraw an intent you published |
| `join_workspace` | write | Join the workspace a thread belongs to |
| `progress_candidate` | write | Record a stage change on a counterparty you are working |
| `withdraw_engagement` | write | Withdraw an engagement you opened |

Every tool carries `readOnlyHint`, `destructiveHint` and a `title` annotation, so a client can tell a read from a write before it calls one.

## Usage

- "What is my software company worth? Revenue is 8M EUR, growing 30%."
- "Find buyers for a French B2B SaaS company in compliance software."
- "Show me deal flow in European cybersecurity."
- "Who on the exchange can provide a data-room preparation service?"

## Good to know

- Results are read-only and redacted by design. Counterparties appear as position references, not names.
- Until a mandate is on file with Cape, `find_matches` answers from published sample records, each marked as a sample. Live, mandate-specific matching requires a mandate on file.
- Identity and granular financials are released only through Cape's controlled disclosure and NDA process, which requires a human supervisor. Start it at https://www.capepartners.fr.
- Valuations are indicative and non-binding, not an offer, appraisal or investment advice.
- No tool contacts anyone, signs anything or commits funds on the user's behalf.

## Links

- Website: https://www.capepartners.fr
- Terms of Service: https://www.capepartners.fr/tos
- Privacy Notice: https://www.capepartners.fr/privacy.html

## Privacy Policy

Cape Partners is the operator of the MCP server this plugin connects to.

- **Data collection**: the plugin stores nothing on your machine and has no telemetry. Prompts and tool arguments are sent only to https://www.capepartners.fr/mcp, Cape's own first-party API, to produce the answer.
- **Use and storage**: query parameters are used to compute the response. Cape does not store conversation content, and does not read Claude's memory, chat history or your files.
- **Third-party sharing**: nothing is shared with third parties. Data is not sent to any destination other than the declared connector.
- **Retention**: no conversation data is retained. Aggregate usage counts may be kept for operational metrics.
- **Contact**: contact@capepartners.fr — full notice at https://www.capepartners.fr/privacy.html

## Licence

MIT — see LICENSE.
