# Tech spec: bulk refunds for wholesale orders

> Example data, made up. Draft, being written since 7 Dec 2026 by Aisha Rahman with Claude, from the approved PRD. Not approved yet.

| Section | Status |
|---|---|
| 1. Flow and API | drafted 7 Dec |
| 2. Data | not written yet |
| 3. Approvals | not written yet |
| 4. Failures and retries | not written yet |
| 5. Rollout | not written yet |

## 1. Flow and API

- The web app sends one bulk request: the trade customer, and for each invoice the lines and quantities (D-0045).
- The payments service creates one refund per invoice, linked by a batch ID, so each refund keeps its own approval, audit entry and GST per line (K-0012, R-0019; AGENTS.md rule 3).
- Built new in the payments service. Don't copy `refunds_v1/` (K-0013).
