# Full Plan

## 0) North Star
Build a **WhatsApp-first order inbox** for Bahrain food suppliers (vegetables + meat/seafood + consumables) that turns chaotic chats into **structured tickets** with:
- order intake
- substitutions approval
- packing checklist
- dispatch + delivery confirmation
- issue tickets + resolution

Design for Bahrain reality:
- customers prefer WhatsApp
- suppliers want visibility, fewer mistakes, faster confirmations
- “show me first” market → demo must feel real quickly

---

## 1) Product modes
### Mode A — MVP / Pilot (no WhatsApp API required)
- Restaurant orders via **mobile web link** shared on WhatsApp.
- Supplier manages everything in a **dashboard**.
- Messages are sent manually using “click-to-WhatsApp” + templates.

### Mode B — WhatsApp Automation (Phase 2)
- WhatsApp Cloud API webhook creates tickets from inbound messages.
- Automated status updates, reminders, and structured intake flows.

---

## 2) Users & roles
### Restaurant
- Buyer: create orders, approve substitutions, confirm delivery, open issues.

### Supplier
- Owner/Admin: full access + reports + settings
- Sales: confirm orders, propose substitutions, message customers
- Warehouse: pick/pack checklist
- Driver: delivery status + proof
- Viewer: read-only

---

## 3) Critical workflows
### 3.1 Order creation
1. Restaurant selects items, quantities, units, notes
2. Picks delivery date + time window
3. Shares/chooses location pin
4. Submit → ticket number + status `NEW`

### 3.2 Confirmation + substitution approval
- Supplier marks each item: available / out of stock
- If out of stock → propose alternative(s)
- Restaurant approves/declines alternatives
- While waiting: status `NEEDS_APPROVAL`

### 3.3 Warehouse packing checklist
- Pick list grouped by category (veg / meat / seafood / consumables)
- Mark items packed
- Order becomes `READY`

### 3.4 Dispatch + delivery
- Assign driver
- Status transitions: `OUT_FOR_DELIVERY` → `DELIVERED`
- Customer confirms `Received` or flags a `Problem`

### 3.5 Issues
- Missing / Damaged / Wrong item / Quality
- Supplier resolves by: replace / credit / reject
- Resolution recorded in audit log

---

## 4) MVP scope (must-have)
### Restaurant (mobile web)
- Phone OTP login
- Catalog + search + categories
- Favorites + “Repeat last order”
- Cart (qty/unit + item notes)
- Schedule (date/window + location pin + order notes)
- Order list + order details + status timeline
- Delivery confirmation (Received / Problem)
- Issue creation with optional photo

### Supplier (web dashboard)
- Orders inbox with filters
- Order detail view (timeline, items, notes, actions)
- Substitution proposal builder
- Packing checklist view (today)
- Dispatch view (assign driver, set statuses)
- Issues inbox + resolution actions
- Customers + Products management (basic)
- Audit log + daily report

---

## 5) Differentiators (what makes it sell)
- **No lost orders** (ticket number + statuses)
- **Substitution approval flow** (no endless back-and-forth)
- **Packing checklist** (reduces missing/wrong items)
- **Delivery confirmation** + issue tickets (reduces disputes)
- **Repeat order** (restaurants reorder weekly/daily)

---

## 6) Architecture recommendation (when coding)
- Web-first: Next.js apps (Restaurant + Supplier) + Firebase backend
- Firestore for tickets + subcollections for items
- Cloud Functions for:
  - status transitions
  - audit logs (append-only)
  - WhatsApp webhook + message sending (Phase 2)

---

## 7) Demo strategy (Bahrain “show me”)
### Demo script (5 minutes)
1) Place an order from restaurant phone
2) See it appear instantly in supplier inbox (Ticket #1024)
3) Mark one item out of stock → propose alternative
4) Approve alternative from restaurant side
5) Warehouse packing checklist → mark packed
6) Dispatch → out for delivery
7) Restaurant confirms received
8) Show order history + “Repeat last order”

Your demo must include:
- realistic products list
- realistic customers/restaurants
- clear statuses + timeline
- substitutions + packing

---

## 8) Monetization (simple)
- Monthly subscription per supplier (staff seats)
- Optional add-ons:
  - WhatsApp automation pack (Phase 2)
  - driver routing
  - collections/credit tracking
  - customer-specific price lists

---

## 9) Build milestones (follow strictly)
### M1 — Foundation
- Monorepo scaffold + shared types
- Firebase Auth configured
- Firestore base collections created

### M2 — Orders end-to-end (no substitutions)
- Restaurant creates order → supplier updates statuses → restaurant views timeline

### M3 — Substitutions
- Supplier proposes alternatives → restaurant approves/declines → audit log

### M4 — Packing checklist
- Warehouse marks items packed → order ready

### M5 — Delivery confirmation + issues
- Customer confirms received or opens issue → supplier resolves → close

### M6 — WhatsApp integration (optional)
- Webhook, templates, automated messages, daily summaries

---

## 10) Acceptance criteria (for “pilot-ready”)
- Every order has ticket number + timeline
- Substitutions can be proposed and approved
- Packing checklist exists and changes status
- Delivery confirmation + issues exist
- Owner can open dashboard and see “Today / Late / Needs approval / Issues”
