# AI Agent Instructions (Do not skip)

These instructions are for an AI coding agent to implement this project without missing files, links, or contracts.

## 1) Non-negotiable constraints
1. **Do not change** field names in `docs/FIRESTORE_SCHEMA.md`.
2. **Do not change** endpoints or payload shapes in `docs/API_CONTRACT.md`.
3. **Do not add** new order/issue statuses beyond `docs/WORKFLOWS_AND_STATUSES.md`.
4. If you introduce an import, you MUST create the referenced file in the same step.
5. Always output **full file contents**, never partial patches.
6. Every backend state change MUST write an audit log.
7. All writes that change status/substitution/issue resolution MUST happen in Cloud Functions (not direct client writes).

## 2) Implementation sequence (must follow)
- Scaffold repo → shared types → firebase init → functions routing/auth → orders → substitutions → packing → delivery → issues → UIs → seed script → optional WhatsApp.

Never start UI before backend modules exist.

## 3) Definition of “Done” per milestone
### M2 Orders end-to-end
- Restaurant can create an order and see it in its history.
- Supplier can confirm and update order statuses.
- Timeline is visible and consistent.

### M3 Substitutions
- Supplier can propose alternatives.
- Restaurant can approve/decline.
- Order status moves to NEEDS_APPROVAL when pending.
- Approvals update the order items snapshot and clear pending flags.

### M4 Packing
- Warehouse can tick items packed.
- Mark order READY.
- Audit logs show packing events.

### M5 Delivery + issues
- Delivery status updates work.
- Restaurant confirms received or opens issue.
- Supplier resolves issue and closes order.

## 4) Validation rules (must implement)
- Restaurant can only access orders for its customerId.
- Supplier users can only access within their orgId.
- Prevent invalid status transitions (use a transition map).
- Prevent approving substitutions that are not pending.
- Prevent delivering an order that isn’t OUT_FOR_DELIVERY (unless admin override).

## 5) Required audit logging
Audit must capture:
- entityType, entityId, action, actorUserId, createdAt
- small meta payload (status from->to, itemId, issue type)

Audit is append-only; clients cannot edit.

## 6) Data consistency
- Keep “snapshot” fields (customerNameSnapshot, item nameSnapshot) to preserve history.
- Use server timestamps.
- If sequential order numbers are needed, use a transaction/counter doc.

## 7) Demo-first defaults
If WhatsApp API is not enabled:
- Provide click-to-WhatsApp URLs + copyable template text.
- Ensure demo works with only web links.

## 8) Output checklist for every generation step
At the end of each step, the agent must output:
- Files created/updated (paths)
- Commands to run tests/lint/build
- Any env vars needed
- Quick manual test steps for that step
