# DryProTek One: feature overview (sanitized)

## Claim lifecycle
Lead -> Claim -> Insurance review -> (Litigation) -> Closed. Moving a card backwards on the board asks for a note; closing opens a confirmation form and only a human can close.

## Claim file
Header with status and balance, tabs (summary, insurance data, documents, billing, tasks, timeline), checklist of required documents per stage, SLA alerts when a task or stage is late.

## Collections
Invoices and payments per claim, balance, aging buckets 0-30 / 31-60 / 61-90 / 90+, grouped by payer.

## Channel attribution
Each lead, claim and project records how the customer found the company (Google Maps, web, partner referral, insurance, social, other), whether it was booked, and the invoiced value. Finanzas reports leads, booked, invoiced and conversion per channel.

## Safety model
- Bots have scoped API keys; delete and close are blocked server-side.
- Records are only added or upserted by id; duplicates are flagged, never merged or deleted.
- Nothing is published until tests pass and the founder says yes.
