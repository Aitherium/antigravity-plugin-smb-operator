---
name: smb-lead-response
description: Score inbound trade and service leads locally using the smb.lead-response pack, draft tailored replies under SLA gating with awdesk Decision Card approval, and sync qualified leads to local SQLite or self-hosted SalesCompel CRM.
---

# SMB Lead Response (`smb.lead-response`)

Turn inbound web-form, email, and referral leads into fast, accurate, human-approved replies — synced to local SQLite or self-hosted **SalesCompel** CRM with zero per-seat SaaS lock-in.

## Prerequisites

- `awdk` installed with `smb.lead-response` enabled (`adk pack enable smb.lead-response`).
- Local service sheet (service areas/ZIPs, base rates, lead times, and qualification criteria).
- Target CRM configured: local SQLite `leads` database and/or self-hosted **SalesCompel** instance.
- `awdesk` running for outbound reply approval Decision Cards.

## Step-by-Step Procedure

### 1. Capture & Normalize Inbound Lead
Extract structured fields locally from the inbound inquiry:
- `contact_name`, `company`, `channel` (`email`, `webform`, `sms`, `phone_note`), `location_zip`, `service_requested`, `urgency`, and `estimated_budget`.
- Deduplicate against existing SQLite / `SalesCompel` contacts by email or phone before creating a new record.

### 2. Score Lead & Assign SLA Tier
Compute a deterministic 0–100 lead score using local rules:
- **Service Area Match** (+30): Inside active service ZIPs/radius.
- **Capability Match** (+25): Matches listed trade/service offerings.
- **Urgency / Timeline** (+25): Immediate or <7-day need.
- **Budget / Scope Clarity** (+20): Clear scope or commercial account indicator.

Assign SLA tier:
- **Hot (75–100)**: 15-minute response SLA.
- **Warm (45–74)**: 2-hour response SLA.
- **Nurture / Out-of-Area (<45)**: Same-day polite decline or referral.

### 3. Draft Tailored Reply & Gate Outbound Send
Draft a concise, grounded reply referencing:
- The customer's specific job/request (never a generic form letter).
- Next concrete step (site visit window, ballpark range if authorized, or clarifying questions).
- Accurate availability from the local schedule.

**Mandatory Gate**: Emit an `awdesk` Decision Card showing:
- Lead score, tier, and remaining SLA countdown
- Deduplication status (new vs. existing account)
- Full proposed outbound message
- Actions: **Approve & Send**, **Edit Draft**, or **Disqualify**

Never transmit an outbound email, SMS, or quote before the Decision Card is explicitly approved.

### 4. Sync to SQLite & `SalesCompel` CRM
After approval (or disqualification):
- Upsert the lead, score breakdown, SLA timestamp, and disposition into local SQLite.
- If `SalesCompel` is enabled, push the contact + opportunity stage (`Qualified`, `Quote Sent`, or `Disqualified`) over the local/mesh endpoint using the runtime service principal.

### 5. Emit Structured Audit Receipt
Output a receipt containing:
- Run ID, UTC timestamp, and Lead ID
- Score breakdown and SLA tier (`met` / `at_risk`)
- Decision Card ID and approval status
- SQLite row ID and `SalesCompel` record ID (if synced)
