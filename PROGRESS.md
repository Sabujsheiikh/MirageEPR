# Mirage Perfume ERP — Build Progress

**Current Phase:** Phase 1 (Foundation)  
**Status:** Initializing  
**Last Updated:** 2026-08-21

---

## Phase 1: Foundation — Scope (from AGENTS.md Section 40)

### Core Requirements
- [ ] Auth system (login, password reset, 2FA TOTP optional for Owner/General Manager)
- [ ] Role/permission system (4 tiers + per-user granular toggles per Section 20.0/20.0a)
- [ ] Product CRUD with barcode lookup (Section 6)
- [ ] Bundle/kit product model (Section 6.1)
- [ ] Customer CRUD with phone normalization deduplication (Section 18)
- [ ] Messenger-paste order parsing with rule-based + AI fallback (Section 3)
- [ ] Messenger order preview (editable before create)
- [ ] Walk-in scan-to-cart POS order creation (Section 35.1a)
- [ ] Stock model: on-hand/reserved/available per product per warehouse (Sections 4, 7.1, 32.1)
- [ ] Stock reservation atomicity on order creation (Section 32.1/35.1)
- [ ] Stock receiving flow with landed cost (Section 7)
- [ ] Minimal double-entry journal mechanism (Section 15.0 baseline)
- [ ] Bulk product import (CSV with SKU, barcode, price, cost, category)
- [ ] Opening balance entry screen (stock + journal accounts)
- [ ] Invoice generation (professional A4 PDF per Section 9)
- [ ] Order barcode generation (Code128, Section 41.2)
- [ ] Audit log writes (Section 32.8 — append-only, not the viewer yet)
- [ ] Sidebar navigation (Section 36.4a data-driven NAV_CONFIG)
- [ ] Basic dashboard stub (role-aware widget visibility per Section 23)
- [ ] Settings module stub (Sections 20.2, 37)

### Database (PostgreSQL)
All tables from Section 41 created, with:
- Proper foreign keys and constraints
- Money fields as integers (poisha, Section 39.0)
- Audit columns (created_by, created_at, updated_at)
- Stock ledger vs. inventory state separation (Sections 8, 32.4)

### Design System
- **Color**: Generic website blue tones + white (NOT navy/gold)
- **Sidebar**: Data-driven NAV_CONFIG per Section 36.4a
- **Typography/Spacing**: Per Section 36.2/36.3
- **Components**: Clickable rows to edit (Section 19), status pills (Section 36.5)

---

## Decisions Made This Session

1. **Design System**: Generic website blue tones + white (confirmed, not Section 36.1's navy/gold)
2. **Tech Stack**: PostgreSQL + Node.js/Express + React + TypeScript + Tailwind CSS
3. **Repository**: Sabujsheiikh/MirageEPR (fresh start)
4. **Barcode symbology**: Code128 (Section 41.2)
5. **Money precision**: All amounts stored as integers (BDT poisha, Section 39.0)

## What's Built This Session

- (Starting now...)

## What's Remaining

- Everything in Phase 1 scope above

## Known Issues / Blockers

- None yet

## Open Questions for User

- None yet

---

## Phase 1 Checkpoints

1. **Backend scaffold + DB schema** → Auth flow working
2. **Login/role/permission gates** → Product CRUD + barcode lookup
3. **Stock model + reservation** → Order creation (Messenger + Walk-in)
4. **Invoice + barcode generation** → Bulk import + opening balances
5. **Audit logging** → Dashboard/Settings stubs → Phase 1 complete

**Next:** Initialize project structure, backend, database schema.
