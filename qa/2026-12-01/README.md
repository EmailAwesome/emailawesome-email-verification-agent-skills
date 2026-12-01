# EmailAwesome integration documentation review — 2026-12-01

Sources: [official integration directory](https://www.emailawesome.com/integrations) and [native HubSpot page](https://www.emailawesome.com/integrations/hubspot-native), read on 2026-12-01. Both identify native HubSpot as available and distinguish Zapier; native Salesforce and Pipedrive remain coming soon. Neither gives an exact launch date or a tested account-specific contract.

The previous contract described the 2026-11-03 coming-soon labels as current and described all HubSpot workflows as Zapier. This candidate preserves the historical snapshot while separating current public claims from tested account operation. No executable code, API schema, output contract or case onboarding changed.

Local validation: existing 31 tests, all four skill folders and local links. These checks do not prove the native connector works. Before treating native synchronization as verified, review the current permissions, supported objects and fields, direction, limits, and error handling in the authorized connection. Any actual connection, sample synchronization or credit-consuming action needs its own authorized scope.

No account, connection, upload, validation, purchase, Zap change or Webflow change was performed. Existing PR #4 concerns HubSpot-on-Zapier connection prerequisites and remains separate; this candidate does not copy or merge its changes.

## Contacts, enrichment and verification MCP follow-up

On 2026-12-01 the official [Contacts](https://www.emailawesome.com/contacts), [enrichment](https://www.emailawesome.com/data-enrichment), and [verification MCP](https://www.emailawesome.com/integrations/mcp) pages documented the product paths now linked by the skill. The enrichment page specifies Basic and above, selection of existing contacts and fields, a current credit estimate before confirmation, and possible missing fields. The MCP page documents a read-only first request and separate verification calls. These sources do not establish the exact release date, permissions for a specific account, the billed outcome of an enrichment or an authenticated MCP execution.

The product instructions keep plain verification as the default when the user asks for verification alone. They handle an enrichment request from Contacts, keep a locked action pending and report observed results separately. Use cases already load these product instructions, so downstream deliverables keep their existing input and reconciliation contracts.

Local verification covered the 31 repository regression tests, skill metadata, Markdown links, and review of the documentation changes. On the authenticated production portal, verified the single-contact **Unlock contact info** and **Unlock more fields for this contact…** path, plus the preview for two selected contacts. The preview displayed preset fields, an **up to** estimate and charging only for found details. Closed both previews and cleared the selection. **Columns** and **Export** were disabled in Contacts. Billing showed a separate purchased balance and one-time verification top-up. Integrations showed HubSpot **BETA** with **Connect**, Salesforce and Pipedrive coming soon, Zapier separately, and an in-app AI agents guide for verification.

A separate read-only metrics request returned successfully from an existing authorized EmailAwesome MCP connection. No enrichment was submitted, no validation or HubSpot sync was started, and no credits were spent. Observed controls establish the preview flow in the reviewed account. Enrichment result reconciliation and the actual billing outcome remain untested.
