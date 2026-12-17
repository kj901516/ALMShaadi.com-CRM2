# Project memory

## Product intent & audience

- Marriage bureau CRM (matrimonial profiles management) for a single bureau operator; owner-facing tool for managing profiles, matching, and follow-ups.
- End goal per user: evolve into a public multi-user app (client signup/login, self-service profiles, match requests, contact sharing only after mutual acceptance).
- User prefers read-only reviews/reports as deliverables (e.g. AUDIT_REPORT.md) when explicitly requested.

## Brand personality & voice

- Profiles use ALM0001-style IDs (earlier MB0001 format is legacy); "ALM" likely reflects bureau branding.
- UI language/labels oriented to Pakistani marriage-bureau context (maslak/sect, biradari, village vs city, local vs migrated preference).

## Visual design & UX direction

- React 18 + Vite + TypeScript + Tailwind CSS; lucide-react for icons; no extra UI/theme packages unless needed.
- Supabase for database and storage; photos in a public `profile-photos` bucket.
- Key screens: dashboard/stats, profile list with search/filter, add/edit profile, profile detail with matching profiles, settings, backup/restore, import/export (Excel/CSV/PDF, single-profile JSON export).
- Search filters include city, age, sect/maslak, biradari, marital status, education/occupation, local/migrated preference (verify full list against filter state).

## Decisions, constraints & rationale

- User requested audit be strictly read-only; honor "do not modify" constraints explicitly when asked.
- Known bugs (as of audit, unfixed): `pref_local_muhajir` preference saved by app but column missing in DB (silent data loss); single-profile JSON export always exports first profile; Database Repair tool expects legacy MB IDs and could mis-renumber ALM profiles; duplicate `pref_city` row key; ~11 TypeScript errors (build still passes since bundler skips typecheck).
- RLS enabled on all tables but policies are effectively "allow everyone" (anon key full access); no authentication exists anywhere; public photo bucket with no size/type limits — biggest security gap.
- No notes, follow-ups, or proposal status tracking (sent/accepted/rejected/married) — major missing CRM feature.
- Roadmap direction: add auth, restrictive RLS, request/approval flow, gated contact sharing, fix data bugs first.
- API keys/secrets referenced only in client Supabase config (locations noted, values never printed).

## Open questions & assumptions

- Exact full filter list and match-scoring field weights not fully verified — recheck in code when touching matching features.
- Whether `profiles`, `settings`, `meta` table set is complete or migrations add more.
- Whether ALM prefix is intentional branding or a rename that needs a DB-side consistency fix.
- Multi-user concurrency behavior untested; some operations may race (e.g. ID generation function).
- User's stance on fixing the identified bugs (none applied yet per read-only instruction).