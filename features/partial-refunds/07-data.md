# 7. Data

> Example data, made up. Approved 25 Nov 2026 by Tomás Reyes (Engineering lead).

- **Added:** refund lines (invoice line, quantity, amount in cents, GST in cents) so every refunded line carries its own GST (R-0019; AGENTS.md rule 2).
- **Changed:** a refund can now cover part of an invoice.
- **Closed invoices:** allowed up to 90 days after closing; after that, a credit note (C-0011).
- **Reversible:** yes; the new table can be dropped while no partial refunds exist.
