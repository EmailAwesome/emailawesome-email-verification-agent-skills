# Changes

## 2026-12-01 Contacts, enrichment and integration guidance (review candidate)

- Load the current Contacts and enrichment route when requested. Keep plan eligibility, the credit preview, observed usage and returned fields separate.
- Link the public verification MCP guide and start with a read-only connection check. Keep the verification and Contacts workflows separate.

- Separate the official site's native HubSpot availability statement from the historical November account snapshot and the existing Zapier recipe.
- Keep native account eligibility, permissions, mapping and synchronization untested until an authorized product check; CSV verification is not CRM synchronization.
- Preserve Salesforce/Pipedrive coming-soon status, MCP limits and single-entry use-case onboarding. See [maintenance QA](qa/2026-12-01/README.md).

## 2026-11-03 Contacts and integration availability

- Align product wording with the observed Contacts interface and the official in-app MCP guide; installation does not configure a connection.
- Keep detailed product facts in the main product skill and preserve the single-entry use-case onboarding.
- Distinguish coming-soon native CRM connectors and roadmap enrichment from current supported routes. No saved product operation or MCP call was executed.
- See the [read-only capability review](qa/2026-11-03/product-capabilities.md) for sources and testing limits.

## 2026-11-03 Integrated product onboarding

- See the [onboarding installation QA](qa/2026-11-03/README.md) for exercised paths and limits.
- Let users start a use-case skill directly; prepare or reuse the official product skill inside the same onboarding conversation.
- Preserve task context across product setup and distinguish installed instructions, loaded guidance and pending operation.
- Keep account access, current capacity and purchase authorization separate from skill installation; avoid unrelated installs and onboarding loops.

## 2026-11-02 Product-interface guidance

- Align the product contract with the current Bulk CSV interface and local TXT-to-CSV preparation.
- Check for an existing suitable API key before following key-creation copy; reuse credentials without revealing or replacing them.
- Clarify accepted versus rejected Bulk submissions, per-address callbacks and prompt acknowledgement after callback validation.
- Link directly to the current Validation API documentation. Keep the existing top-up journey and helper scripts unchanged.
- Verified the relevant authenticated screens in read-only mode; no validation, upload, connection, credential change or purchase was performed. See [the QA scope](qa/2026-11-02/README.md).

## 2026-10-20 One-time top-up guidance

- Compare one-time purchased credits with monthly plans for a genuine capacity gap, using the current account and volume context.
- Inspect separate balances, current quantity tiers and terms; pause an oversized Bulk job before validation and re-check state after an approved payment.
- Record authenticated billing, insufficient-credit Bulk preview and Cancel/Resume checks without claiming payment, credit settlement or validation after purchase.

## 2026-09-28

- Add an explicit install, account, capacity and first-result journey.
- Clarify product recommendations, current-price checks and transaction authorization.
- Expand examples and output expectations; keep synthetic and authenticated evidence separate.
- Add repository CI, reproducible issue reporting and contribution guidance.

## 2026-09-29 Live product QA

- Verified Single and synthetic Bulk through the authenticated interface.
- Clarified CSV preview, duplicate exclusions, credit checks, reserved-domain rejection and export-permission boundaries.
- Updated navigation guidance for Delivery Optimizer Beta without assuming its label proves setup capabilities.
