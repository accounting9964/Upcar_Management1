# Rewrite notes

## What this is
A rewrite of the original case-management app, focused on making it feel like
familiar business software (Salesforce/Zendesk/Trello-style patterns) rather
than a custom-built tool. Read this before deploying.

## Carried over unchanged (your working integrations)
- `src/integrations/supabase/*` — client setup, auth, types
- `src/lib/qbo/*` — QuickBooks OAuth, bill/invoice creation and sync
- `src/lib/gdrive.functions.ts` — Drive folder creation
- `src/components/ui/*` — generic UI primitives (buttons, dialogs, etc.)
- All existing database tables and columns — nothing was renamed or dropped
These were left alone on purpose: they're already tested against your real
QuickBooks and Google accounts, and I have no way to re-test them here.

## What's new
- **Board view for Cases** (default view) — a kanban-style pipeline
  (Not purchased → Purchased → Listed → With a buyer → Sold non-final →
  Sold final → Closed), the same pattern used by Trello/Salesforce/HubSpot.
  Table view is still there as a toggle.
- **Activity timeline** on every case — notes plus auto-logged events
  (bill created, invoice created) so history isn't lost. New `case_activity`
  table (see migration below).
- **Archive instead of delete** as the default way to close out a case.
  Archiving hides it from the active board/table but keeps everything —
  vehicle, contacts, QuickBooks docs, files. Hard delete still exists but is
  now a secondary, clearly-labeled "permanent" action.
- **Global search** (⌘K / Ctrl+K) across cases (by VIN) and contacts.
- **Search box + stage filters** on the cases list, replacing the long flat
  filter-chip row.
- Sellers/Buyers nav items consolidated into a single Contacts entry, since
  they were always the same underlying table.

## Before you deploy
1. Run `supabase/migrations/0002_activity_and_tasks.sql` against your
   Supabase project. It's additive only — it adds two new tables
   (`case_activity`, `case_tasks`) and one new nullable column
   (`cases.archived_at`). It does not touch or delete anything existing.
2. Copy `.env.example` to `.env` and fill in your real Supabase values
   (the real `.env` was intentionally stripped out of this delivery).
3. `bun install`, then `bun run dev` — TanStack Router will regenerate
   `src/routeTree.gen.ts` automatically from the route files, since two
   route files (`_app.sellers.tsx`, `_app.buyers.tsx`) were removed.
4. Smoke-test the QBO and Drive buttons on a real case before relying on
   this in production — those code paths are unchanged from the original,
   but a full rewrite touches enough surrounding code that a real
   end-to-end check is worth the ten minutes.

## Not done in this pass (flag if you want these next)
- Tasks/reminders UI (table exists in the migration, no UI built yet)
- Drag-and-drop on the board (cards currently move by editing the case,
  not by dragging between columns)
- Multi-user roles/permissions
