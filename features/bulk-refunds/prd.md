# PRD: bulk refunds for wholesale orders

> Example data, made up. Approved 4 Dec 2026 by Aisha Rahman (PM). Requirement 2 updated 10 Dec 2026: the AI drafted the change after R-0031 was approved, and Aisha approved it.

## Problem

After a bad delivery run, a wholesaler refunds a trade customer's invoices one at a time. Nine invoices took most of an afternoon (sources/2026-11-30-bulk-refunds-discovery.md).

## Users

Wholesalers' accounts staff, and Paperbark's billing operations team for wholesalers on the managed billing service.

## Outcome

Refund several invoices for one trade customer in one action. Each refund still goes through the approval rule.

## Requirements

1. Choose one trade customer, then the invoices and the whole lines to refund on each (D-0045).
2. Approvals: each refund in the batch above A$2,000, excluding GST, goes to a second approver before it is paid. At or under A$2,000, one approver is enough (R-0031).
3. GST shows for each refunded line (R-0019).
4. Support can raise a bulk refund but never approve one (R-0022).
5. An invoice closed more than 90 days ago gets a credit note instead (C-0011).

## Out of scope

- Typed amounts (D-0045)
- Refunds across several trade customers at once

## We'll know it worked when

A nine-invoice refund takes minutes, not an afternoon.
