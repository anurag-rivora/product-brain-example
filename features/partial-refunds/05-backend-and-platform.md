# 5. Backend and platform

> Example data, made up. Approved 24 Nov 2026 by Tomás Reyes (Engineering lead).

- **Where the rule lives:** approvals are enforced in the payments service; the web app only displays them (K-0012).
- **Approval:** every wholesale partial refund goes to a second approver before it is paid (R-0023).
- **Built new:** the old refund module, `refunds_v1/`, predates approvals. Don't copy it (K-0013).
- **Rounding:** GST rounding happens in the invoice service. To be confirmed: K-0009 is still a proposal, so this step does not rely on it.
- **Failures:** payment provider timeout, retry with the same refund ID; approval withdrawn, refund cancelled with an audit entry (AGENTS.md rule 3).
