# 8. Implementation plan

> Example data, made up. Approved 25 Nov 2026 by Tomás Reyes (Engineering lead).

1. Payments service: refund lines and the approval check. Build the second-approval step for every wholesale partial refund (R-0023), enforced in the service (K-0012). Build it new: don't copy `refunds_v1/` (K-0013).
2. Invoice service: refund documents with GST per line (R-0019).
3. Web app: the line-level refund action on the invoice page (D-0039), hiding approve for support (R-0022).
4. Closed invoices: the 90-day window, then credit notes (C-0011).
5. Roll out behind a flag to three managed-billing wholesalers, then everyone. Roll back by turning the flag off.
