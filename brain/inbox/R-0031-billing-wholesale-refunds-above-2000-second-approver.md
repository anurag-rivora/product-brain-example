---
id: R-0031
type: rule
title: Wholesale refunds above A$2,000 (excluding GST) need a second approver
severity: must            # must | should | advisory
status: proposed          # proposed | approved | replaced | stopped
proposed_on: 2026-12-08
department: billing
scope: {product: payments, area: refunds, client: wholesale}
approver: "Ruth Adeyemi"   # from the owners list in AGENTS.md
decided_by: "Finance, at month end, passed on by the Head of Billing"
decided_where: "Team chat, #billing-dev, 8 Dec 2026, 10:42 (link in the source)"
supersedes: R-0023
owner: 
confirmed_by: 
confirmed_on: 
source: sources/2026-12-08-billing-dev-thread.md
review_by: 2027-06-09
---
# Wholesale refunds above A$2,000 (excluding GST) need a second approver

**Rule.** A refund for a wholesale order above A$2,000, excluding GST, cannot be paid until a second person, different from the requester, approves it. At or under A$2,000, one approver is enough.

**Applies to.** Every refund path for wholesale orders: the web app, the support tool and any bulk refund.

**Source line.** "Not for that. Finance changed it at month end: second approver only above $2,000 ex GST now. Under that, one approver is enough." (sources/2026-12-08-billing-dev-thread.md)

**Captured.** At the end of Aisha Rahman's session on the bulk-refunds tech spec, 8 Dec 2026.

**Approver.** Ruth Adeyemi, from the owners list (department billing). Finance made the call; Ruth passed it on.

**Would replace R-0023**, wholesale refunds need a second approver, in the same scope. Until Ruth approves, the work keeps using R-0023.

**To confirm with the approver:** the date it applies from (the thread says "at month end").

*Example data, made up. Paperbark and everyone in it are invented for the session series "Build your own product brain".*
