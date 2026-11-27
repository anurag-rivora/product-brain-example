# 1. Executive summary: partial refunds for wholesale orders

> Example data, made up. Final pass, approved 26 Nov 2026 by Aisha Rahman (PM).

- **What:** wholesalers refund whole lines on a wholesale invoice, from the invoice page (D-0045, D-0039).
- **Why now:** refunding a whole invoice and re-invoicing the rest doubles wholesalers' paperwork and confuses their customers (brief).
- **Biggest delivery risk:** approvals and GST per line must match on every path, including closed invoices (see steps 5 and 7). The first build, from the old spec, missed the approval step.
- **Ready to build:** yes, with one non-blocking question open (FQ-1, what the invoice line shows while waiting for approval).
- **Decision asked:** build in the sprint starting 30 Nov.
