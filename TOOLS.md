# Twelve enabled tools

The manifest's allowlist is authoritative for this extension. Current schemas come from MCP tools/list.

| Tool | Purpose | Important boundary |
| --- | --- | --- |
| paragon_get_store_knowledge | Company introduction and public source directory | Publisher information; short translated introductions, not a fully translated corpus |
| paragon_get_integration_status | Declared local capabilities and binding presence | Presence is not a dependency health test |
| paragon_search_products | Connected catalog search and browsing | GR buyer context; deterministic matching and bounded coverage |
| paragon_get_product_dossier | Exact product information, variants and references | GR buyer context; history links are not a fetched history series |
| paragon_compare_products | Compare known product handles | Confirm actual response context; no reservations or physical stock guarantee |
| paragon_get_guide_links | Sizing, selection and care references | Returns links; read the actual guide before advising |
| paragon_glove_size | Published glove-chart matching | Preserve overlaps; not competition approval |
| paragon_gi_size | Published Ronin height/weight-chart matching | Limited published chart rows; do not extrapolate |
| paragon_glove_rules | Source-linked competition glove guidance | Source/category restrictions; not brand approval |
| verify_merchant_identity | Limited public identity/signature verification | Supports a scoped proof format, not commercial truth or full revocation checks |
| paragon_get_published_evidence | Published source-dated shared evidence model | Consistency checks are not independent certification |
| paragon_ask_cornerman | Focal retrieval of published research passages | Not unrestricted semantic AI, source approval, model execution or CMS writeback |

## Explicitly excluded

- paragon_prepare_purchase
- paragon_create_cart

The server exposes these for other appropriately controlled clients. This extension excludes both, including the read-only purchase-link preparation tool, to keep the package non-shopping. Client-side tool restrictions do not remove server functions or change other clients' permissions.

## Minimal read-only check

After client installation, ask for exactly paragon_get_store_knowledge with language el, followed by paragon_get_integration_status with no arguments. Inspect the actual tool-call records. Do not request cart, payment, admin or signing actions. Check the available tool roster before making any calls.
