---
name: smb-order-intake
description: Run local-first SMB order and quote intake using the smb.order-intake pack — parse inbound POs/RFQs, validate SKUs and pricing against a local catalog, gate over-threshold orders with awdesk Decision Cards, and log approved orders to a SQLite ledger with a structured audit receipt.
---

# SMB Order Intake (`smb.order-intake`)

Process inbound customer purchase orders (POs) and quote requests locally without sending pricing catalogs or customer terms to cloud SaaS.

## Prerequisites

- `awdk` installed with the `smb.order-intake` tool pack enabled (`adk pack enable smb.order-intake`).
- Local product catalog (CSV or SQLite) containing `sku`, `description`, `unit_price`, `min_margin_pct`, and `stock_qty`.
- Client approval policy (default: `auto_approve_max = $2,500`, `require_sku_match = true`, `allow_backorder = false`).
- `awdesk` running locally for human-in-the-loop Decision Cards.

## Step-by-Step Procedure

### 1. Ingest & Parse Locally
Run the `smb.order-intake` parser against the inbound PO/RFQ text, PDF, or email export:
- Extract `customer_name`, `po_number`, `requested_delivery_date`, `payment_terms`, and `line_items[]` (`sku`, `qty`, `quoted_unit_price`).
- Reject or flag malformed lines (missing quantity, negative numbers, ambiguous currency) before calculation.

### 2. Validate SKUs, Pricing & Stock
Compare every line item against the local catalog:
- **SKU Check**: Flag any unrecognized or discontinued SKU.
- **Price Variance Check**: Compare `quoted_unit_price` against catalog `unit_price`; flag discounts exceeding the client's allowed margin floor.
- **Inventory Check**: Flag lines where `qty > stock_qty` (backorder risk).
- Compute `subtotal`, `tax_estimate`, and `order_total`.

### 3. Gate with `awdesk` Decision Cards
Evaluate the approval policy:
- **Gate Triggered** if ANY of the following hold:
  - `order_total > auto_approve_max`
  - One or more unknown/discontinued SKUs
  - Unit price below margin floor or non-standard payment terms
  - Backorder required
- When gated, emit an `awdesk` Decision Card containing:
  - Customer, PO number, and calculated total
  - Exact list of triggered flags (e.g., `OVER_THRESHOLD: $4,820 > $2,500`)
  - Line-item summary table
  - Explicit actions: **Approve & Commit**, **Request Revision**, or **Reject**
- **Do NOT write to the approved ledger or send a customer confirmation until the Decision Card returns `approved`.**

### 4. Commit to SQLite Ledger
Once policy passes (or Decision Card is `approved`):
- Insert an idempotent record keyed on `(customer_id, po_number)` into the local SQLite `orders` and `order_lines` tables.
- Record `decision_card_id` (or `AUTO_UNDER_THRESHOLD`), `approved_by`, and `approved_at_utc`.
- Never duplicate an already-logged PO number; surface existing ledger entry ID if re-submitted.

### 5. Emit Structured Audit Receipt
Output a concise receipt with:
- Run ID, UTC timestamp, and PO number
- Validation summary (SKUs matched, variance flags, stock status)
- Decision Card ID and disposition
- SQLite ledger row ID (or `HOLD_PENDING_APPROVAL` if awaiting human click)
