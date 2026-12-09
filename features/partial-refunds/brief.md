# Feature brief: partial refunds for wholesale orders

owner: Aisha Rahman

> Example data, made up. The owner approves changes to this feature's files. When an entry they cite is replaced, the files go on her list in `brain/waiting.md`.

| Field | Value |
|---|---|
| Slug | `partial-refunds` |
| Role | PM for payments and refunds |
| Scope | `product: payments, area: refunds, client: wholesale` |
| Date | 16 Nov 2026 |

## Problem

Paperbark refunds whole invoices only. When a pallet arrives short or damaged, a wholesaler refunds the whole invoice and re-invoices the rest. Their trade customers get confused, and the paperwork doubles.

## Desired outcome

A wholesaler refunds the affected lines from the invoice page, with GST shown per refunded line, and the right approvals.

## In scope

- Refunding whole lines (with quantity) on a wholesale invoice
- Approvals, audit and GST per refunded line
- Closed invoices, within the window allowed

## Out of scope

- Typed refund amounts
- Refunds on standard-plan invoices (later)

## Sources

- sources/2026-10-21-design-review-refunds.md

## Steps

| Step | File | Status | Approved by | Date |
|---|---|---|---|---|
| 1. Executive summary (first pass) | 01-executive-summary.md | approved | Aisha Rahman (PM) | 2026-11-20 |
| 2. Feature intent | 02-feature-intent.md | approved | Aisha Rahman (PM) | 2026-11-20 |
| 3. Impact on the current product | 03-impact-on-current-product.md | approved | Aisha Rahman (PM) | 2026-11-23 |
| 4. Frontend and UX | 04-frontend-and-ux.md | approved | Hana Kim (Design lead) | 2026-11-23 |
| 5. Backend and platform | 05-backend-and-platform.md | approved | Tomás Reyes (Engineering lead) | 2026-12-10 (rerun; first 2026-11-24) |
| 6. System impact | 06-system-impact.md | approved | Tomás Reyes (Engineering lead) | 2026-11-24 |
| 7. Data | 07-data.md | approved | Tomás Reyes (Engineering lead) | 2026-11-25 |
| 8. Implementation plan | 08-implementation-plan.md | approved | Tomás Reyes (Engineering lead) | 2026-12-10 (rerun; first 2026-11-25) |
| 9. Delivery backlog | 09-delivery-backlog.md | approved | Aisha Rahman (PM) | 2026-11-26 |
| 1. Executive summary (final pass) | 01-executive-summary.md | approved | Aisha Rahman (PM) | 2026-11-26 |
