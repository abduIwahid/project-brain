# TableTap — per-table QR restaurant ordering

Started 6 Dec 2026 from saved-reference #309 (one QR per table), built with
own branding as a feature-parity build. **Not deployed yet; no database yet.**

## Shape
Menu → kitchen display → phone bill → owner dashboard. Phase 0 was brain +
reuse audit (what Apna Kiryana and Evently already contribute); Phase 1 (owner
side) done: auth, onboarding, tables with QR tent cards, menu CRUD, dashboard.

## Architecture choices
- Next.js 16 + Supabase (planned), hashed table-session tokens.
- Kitchen-confirm anti-prank gate: an order is not real until the kitchen
  confirms it — a QR on a table is public, so trust must be earned per order.
- "Never holds the money" labelling: the product routes orders, it does not
  process payments, and says so plainly.
- The retention layer from saved-reference #310 (offer capture, AI chat menu,
  birthday/reward reminders, referrals) is proposed, not approved.
