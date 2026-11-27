# Handoff: partial refunds for wholesale orders

> Example data, made up. Built by the `write-handoff` skill from approved steps only. Do not edit by hand. Rebuild it if a step changes.

**Built on:** 27 Nov 2026. **Approved steps used:** 01 (final pass), 02, 03, 04, 05, 06, 07, 08, 09.

## Objective

Let wholesalers refund whole lines on a wholesale invoice from the invoice page, with GST per refunded line and the right approvals. Build in the sprint starting 30 Nov.

## Plan

1. Payments service: refund lines and the approval check. Build the second-approval step for every wholesale partial refund (R-0023), enforced in the service (K-0012). Build it new: don't copy `refunds_v1/` (K-0013).
2. Invoice service: refund documents with GST per line (R-0019).
3. Web app: the line-level refund action on the invoice page (D-0039), hiding approve for support (R-0022).
4. Closed invoices: the 90-day window, then credit notes (C-0011).
5. Roll out behind a flag to three managed-billing wholesalers, then everyone. Roll back by turning the flag off.

## Rules that apply (in full)

- **R-0019 (must).** GST shows on every invoice line. Every line on an invoice, credit note or refund shows its GST amount. A total-only GST figure is not enough.
- **R-0023 (must).** Wholesale refunds need a second approver. A refund for a wholesale order cannot be paid until a second person, different from the requester, approves it. Applies to every refund path for wholesale orders.
- **R-0022 (must).** Support can raise a refund but never approve one. Support staff can raise a refund request. They can never be the approver on any refund.

## Decisions and notes that apply

- D-0039: refund actions sit on the invoice page, beside the lines they refund.
- D-0045: partial refunds for wholesale orders refund whole lines only, never a typed amount.
- C-0011: a partial refund can be issued up to 90 days after an invoice closes; after that, it needs a credit note.
- K-0012: refund approvals are enforced in the payments service; the web app only displays them.
- K-0013: the old refund module, `refunds_v1/`, predates approvals. Don't copy it.

## Open questions

| id | question | blocking | owner_role |
|---|---|---|---|
| FQ-1 | What does the invoice line show while a refund waits for approval? | no | Design lead |
| FQ-2 | Where is GST rounded on a refund? | no | Engineering lead |

## Steps not needed

None.

## Stop and ask if unsure

If anything here is unclear, conflicts with the code, or touches an area not listed, stop and ask the feature owner before continuing. Do not guess.
