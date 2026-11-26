---
name: smb-invoice-triage
description: Triage vendor invoices locally with zero cloud egress using the smb.invoice-triage pack — detect duplicate bills and >10% unit price spikes against historical baselines, route exceptions to awdesk Decision Cards, and export CPA-ready CSVs.
---

# SMB Invoice Triage (`smb.invoice-triage`)

Audit Accounts Payable (AP) vendor invoices completely on-premise with zero cloud egress, catching duplicate billing and stealth price creep before money leaves the bank.

## Prerequisites

- `awdk` installed with `smb.invoice-triage` enabled (`adk pack enable smb.invoice-triage`).
- `awwall` fail-closed egress profile active for the AP workload (no external cloud LLM or SaaS API egress permitted for raw invoice files).
- Historical vendor baseline table in local SQLite (`vendor_id`, `sku_or_item`, `baseline_unit_price`, `prior_invoice_numbers`).
- `awdesk` running for exception Decision Cards.

## Step-by-Step Procedure

### 1. Verify Zero-Egress Posture
Confirm that AP processing runs strictly on local inference/parsers with `awwall` blocking outbound internet egress for the triage job. Never transmit raw vendor invoices, EINs, or bank routing numbers to external cloud endpoints.

### 2. Extract & Normalize Invoice Batch
Parse each PDF, image, or CSV invoice locally into structured records:
- `vendor_name`, `invoice_number`, `invoice_date`, `due_date`, `currency`, `total_amount`, and `line_items[]` (`item_code`, `description`, `qty`, `unit_price`, `line_total`).
- Verify arithmetic integrity: `sum(line_totals) + tax + shipping == total_amount` (flag any math mismatch).

### 3. Run Duplicate & >10% Price-Spike Checks
Evaluate every invoice against the local SQLite AP ledger:
- **Exact Duplicate**: Same `(vendor_id, invoice_number)` already recorded.
- **Fuzzy / Split Duplicate**: Same `(vendor_id, total_amount)` within ±7 days with a different invoice number.
- **Unit Price Spike (>10%)**: For each line item, compute:
  $$\text{variance\_pct} = \frac{\text{unit\_price} - \text{baseline\_unit\_price}}{\text{baseline\_unit\_price}} \times 100$$
  Flag any item where `variance_pct > 10.0%` (default threshold, configurable per client).
- **New / Unmatched Vendor**: Flag any vendor not present in the approved vendor master list.

### 4. Route Exceptions to `awdesk` Decision Cards
- **Clean Invoices** (zero flags, math verified): Mark `READY_FOR_EXPORT`.
- **Flagged Invoices** (duplicate, >10% spike, math error, or unknown vendor): Hold in `EXCEPTION_QUEUE` and emit an `awdesk` Decision Card showing:
  - Vendor, invoice number, and total
  - Exact anomaly evidence (e.g., `PRICE_SPIKE: Copper Fitting 3/4" $14.90 vs $12.00 baseline (+24.2%)` or `DUPLICATE_OF: INV-2026-0412`)
  - Actions: **Hold & Dispute Vendor**, **Approve Exception (Update Baseline)**, or **Reject Duplicate**

### 5. Export CPA-Ready CSV & Audit Receipt
- Export only approved/clean invoices to a deterministic CPA-ready CSV (`vendor_name,invoice_number,invoice_date,due_date,gl_account,subtotal,tax,total,approval_status,decision_card_id`) alongside a SHA-256 checksum.
- Write exceptions to a separate `exceptions.csv` so disputed bills never slip into a payment batch.
- Emit a structured audit receipt listing batch count, clean count, held exceptions, total dollars protected from duplicates/overcharges, Decision Card IDs, and export SHA-256.
