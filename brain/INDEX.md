# Brain index

> Example data, made up.

One row per approved, replaced or stopped entry. The AI reads this file first, filters by scope and status, and opens only matching approved entries. Proposals wait in `brain/inbox/` and get a row only once approved.

| id | title | type | department | scope | status | review_by |
|---|---|---|---|---|---|---|
| C-0008 | What does "active customer" mean? | clarification | product | reporting, definitions | approved | 2027-02-11 |
| C-0011 | Can a partial refund be issued after an invoice is closed? | clarification | billing | payments, refunds | approved | 2027-03-01 |
| C-0012 | Do "trade customer" and "wholesale customer" mean the same thing? | clarification | sales | billing and payments, glossary | approved | 2027-07-14 |
| C-0014 | Where does a refund to an expired card go? | clarification | support | payments, refunds | approved | 2027-05-13 |
| D-0017 | Legacy-plan customers move to email-only invoices from 1 January 2027 | decision | billing | billing, invoicing, legacy-plan | replaced | |
| D-0039 | Refund actions sit on the invoice page, beside the lines they refund | decision | design | payments, refunds | approved | 2027-04-21 |
| D-0040 | Trade agreements renew on 1 July each year, and price changes are announced 60 days ahead | decision | sales | billing, pricing, trade-plan | approved | 2027-06-01 |
| D-0042 | Legacy-plan customers keep paper invoices until June 2027 | decision | billing | billing, invoicing, legacy-plan | approved | 2027-02-12 |
| D-0045 | Partial refunds for wholesale orders refund whole lines only, never a typed amount | decision | product | payments, refunds, wholesale | approved | 2027-05-10 |
| K-0007 | The old pricing module is still in the repo, and nothing calls it | code-note | eng | billing, pricing | approved | 2027-04-05 |
| K-0009 | Refund totals are rounded in the invoice service, not the web app | code-note | eng | payments, refunds | approved | 2027-03-01 |
| K-0012 | Refund approvals are enforced in the payments service. The web app only displays them | code-note | eng | payments, refunds | approved | 2027-03-28 |
| K-0013 | The old refund module is still in the repo, nothing calls it, and it predates approvals | code-note | eng | payments, refunds | approved | 2027-05-20 |
| R-0019 | GST shows on every invoice line | rule (must) | billing | billing, invoicing, AU | approved | 2026-12-15 |
| R-0022 | Support can raise a refund but never approve one | rule (must) | support | payments, refunds | approved | 2027-05-20 |
| R-0023 | Wholesale refunds need a second approver | rule (must) | billing | payments, refunds, wholesale | replaced | |
| R-0031 | Wholesale refunds above A$2,000 (excluding GST) need a second approver | rule (must) | billing | payments, refunds, wholesale | approved | 2027-06-09 |

Status values: `proposed`, `approved`, `replaced`, `stopped`.

**Next free IDs:** D-0046, R-0032, C-0015, K-0014, Q-0005. This example keeps only some of Paperbark's entries, so the IDs have gaps. Rules R-0024 to R-0030 were added in other areas and aren't kept here.
