# AMTEK Cloud Ops App - Codex Handoff

## Current Working Folder

`/Users/ahmedhamza/Documents/Codex/2026-04-30/codex-mcp-add-supabase-url-https/AMTEK-COMBINED-DASHBOARD-QUOTE-APP`

## Packaged App

`/Users/ahmedhamza/Documents/Codex/2026-04-30/codex-mcp-add-supabase-url-https/AMTEK-COMBINED-DASHBOARD-QUOTE-APP.zip`

## Run Locally

From the working folder:

```bash
node server/index.js
```

Then open:

```text
http://localhost:3001/
```

Demo login:

```text
admin@amtek.local / admin123
```

## What Is Done

- Dashboard rebuilt to match the supplied AMTEK operations dashboard direction.
- Login uses the supplied AMTEK roundabout backdrop.
- AMTEK logo pack applied across login, header, and sidebar.
- Real vehicle, plant, and trailer images extracted and used for asset stickers/cards.
- Plant images replaced with cleaner supplied plant pack.
- Schedule supports drag/drop assets and staff circles.
- Multiple assets/staff can be added to a schedule card.
- Clash indicators show when the same plant/staff is assigned more than once on the same day.
- Staff imported from `users_export.csv`.
- Staff initials and group colours are used for schedule circles.
- Staff profiles include training, licences, tickets, expiry dates, and photo/document link fields.
- Assets have quick schedule actions plus deeper vehicle/plant profile sections.
- Crews can be built from staff dropdowns, mixed across disciplines.
- Crew allocation uses start/end calendar date fields and a job/site dropdown.
- Timesheets can be generated from confirmed/completed schedule entries.
- Jobs workspace includes mini schedule, costs, POs, claims, quotes, photos, permits, and materials.
- Quote engine patched into this combined build.
- Rich pricing data library added at `server/data/data.json`.
- Quote line items now retain rate-library codes, labour/material assumptions, calculated totals, and cost breakdowns.

## Important Note

This is still a local prototype using JSON files under `server/data`. It is useful for shaping the workflow, but the next major step is moving data to Supabase so the app is properly cloud based and shared.

## Recommended Next Step

1. Put the project in a GitHub repository owned by the business account.
2. Deploy the app to Vercel for a live preview URL.
3. Move JSON data into Supabase Postgres tables.
4. Move licence/ticket/asset photos into Supabase Storage.
5. Add Supabase Auth first, then Microsoft Entra SSO once the core roles are settled.
6. Add Row Level Security policies for Administrator, Director, Management, Projects, Civil, and Electrical access groups.

## Suggested Cloud Data Tables

- `profiles`
- `staff`
- `staff_training`
- `staff_licences`
- `assets`
- `asset_documents`
- `jobs`
- `schedule_items`
- `schedule_assignments`
- `crews`
- `crew_members`
- `timesheets`
- `quotes`
- `purchase_orders`
- `claims`
- `permits`
- `photos`
- `materials`
