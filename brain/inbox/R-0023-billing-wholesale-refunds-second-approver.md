---
id: R-0023
type: rule
title: Wholesale refunds need a second approver
severity: must            # must | should | advisory
status: proposed          # proposed | approved | replaced | stopped
proposed_on: 2026-11-19
department: billing
scope: {product: payments, area: refunds, client: wholesale}
approver: "Ruth Adeyemi"   # from the owners list in AGENTS.md
decided_by: "Head of Billing"
decided_where: "Team chat, #billing-dev, 3 Nov 2026, 14:09 (link in the source)"
supersedes: 
owner: 
confirmed_by: 
confirmed_on: 
source: sources/2026-11-03-billing-dev-thread.md
review_by: 2027-05-20
---
# Wholesale refunds need a second approver

**Rule.** A refund for a wholesale order cannot be paid until a second person, different from the requester, approves it.

**Applies to.** Every refund path for wholesale orders: the web app, the support tool and any bulk refund.

**Source line.** "Yes, but wholesale refunds need a second approver. They always have." (sources/2026-11-03-billing-dev-thread.md)

**Approver.** Ruth Adeyemi, from the owners list (department billing). She gave the answer in the thread.

**Why now.** Testing on 19 Nov paid a A$9,600 wholesale partial refund with one approver. Nothing written down said otherwise.

**Would replace** nothing.

*Example data, made up. Paperbark and everyone in it are invented for the session series "Build your own product brain".*
