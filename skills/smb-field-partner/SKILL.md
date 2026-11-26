---
name: smb-field-partner
description: Execute the 2-hour Aither Field Partner SMB onboarding runbook — provision the free Aionyn Business Bundle, deploy awnix/awconnect, lock down with awwall + SecOps Suite + Security Stack, enable a vertical pack and .anb Agent Notebook, pass 3 live trust proofs, and structure Field Partner economics.
---

# Aither Field Partner — 2-Hour SMB Onboarding Runbook

A repeatable, fixed-scope deployment playbook for MSPs, IT integrators, and local AI consultants to take an SMB from zero to a verified, zero-trust local AI back-office in **2 hours** — with zero per-seat cloud SaaS lock-in.

## Target Outcome

By minute 120, the client owns a local, hardened AitherOS node running one high-ROI back-office workflow (`smb.order-intake`, `smb.lead-response`, or `smb.invoice-triage`), gated by clickable `awdesk` Decision Cards, audited by an executable `.anb` Agent Notebook, and verified by **3 live trust proofs**.

---

## 2-Hour Deployment Timeline

### Phase 1 (00:00–00:25) — Provision `Aionyn` Business Bundle & Local Node
1. Enroll the client under the free **Aionyn Business Bundle** (no per-seat cloud meter for core local packs).
2. Install the local runtime:
   - **Windows PCs**: Deploy `awnix` (WSL2 isolated runtime) or native `awconnect`.
   - **Linux / macOS / Mini-PC**: Run `awconnect` + `adk onboard --quick` and verify hardware with `adk doctor`.
3. Install `awdesk` on the owner's or office manager's workstation so Decision Cards pop directly on their desktop.
4. Confirm local model serving (e.g., Ollama / llama.cpp) passes a live local round-trip.

### Phase 2 (00:25–00:55) — Sovereign Zero-Trust Hardening
1. **Network Overlay (`AitherMesh`)**: Join the office node and management workstation onto a private WireGuard `AitherMesh` overlay (no exposed public ports).
2. **Fail-Closed Egress (`awwall`)**: Apply an `awwall` egress allowlist restricting sensitive AP/PO/CRM workloads to loopback + approved mesh/update hosts only.
3. **Defense & Monitoring (`SecOps Suite` + `Security Stack`)**: Enable `SecOps Suite` and `Security Stack` baseline checks (secret-leak scanning, egress audit logging, and immutable run receipts).
4. Optional CRM: Stand up self-hosted **SalesCompel** if the client is replacing per-seat SaaS CRM seats.

### Phase 3 (00:55–01:30) — Vertical Pack & `.anb` Agent Notebook
1. Enable the client's highest-pain vertical pack (`smb.order-intake`, `smb.lead-response`, or `smb.invoice-triage`).
2. Load real client reference data locally (product/SKU catalog, service ZIPs & rates, or last 90 days of vendor invoice baselines).
3. Configure approval thresholds (`auto_approve_max`, SLA timers, >10% price-spike rule) in `awsettings`.
4. Attach a reviewable, re-runnable **Agent Notebook (`.anb`)** so the owner can inspect every step, replay a run, or export an audit trail for their CPA.

### Phase 4 (01:30–02:00) — Execute the 3 Live Trust Proofs
Never hand off a node on slides or promises. Run and record all three live proofs in front of the owner:

1. **Proof 1 — Zero-Egress Proof (`awwall`)**: Trigger a test invoice/PO run while monitoring `awwall` logs; demonstrate that sensitive client data stays 100% local and unauthorized outbound hosts are blocked fail-closed.
2. **Proof 2 — Human-in-the-Loop Gate (`awdesk`)**: Submit a deliberate over-threshold PO, outbound lead reply, or >10% price-spike invoice; show the workflow pausing until the owner clicks **Approve** or **Hold** on their live Decision Card.
3. **Proof 3 — End-to-End Business Value & Audit Receipt**: Run one clean real-world document all the way to the SQLite ledger / `SalesCompel` record / CPA-ready CSV and show the structured audit receipt with SHA-256 checksum.

---

## Field Partner Economics

Local AI consultants and MSPs keep the implementation margin instead of handing 80% of client spend to per-seat cloud vendors:

| Revenue Stream | Typical SMB Pricing | Partner Margin Profile |
| :--- | :--- | :--- |
| **2-Hour Quick-Start Setup** (1 vertical pack + `awwall` + 3 live proofs) | \$1,500 – \$3,000 fixed fee | ~85–95% (repeatable `.anb` playbook) |
| **Additional Vertical Packs** (Order + Lead + Invoice + `SalesCompel`) | \$750 – \$1,500 per pack | ~90% (shared local runtime & catalog) |
| **Managed Local AI Retainer** (monitoring, baseline updates, `SecOps Suite` reviews) | \$350 – \$750 / month per client | High recurring margin, \$0 per-seat cloud tax |

### Positioning Against Cloud-Only Suites
- **Client owns the data & hardware**: Sensitive AP, customer lists, and margins never train or transit third-party clouds.
- **Flat local economics**: Adding 5 office staff to `awdesk` Decision Cards or `SalesCompel` does not multiply a monthly SaaS bill.
- **Auditable governance**: Every exception has a clicked Decision Card and a CPA-ready receipt.
