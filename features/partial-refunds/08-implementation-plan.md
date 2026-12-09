# 8. Implementation plan

> Example data, made up. Approved 25 Nov 2026 by Tomás Reyes (Engineering lead). Rerun 10 Dec 2026 by Aisha Rahman after R-0031 was approved, and approved again by Tomás Reyes.

1. Payments service: refund lines and the approval check. Send wholesale partial refunds above A$2,000, excluding GST, to a second approver; at or under, one approver is enough (R-0031). Enforced in the service (K-0012). Build it new: don't copy `refunds_v1/` (K-0013).
2. Invoice service: refund documents with GST per line (R-0019).
3. Web app: the line-level refund action on the invoice page (D-0039), hiding approve for support (R-0022).
4. Closed invoices: the 90-day window, then credit notes (C-0011).
5. Roll out behind a flag to three managed-billing wholesalers, then everyone. Roll back by turning the flag off.
