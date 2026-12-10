# Tech spec: bulk refunds for wholesale orders

> Example data, made up. Draft, being written since 7 Dec 2026 by Aisha Rahman with Claude, from the approved PRD. Not approved yet.

| Section | Status |
|---|---|
| 1. Flow and API | drafted 7 Dec |
| 2. Data | drafted 8 Dec |
| 3. Approvals | drafted 10 Dec |
| 4. Failures and retries | not written yet |
| 5. Rollout | not written yet |

## 1. Flow and API

- The web app sends one bulk request: the trade customer, and for each invoice the lines and quantities (D-0045).
- The payments service creates one refund per invoice, linked by a batch ID, so each refund keeps its own approval, audit entry and GST per line (K-0012, R-0019; AGENTS.md rule 3).
- Built new in the payments service. Don't copy `refunds_v1/` (K-0013).

## 2. Data

- **Added:** a refund batch (trade customer, requested by, created at), and a batch ID on each refund.
- Amounts in cents (AGENTS.md rule 2). Refund lines as in partial refunds, each with its GST (R-0019).

## 3. Approvals

- Each refund in the batch is checked on its own. Above A$2,000, excluding GST, it waits for a second approver; at or under, one approver is enough (R-0031).
- Enforced in the payments service; the web app shows each refund's status (K-0012).
- Support can raise a batch but never approve a refund in it (R-0022).
