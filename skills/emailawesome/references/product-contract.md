# EmailAwesome product contract

Revalidate these facts against current product and developer documentation before consequential use.

Use the official [Validation API project](https://developers.emailawesome.com/docs/validation-api) for request schemas, authentication, processing states and limits. If a developer-portal introduction link is unavailable, use the portal's **Validations** navigation. An unavailable documentation page is not evidence that the API itself is down; keep an unconfirmed contract pending rather than inventing replacement endpoints.

## Confirmed product capabilities

- One-off verification in the product.
- Bulk CSV uploads; prepare TXT lists locally as CSV unless the current interface explicitly accepts TXT.
- Asynchronous API verification.
- Zapier-based integrations, including HubSpot workflows.
- Contacts for existing records, with optional enrichment on eligible accounts.
- Sender-readiness and warm-up guidance as a separate product workflow.

## Interface availability observed on 2026-11-03

These facts come from authenticated read-only product navigation. They do not establish launch dates, eligibility for every account, successful saves, scheduled execution or an MCP connection.

- [Contacts](https://app.emailawesome.com/contacts) provides search, status/source filters and contact lists for the user's own records. The [Verifications](https://app.emailawesome.com/email-verification) interface says a valid email is saved to Contacts and an existing contact with that email has its status updated. Do not infer that every historical result is imported, that every result creates a contact or that the product supplies prospect data.
- **Verify emails** opens **Single email** and **Upload a list** modes. The CSV modal lists a 20 MB limit, a header checkbox, optional contact-list selection and **Check file**. No upload or stage after Check file was exercised in this review. These product modals are not lead-capture widgets.
- **New list** offers Manual or Scheduled revalidation. Its form displays a minimum interval of one hour and one credit per contact revalidated. List saving, membership changes and scheduled execution were not tested. Visible options are not evidence that an automation was activated or performed.
- **Export** and **Columns** in Contacts were disabled with **Coming soon** titles. This says nothing about a separate completed Bulk job's result download or an authorized API response. Inspect the relevant surface rather than declaring all exports unavailable.
- [AI agents (MCP)](https://app.emailawesome.com/integrations/mcp) is an official in-app setup guide. It documents `https://api.emailawesome.com/api/validations/mcp` and the `x-api-key` header. No key was revealed, connection configured or tool invoked. Installing this skill is not MCP configuration, access authorization or approval for credit-consuming calls. Browser operation remains an available route when supported.
- The MCP guide describes single/bulk validations, lookup, validation lists and metrics. Its lists are validation lists, not proof of operations on Contacts lists, tags or schedules. Inspect the actual authorized connection and current schemas before implementation; do not infer tools from the name of a UI feature.
- The guide describes an immediate validation helper that waits up to nine seconds and otherwise returns `UNKNOWN`, plus background Bulk admission for 1–200 addresses with credits for accepted addresses. These are documented limits, not measured runtime behavior. Do not turn `UNKNOWN` into `INVALID` or blindly submit again; inspect the actual response before inferring provider-job state, and use only a job ID the product actually returned.
- In this historical 2026-11-03 account review, native HubSpot, Salesforce and Pipedrive cards in [Integrations](https://app.emailawesome.com/integrations) were marked **Coming soon**. For current published HubSpot availability, use the dated update below rather than treating that old label as current.

Contacts implies stored records beyond the immediate verification interaction. Retention periods, raw-upload retention, deletion behavior and the relationship between validation history and Contacts need Product confirmation. Do not promise verification-only transient storage or invent an erasure policy.

## Contacts and enrichment

The official [Contacts page](https://www.emailawesome.com/contacts) describes managing the user's own verified records and lists. The official [enrichment page](https://www.emailawesome.com/data-enrichment), checked on 2026-12-01, lists eligibility from Basic upward. Free accounts can see an option to unlock it. Inspect the current account before giving plan guidance. If enrichment is locked, explain the option and keep the requested verification workflow moving if possible.

1. For a requested enrichment, open [Contacts](https://app.emailawesome.com/contacts) in the user's authorized account. For one existing contact, a field's **Unlock contact info** dialog offers a direct unlock and a separate **Unlock more fields for this contact…** path to the preview. Use the preview while preparing the request. For a group, explicitly select the intended rows or list and verify the previewed count. Use the selection's **Enrich** action. The toolbar's **Enrich N contacts** can cover the full current scope.
2. In **Enrich contacts**, review the fields already selected and clear any outside the requested scope. Available choices can include name, role, company and size, LinkedIn profile and phone. Show the selected count, fields and current **up to** credit estimate before using the final **Enrich** button. In the 2026-12-01 preview the app stated credits are charged only for details it finds. Use the current estimate and billing copy in the account. Cancel the preview if scope or cost is unclear, and keep purchases and plan changes separate.
3. After an authorized run, inspect the record or list for returned and missing fields. Report those separately from verification status and distinguish the preview estimate from any observed usage. A returned detail can require review, and enrichment does not provide a new contact list or establish consent for outreach. Keep added fields out of downstream exports unless requested and authorized.

Treat this as a documented workflow. Report the applicable account state before acting and keep completion pending until the result is observed.

## Verification through MCP

The official [EmailAwesome MCP setup page](https://www.emailawesome.com/integrations/mcp) links to the in-app guide for Codex, Claude Code, Claude Desktop and Cursor. The user configures their account's API key in the supported client, outside prompts and logs. Installing the skill alone does not grant product access.

For a new connection, start with an authorized read-only request for validation lists or recent validation counts. A successful empty result is still a working read. Check the current tool schema, authorized input and requested credit scope before submitting a new verification. The public guide describes one address or up to 200 addresses in a batch request as of 2026-12-01. Follow the returned job status and reconcile final versus pending outcomes before expanding a batch. Validation lists are separate from Contacts lists. Use the Contacts interface for enrichment unless an official integration and its authorized tool schema explicitly support that operation. If MCP is unavailable, continue in the authenticated web app when supported.

## Published integration status checked on 2026-12-01

The official [integration directory](https://www.emailawesome.com/integrations) and [native HubSpot page](https://www.emailawesome.com/integrations/hubspot-native) now advertise native HubSpot as available, separately from the HubSpot workflow through Zapier. Salesforce and Pipedrive native connections remain coming soon on those pages. The exact launch/change date is not stated; this is a dated public-documentation observation, not a new authenticated connection test or proof of eligibility for every account.

For a requested native connection, inspect the current authorized account's instructions and confirm availability, required permissions, supported objects/fields, sync direction, limits and error behavior before proposing an operational flow. Do not infer those details from the public availability label, transfer Zapier prerequisites to the native connector, replace an existing Zap, grant new access or claim synchronization without the required authorization and evidence. In authenticated production on 2026-12-01, the native HubSpot card displayed **BETA** and **Connect**. Salesforce and Pipedrive were marked **Coming soon**. Zapier and AI agents were shown separately. This verifies the available entry points in one account; native authorization, mapping and synchronization still require separate testing.

The native page also describes a separate CSV verification workflow. That workflow does not itself connect HubSpot, write results back or prove synchronization. Keep it separate from both native connection setup and the optional Zapier recipe.

## Previously documented API facts

- Base URL: `https://api.emailawesome.com/api`.
- Authentication header: `x-api-key`.
- Previously documented single-create path: `POST /validations/email_validation`.
- A single request includes `email` and a `results_callback` object.
- Submission/job states and final verification results are separate state machines.
- Final results are `VALID`, `INVALID`, `CATCH_ALL`, or `UNKNOWN`.
- Documented error handling includes malformed requests, conflicts, and rate limits.

These are reference details, not a live connection test. Check the current developer documentation and an authorized account before generating deployable code. Do not infer bulk paths, callback authenticity behavior, retry safety, quotas or billing rules from the single-create contract.

## Integration facts

Before following a **Create API Key** prompt, check the current **API** section (previously **API Verifications**) for an existing suitable key. Reuse it through the product or secret store without revealing, regenerating or deleting it. Key-creation copy alone does not prove that the account has no key. If an authorized connection fails, inspect the actual error and selected account before proposing a new key; do not replace credentials just to clear an inconsistent prompt.

The bundled `emailawesome-hubspot-verification` recipe specifically describes HubSpot through Zapier; it is not the native connector's setup guide. Use the published-status update above when selecting between those routes. A Zapier HubSpot trigger may already have created a submission or record before validation runs. Do not promise otherwise.
