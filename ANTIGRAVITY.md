# Paragon on Google Antigravity

## Scope and status

This public adapter connects the existing Paragon Streamable HTTP MCP endpoint. Adapter version: 5.3.2; observed server release: 5.3.0. It contains no Google executable, private Worker code, credentials, install hooks or automatic approvals. No new reuse license is granted.

The owner exercised Antigravity CLI 1.5.23 using the Starter quota on 3 December 2026. The MCP manager discovered 14 tools, and the owner supplied results from paragon_get_integration_status and paragon_get_store_knowledge (EN), following individual call approvals. This tested a workspace MCP configuration matching this package's antigravity/mcp_config.json. The owner subsequently supplied Antigravity CLI 1.5.23 output confirming strict native validation of the isolated 5.3.2 plugin: plugin.json was recognized, one MCP server was loaded, and findings was an empty array. Plugin installation has not been performed, to avoid duplicating the existing manual connection. No Marketplace acceptance or consumer Gemini availability is claimed.

## Installation after publication and review

Use the Antigravity CLI, not the retired individual-account Gemini CLI sign-in flow. Check current account eligibility, quotas and terms. Do not enable billing or buy a plan merely to test this adapter.

The plugin root is the isolated antigravity subfolder, not the multi-client repository root. From an ordinary terminal at the downloaded public-repository directory:

    agy plugin validate ./antigravity --strict --json
    agy plugin install ./antigravity

For later public GitHub installation, use the real GitHub URL of the antigravity subfolder, including its actual branch. The parent repository is not itself an Antigravity plugin.

If the executable is not on PATH, invoke your verified Antigravity executable by its full local path instead of agy. Do not disable Windows protections or change execution policy.

Do NOT install this plugin into a workspace that already connects the same endpoint under .agents/mcp_config.json without first choosing which configuration to keep. The plugin connection is an ALTERNATIVE to that manual setup, not an additional connection. Review any requested permissions, keep approvals, and do not grant blanket trust.

This exact plugin's manifest, MCP configuration, plugin README and logo already passed strict native validation on 3 December 2026. The final upload bundle updates only the surrounding repository documentation; those four validated plugin files remain byte-for-byte unchanged. Existing users of the working manual connection do not need another installation or another model test. For a new user choosing the plugin route, actual installation remains a separate acceptance step.

## Alternative manual workspace configuration

For a workspace-only setup, use this repository's antigravity/mcp_config.json as the content of .agents/mcp_config.json in a new, dedicated workspace. If that destination already exists, inspect it and merge deliberately; do not overwrite existing servers. This is the route exercised by the owner. The plugin route and manual route must not both connect the same endpoint inadvertently.

## Lazy-loaded tools and a bounded first test

Antigravity normally caches MCP tool schemas and exposes tools lazily. Permit reading only the relevant cached Paragon schema files from the MCP cache location supplied in the agent's own system context. The built-in call_mcp_tool bridge invokes those tools; prohibiting all local schema reads can prevent discovery from turning into a callable tool.

Request paragon_get_integration_status with {} and paragon_get_store_knowledge with {"language":"EN"}, once each. Approve each individual call, not an always-allow option. Report actual results or errors. Do not read unrelated files, run shell commands, browse, invoke HTTP directly, create carts, prepare purchases, place orders or make payments for this test. Stop rather than inventing results if the bridge or schema is unavailable.

## All 14 tools remain available

Unlike the legacy Gemini extension's 12-tool allowlist, this adapter does not hide the two shopping tools. It connects the full endpoint: guide links, comparisons, glove and gi sizing, glove rules, merchant identity, purchase preparation, cart creation, product search, exact-product dossiers, store knowledge, integration status, published evidence and Cornerman research passages.

Availability of a shopping tool is not customer authorization. Require explicit customer intent and exact variants and quantities before cart creation. Do not automatically retry an uncertain cart write. The custom server reports that it cannot create orders or charge payments. Native checkout and any separate commerce integration have their own consent, eligibility and payment boundaries.

## International and evidence boundaries

Paragon is Greece-based and serves international customers. The current custom product search and dossier pipeline still uses GR buyer context. This adapter does not implement worldwide country propagation, certify shipping eligibility, reserve inventory or verify destination-specific final totals.

Store knowledge currently provides a selected introduction and public references; it is not proof that every Worker, research output, language or experimental feature is fully represented or callable. Publisher signatures are not independent endorsements. Consult ARCHITECTURE.md for the broader public programme and distinguish current capabilities, historical experiments and plans.

Do not place OAuth tokens, account settings, private documents, customer data or screenshots containing login codes in this repository. Telemetry settings and model-improvement consent should be reviewed separately in the client.

Official references:
- https://antigravity.google/docs/build-plugins/
- https://antigravity.google/docs/mcp/
- https://antigravity.google/docs/marketplace/
- https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals
