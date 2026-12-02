---
id: K-0009
type: code-note
title: Refund totals are rounded in the invoice service, not the web app
status: approved          # proposed | approved | replaced | stopped
proposed_on: 2026-11-13
department: eng
scope: {product: payments, area: refunds}
approver: "Tomás Reyes"   # from the owners list in AGENTS.md
decided_by: "Engineering lead"
decided_where: "Support sync, 13 Nov 2026"
supersedes: 
confirmed_by: "Engineering lead"
confirmed_on: 2026-12-02
source: sources/2026-11-13-support-sync.md
review_by: 2027-03-01
---
# Refund totals are rounded in the invoice service, not the web app

**Note.** The web app sends refund amounts in cents. The invoice service rounds the GST portion. Do not round again in the web app.

**Source line.** "I'm fairly sure the invoice service rounds the GST on refunds, not the web app. I'd want to check before anyone relies on it." (sources/2026-11-13-support-sync.md)

**Checked.** The Engineering lead read the invoice service's refund calculation on 2 Dec 2026.

*Example data, made up. Paperbark and everyone in it are invented for the session series "Build your own product brain".*
