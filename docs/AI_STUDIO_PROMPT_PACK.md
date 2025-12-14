# Google AI Studio Prompt Pack (Step-by-step)

Goal: Generate the code repo in consistent chunks without missing files or breaking contracts.

## Global rules to include in EVERY prompt
- Follow `docs/API_CONTRACT.md` exactly.
- Follow `docs/FIRESTORE_SCHEMA.md` exactly.
- Keep field names stable.
- Put shared types in `packages/shared`.
- Do not invent new endpoints or statuses.
- If a file is referenced by imports, it MUST be created.
- Always output FULL files (not patches).
- Keep a running checklist of produced files per step.

---

## Step 1 — Monorepo scaffold
Prompt:
"Create a Node.js monorepo using npm workspaces for:
- apps/restaurant (Next.js + TS)
- apps/supplier (Next.js + TS)
- functions (Firebase Functions + TS)
- packages/shared (TS types)
Include: root package.json, tsconfig base, eslint/prettier optional, .env.example, .gitignore, README with run commands."

Deliverable: complete file set for scaffold.

---

## Step 2 — Shared types + constants
Prompt:
"Implement packages/shared with:
- types: Order, OrderItem, Issue, Product, Customer, User
- constants: statuses, categories, units
- zod schemas for API validation
Export everything from packages/shared/src/index.ts."

Deliverable: full files under packages/shared.

---

## Step 3 — Firebase init (client + admin)
Prompt:
"Add firebase client initialization for both apps, and firebase admin initialization for functions.
Create:
- apps/*/src/lib/firebaseClient.ts
- functions/src/db/firestore.ts (admin)
- functions/src/db/storage.ts (admin)
Do not hardcode secrets; use env vars."

---

## Step 4 — Functions core: HTTP routing + auth
Prompt:
"Create functions/src/index.ts exposing an Express app with routes matching docs/API_CONTRACT.md.
Add middleware to verify Firebase ID token.
Add org/role checks based on orgs/{orgId}/users/{userId}.
Add shared error handler."

---

## Step 5 — Orders module
Prompt:
"Implement orders module (controller/service/repo/types) matching API contract and schema.
Support create/list/get/updateStatus/assign. Write audit logs."

---

## Step 6 — Substitutions module
Prompt:
"Implement substitutions propose/approve/decline and enforce order status transitions and flags."

---

## Step 7 — Packing module
Prompt:
"Implement packing endpoints and keep packed state on order items. Mark READY."

---

## Step 8 — Delivery module
Prompt:
"Implement delivery endpoints and customerConfirm. Create delivery doc if needed."

---

## Step 9 — Issues module
Prompt:
"Implement issues create/resolve and update order flags/status."

---

## Step 10 — Supplier dashboard UI
Prompt:
"Build supplier Next.js pages and minimal components:
- orders inbox + filters
- order detail + actions
- substitution propose UI
- packing checklist view
- issues inbox
Use API client to call functions."

---

## Step 11 — Restaurant UI
Prompt:
"Build restaurant Next.js pages:
- login (phone OTP or stub for demo)
- catalog + cart + schedule
- orders list/detail
- confirm delivery + create issue
Use API client."

---

## Step 12 — Seed script + demo data
Prompt:
"Create scripts/seed.ts that seeds org, users, customers, products, substitution groups, sample orders.
Create README demo steps."

---

## Step 13 — WhatsApp Mode B (optional)
Prompt:
"Implement WhatsApp webhook + sendTemplate endpoints and message templates.
Add feature flag WHATSAPP_ENABLED."

---

## Final QA prompt
Prompt:
"Audit the repo: list all routes, verify they match docs/API_CONTRACT.md; verify Firestore fields match docs/FIRESTORE_SCHEMA.md; ensure no missing imports; provide commands to run locally."
