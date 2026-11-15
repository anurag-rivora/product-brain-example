---
id: K-0007
type: code-note
title: The old pricing module is still in the repo, and nothing calls it
status: approved
department: eng
scope: {product: billing, area: pricing}
confirmed_by: "Engineering lead"
confirmed_on: 2026-10-05
source: Code walk-through, Oct 2026 (not kept in this example)
review_by: 2027-04-05
---
# The old pricing module is still in the repo, and nothing calls it

**Note.** `pricing_v1/` is from 2015. Nothing calls it. Do not extend it or copy its rules; current pricing lives in the invoice service.

*Example data, made up. Paperbark and everyone in it are invented for the session series "Build your own product brain".*
