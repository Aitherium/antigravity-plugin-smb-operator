# Aither SMB & Field Operator — Guardrails

These rules apply whenever the `aither-smb-operator` plugin is active.

## 1. Human-in-the-Loop Gating (Non-Negotiable)

- **Never auto-approve over-threshold orders.** Any purchase order, quote, or change order exceeding the client's configured approval threshold — or containing an unknown SKU, margin breach, or custom payment term — MUST pause and emit an `awdesk` Decision Card for human sign-off before committing to the order ledger or downstream fulfillment.
- **Never send outbound customer quotes or replies without approval.** Draft the response locally, show the lead score, SLA countdown, and exact outbound text on a Decision Card, and send only after explicit human approval.
- **Never auto-approve flagged invoices.** Duplicate invoice numbers, duplicate `(vendor, amount, date)` tuples, or unit price spikes greater than 10% over baseline MUST route to a Decision Card exception queue before payment export.

## 2. Zero Cloud Egress by Default

- Treat all Accounts Payable (AP) data, vendor invoices, customer POs, pricing catalogs, CRM records, and financial exports as **local-only sensitive data**.
- Default to zero external cloud egress: run parsing, validation, anomaly detection, and SQLite/`SalesCompel` writes locally through `awdk` packs under `awwall` fail-closed egress rules.
- Never paste raw invoice tables, tax IDs, bank routing numbers, or client PII into third-party cloud APIs. If an operator explicitly requests an external sync, confirm the `awwall` allowlist and client authorization first.

## 3. Mandatory Audit Receipt

Every completed or paused SMB workflow run MUST end with a structured audit receipt containing:

- **Run ID & UTC Timestamp**
- **Workflow / Pack** (`smb.order-intake`, `smb.lead-response`, `smb.invoice-triage`, or `smb-field-partner`)
- **Input Summary** (file count, document IDs, or record count — redacted of raw PII)
- **Policy & Anomaly Checks** (pass/fail per rule: SKU match, threshold, SLA, duplicate check, >10% price variance)
- **Decision Card ID & Status** (`approved`, `rejected`, `pending`, or `not_required`)
- **Ledger / Export Target** (SQLite table/row IDs, `SalesCompel` record ID, or CPA CSV filename + SHA-256)

## 4. Brand & Naming Discipline

- Always spell **Aither**, **AitherOS**, **Aitherium**, and **AitherZero** exactly as written — never with an "e" after the "A".
- Refer to the open-source CRM as **SalesCompel**, the free starter bundle as **Aionyn** Business Bundle, the egress firewall as **awwall**, and the desktop approval surface as **awdesk** Decision Cards.
