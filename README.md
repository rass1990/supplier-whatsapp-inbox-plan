# Supplier WhatsApp Order Inbox (Plan Pack)

This repository contains a **complete build plan** (no production code yet) for a WhatsApp-first **Order Inbox + Ticketing** system for Bahrain food suppliers (vegetables + meat/seafood + consumables).

## What's inside
- Product scope (MVP + Phase 2 WhatsApp automation)
- Screen map for Restaurant (mobile web) + Supplier dashboard
- Firestore schema + statuses + rules guidance
- API contract (Cloud Functions) for consistent implementation
- Seed/demo data plan and demo script
- **AI Agent instructions** to prevent missed files/links and contract drift
- A step-by-step build sequence designed for Google AI Studio generation

## Recommended implementation (when you start coding)
- **Monorepo**: `apps/restaurant` + `apps/supplier` + `functions` + `packages/shared`
- **Frontend**: Next.js (web-first) or Flutter Web (optional alternative)
- **Backend**: Firebase (Auth + Firestore + Storage) + Cloud Functions
- **WhatsApp (Phase 2)**: WhatsApp Cloud API

## Quick navigation
- Full plan: `docs/PLAN.md`
- AI agent instructions: `docs/AI_AGENT_INSTRUCTIONS.md`
- API contract: `docs/API_CONTRACT.md`
- Firestore schema: `docs/FIRESTORE_SCHEMA.md`
- Statuses & workflows: `docs/WORKFLOWS_AND_STATUSES.md`
- Google AI Studio prompt pack: `docs/AI_STUDIO_PROMPT_PACK.md`
- File tree (target repo layout): `docs/TARGET_FILE_TREE.md`

## Suggested build order
Follow the milestones in `docs/PLAN.md` → `Build milestones`.

## License
MIT (plan text can be reused). See `LICENSE`.

Generated: 2025-12-15
