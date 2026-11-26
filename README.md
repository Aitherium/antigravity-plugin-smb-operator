# Aither SMB & Field Operator

Local-first back-office automation, clickable human-in-the-loop Decision Cards, sovereign zero-trust security, and a 2-hour deployment playbook for small-to-medium businesses (SMBs), MSPs, and local AI consultants — without per-seat cloud lock-in.

Built on **AitherOS** and **awdk** by [Aitherium](https://aitherium.com).

## Why Local-First SMB Automation

Cloud-only agent suites charge per seat, ship sensitive customer POs and vendor invoices to third-party SaaS servers, and leave owners guessing what an agent sent or approved. **Aither SMB & Field Operator** runs the core operational loop on hardware the business controls:

- **Zero per-seat cloud lock-in** — Start with the free **Aionyn** Business Bundle and run local `awdk` tool packs (`smb.order-intake`, `smb.lead-response`, `smb.invoice-triage`) on a workstation, mini-PC, or office server.
- **Human-in-the-loop Decision Cards (`awdesk`)** — High-value orders, outbound quotes, SLA escalations, and invoice price anomalies pause on a clickable desktop Decision Card before anything commits or leaves the building.
- **Sovereign zero-trust security** — Lock down sensitive AP, invoice, and client data with fail-closed egress allowlists (`awwall`), private WireGuard overlay networking (`AitherMesh`), and continuous defense (`SecOps Suite` + `Security Stack`).
- **Own your CRM & ledger** — Sync qualified leads directly into local SQLite or self-hosted, Apache-2.0 **SalesCompel** CRM instead of renting per-seat seats forever.
- **Auditable by default** — Every run emits a structured audit receipt with policy checks, Decision Card IDs, and deterministic ledger entries.

## Included Skills

| Skill | Pack / Surface | What It Does |
| :--- | :--- | :--- |
| `smb-order-intake` | `smb.order-intake` + `awdesk` | Parses inbound POs/RFQs locally, validates SKUs and pricing against your catalog, gates over-threshold orders with Decision Cards, and logs approved orders to SQLite. |
| `smb-lead-response` | `smb.lead-response` + `SalesCompel` | Scores inbound trade/service leads, drafts tailored replies under SLA timers, requires Decision Card sign-off before outbound send, and syncs to SQLite or `SalesCompel` CRM. |
| `smb-invoice-triage` | `smb.invoice-triage` + `awwall` | Detects duplicate vendor bills and >10% unit price spikes with zero cloud egress, flags exceptions for human review, and exports CPA-ready CSVs. |
| `smb-field-partner` | `Aionyn` + `awnix` + `SecOps Suite` | End-to-end 2-hour SMB onboarding runbook, 3 live trust proofs, and Field Partner unit economics for MSPs and independent consultants. |

## Built-In Operator Guardrails

While this plugin is enabled, `rules/AGENTS.md` enforces strict operational boundaries:

1. **No silent approvals or outbound sends** — Over-threshold orders and outbound customer quotes/replies always wait for an explicit `awdesk` Decision Card approval.
2. **Zero cloud egress for sensitive records** — AP batches, vendor invoices, tax/CPA exports, and client PII stay local under `awwall`.
3. **Structured audit receipts** — Every workflow run produces a traceable receipt linking source inputs, policy outcomes, approval IDs, and ledger writes.

## Quick Start

1. Install **Aither SMB & Field Operator** from the Antigravity Marketplace.
2. Connect your Aitherium account when prompted for the `aitherium` MCP server (`https://mcp.aitherium.com/mcp`).
3. Run one of the starter prompts:
   - *"Triage this vendor invoice batch locally for duplicate bills and >10% unit price spikes, then export a CPA-ready CSV."*
   - *"Parse this inbound customer PO, validate SKUs against our catalog, and raise a Decision Card if the total exceeds our approval threshold."*
   - *"Walk me through the 2-hour Aither Field Partner SMB onboarding runbook with Aionyn, awwall zero-trust egress, and live trust proofs."*

## Links

- Platform & Docs: [https://aitherium.com](https://aitherium.com)
- Open-Source Toolkit (`awdk`): [https://github.com/Aitherium/awdk](https://github.com/Aitherium/awdk)
