# POD Intel MCP & OpenAPI (`pod-intel-mcp`)

Public Model Context Protocol (MCP) server configuration, OpenAPI 3.1 specification, and n8n workflow template for **POD Intel** (`https://pod.novrana.com` / `https://mcp-pod.novrana.com`).

POD Intel provides deterministic tools for B2B trade, manufacturing, and warehouse fulfillment agents:
- Cross-document export customs auditing across Proforma Invoice (PI), Commercial Invoice (CI), Multi-Carton Packing List (PL), and Draft Bill of Lading (B/L).
- Carton weight/sequence/CBM physics and ISO container load simulation (`20GP`, `40GP`, `40HC` at 85% practical packing ceiling).
- ICC Incoterms 2020 cost and risk validation (`EXW`, `FCA`, `FAS`, `FOB`, `CFR`, `CIF`, `CPT`, `CIP`, `DAP`, `DPU`, `DDP`) plus live USITC Harmonized Tariff Schedule (HTS) duty & Chapter 99 / Section 301 footnote checks.
- Master Split-PO partial delivery balance tracking, Indonesian DJP Coretax pre-invoice safe gates, and Ed25519 signed no-app QR e-POD delivery notes.

## Endpoints

- Remote MCP Streamable HTTP (x402 Base Mainnet USDC): `https://mcp-pod.novrana.com/mcp`
- Interactive Web Sandbox & pSEO Reference: `https://pod.novrana.com`
- Public Ed25519 Verification JWKS: `https://pod.novrana.com/.well-known/pod-keys.json`
- OpenAPI 3.1 Spec: [`openapi.json`](./openapi.json)
- MCP Client Config: [`mcp_config.json`](./mcp_config.json)
- n8n Workflow Template: [`n8n/export-customs-epod-reconciler.workflow.json`](./n8n/export-customs-epod-reconciler.workflow.json)

## MCP tools & x402 Base USDC pricing

Discovery calls (`initialize`, `tools/list`, `prompts/list`, `prompts/get`, `ping`) are free. Tool calls settle on Base Mainnet USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) via `https://facilitator.payai.network` only when execution succeeds:

| Tool | Price (USDC) | Purpose |
| :--- | :--- | :--- |
| `reconcile_export_documents` | `$0.020` | Audit PI + CI + Multi-Carton Packing List + Draft B/L + Incoterms 2020 + container CBM + live USITC HTS |
| `calculate_split_po_balance` | `$0.015` | Compute Master PO line balances across partial deliveries and block over-shipments |
| `generate_coretax_safe_invoice` | `$0.020` | Generate Coretax-safe PPN 11%/12% invoice lines, short/damaged debit lines, and Tukar Faktur checklist |
| `issue_qr_delivery_note` | `$0.015` | Issue an Ed25519 signed QR Surat Jalan (`pod_<16-char>`) + one-time 4-digit Receiver PIN |
| `get_delivery_receipt_status` | `$0.005` | Inspect dock confirmation status, GPS, photo SHA-256, and offline Ed25519 signature verification |
| `lookup_hs_tariff_duty` | `$0.010` | Search live USITC HTS tariff rates and Chapter 99 / Section 301 footnote warnings |
| `reconcile_shipments_batch` | `$0.012` / shipment | Parallel reconciliation of up to 25 export shipment bundles |

## Quick connect (Claude Desktop / Cursor / Windsurf / MCP Inspector)

Copy [`mcp_config.json`](./mcp_config.json) into your MCP client configuration:

```json
{
  "mcpServers": {
    "pod-intel": {
      "type": "streamable-http",
      "url": "https://mcp-pod.novrana.com/mcp"
    }
  }
}
```

## License

MIT - see [`LICENSE`](./LICENSE).
