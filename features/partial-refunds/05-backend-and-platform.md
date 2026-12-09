# 5. Backend and platform

> Example data, made up. Approved 24 Nov 2026 by Tomás Reyes (Engineering lead). Rerun 10 Dec 2026 by Aisha Rahman after R-0031 was approved, and approved again by Tomás Reyes.

- **Where the rule lives:** approvals are enforced in the payments service; the web app only displays them (K-0012).
- **Approval:** a wholesale partial refund above A$2,000, excluding GST, goes to a second approver before it is paid. At or under A$2,000, one approver is enough (R-0031).
- **Built new:** the old refund module, `refunds_v1/`, predates approvals. Don't copy it (K-0013).
- **Rounding:** GST rounding happens in the invoice service (K-0009, approved 2 Dec 2026).
- **Failures:** payment provider timeout, retry with the same refund ID; approval withdrawn, refund cancelled with an audit entry (AGENTS.md rule 3).
