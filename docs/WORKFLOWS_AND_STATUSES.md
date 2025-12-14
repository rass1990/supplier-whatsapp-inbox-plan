# Workflows & Statuses

## Order statuses
- NEW
- NEEDS_APPROVAL (substitution pending)
- CONFIRMED
- PACKING
- READY
- OUT_FOR_DELIVERY
- DELIVERED
- ISSUE_OPEN
- CLOSED
- CANCELLED

## Issue statuses
- OPEN
- UNDER_REVIEW
- APPROVED_REPLACE
- APPROVED_CREDIT
- REJECTED
- RESOLVED

## Required transitions (guardrails)
- NEW -> CONFIRMED (supplier)
- NEW -> NEEDS_APPROVAL (supplier triggers substitution)
- NEEDS_APPROVAL -> CONFIRMED (restaurant decision resolves pending)
- CONFIRMED -> PACKING (warehouse)
- PACKING -> READY (warehouse)
- READY -> OUT_FOR_DELIVERY (supplier/dispatch)
- OUT_FOR_DELIVERY -> DELIVERED (driver or supplier)
- DELIVERED -> CLOSED (auto if no issues after X hours/days OR manual)
- Any -> CANCELLED (admin only, with reason)

## Substitution lifecycle
- Supplier flags item OUT_OF_STOCK
- Create substitution request (PENDING)
- Restaurant action:
  - APPROVED -> item becomes SUBSTITUTED (snapshot chosen item)
  - DECLINED -> either cancel item or propose different alternative

## Delivery confirmation logic
- Restaurant confirmation sets:
  - deliveredConfirmedByCustomer = true
  - deliveredConfirmedAt timestamp
- If restaurant reports problem:
  - create issue, set order flag hasIssueOpen = true, status becomes ISSUE_OPEN

## Audit log rules (important)
Write an audit record for:
- any status change
- any substitution proposed/decided
- any packing completion
- any issue opened/resolved
Audit logs are append-only.
