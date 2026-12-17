# Project memory

## Product intent & audience

- Marriage bureau CRM (matrimonial profiles management) for a single bureau operator; owner-facing tool for managing profiles, matching, and follow-ups.
- End goal per user: evolve into a public multi-user app (client signup/login, self-service profiles, match requests, contact sharing only after mutual acceptance).
- Current phase: converting the CRM to admin-only with Supabase Auth (single admin account, others see "Access denied") while preserving all existing features, design, and data.
- User prefers read-only reviews/reports as deliverables (e.g. AUDIT_REPORT.md) when explicitly requested.

## Brand personality & voice

- Profiles use ALM0001-style IDs (earlier MB0001 format is legacy); "ALM" likely reflects bureau branding.
- UI language/labels oriented to Pakistani marriage-bureau context (maslak/sect, biradari, village vs city, local vs migrated preference).

## Visual design & UX direction

- React 18 + Vite + TypeScript + Tailwind CSS; lucide-react for icons; no extra UI/theme packages unless needed.
- Supabase for database and storage; photos in a `profile-photos` bucket (being made private).
- Key screens: dashboard/stats, profile list with search/filter, add/edit profile, profile detail with matching profiles, settings, backup/restore, import/export (Excel/CSV/PDF, single-profile JSON export).
- Search filters include city, age, sect/maslak, biradari, marital status, education/occupation, local/migrated preference (verify full list against filter state).
- Auth UX added/planned: login screen shown before anything else (no data loaded until authenticated admin), email+password with sign-up link, logout button in top header and mobile menu, "Access denied" for non-admin logins. No other UI/design changes.

## Decisions, constraints & rationale

- Security overhaul (approved-plan stage, then apply): single-admin concept via new `admins` table (email list, user inserts own email); `is_current_user_admin()` SECURITY DEFINER helper comparing auth email; `admin_count()` + bootstrap INSERT policy allowing first admin only while table empty.
- RLS on `profiles`, `settings`, `meta`: all "allow everyone" policies dropped, replaced by SELECT/INSERT/UPDATE/DELETE policies restricted to authenticated admins; anon grants fully revoked.
- Storage: bucket made private with 5 MB limit and jpg/png/webp only; public policies removed, admin-only policies on `storage.objects`; photos now displayed via short-lived signed URLs (~1 hour). Existing photos need no data migration since DB stores paths, not URLs.
- Session persistence enabled (was `persistSession: false`). Frontend secrets audit: only public anon key used; no service-role key anywhere.
- User instruction: no data modification/deletion in profiles/meta/settings; no feature or design changes; show plan + exact SQL first, wait for approval, then apply and report tests (logged out = no data; logged in admin = everything as before). Wait for admin email (Option A: user provides email to insert) or bootstrap self-serve (Option B).
- Prior audit findings (read-only, unfixed): `pref_local_muhajir` saved by app but column missing in DB (silent data loss); single-profile JSON export always exports first profile; Database Repair tool expects legacy MB IDs and could mis-renumber ALM profiles; duplicate `pref_city` row key; ~11 TypeScript errors (build passes since bundler skips typecheck).
- No notes, follow-ups, or proposal status tracking (sent/accepted/rejected/married) — major missing CRM feature.
- Roadmap direction after auth: restrictive RLS (in progress), request/approval flow, gated contact sharing, fix data bugs.

## Open questions & assumptions

- Which admin-email option user picks (A: supplied email inserted post-migration; B: bootstrap while admins table empty) — awaiting answer before applying.
- Exact full filter list and match-scoring field weights not fully verified — recheck in code when touching matching features.
- Whether `profiles`, `settings`, `meta` table set is complete or migrations add more.
- Whether ALM prefix is intentional branding or a rename needing DB-side consistency fix.
- Multi-user concurrency untested; some operations may race (e.g. ID-generation function, now locked to authenticated users).
- User's stance on fixing the earlier identified data bugs (none applied yet; security work proceeding first).