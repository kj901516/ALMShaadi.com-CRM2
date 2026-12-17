# ALMShaadi.com Marriage Bureau CRM — Technical & Functional Audit

Audit date: 17 December 2026 · Scope: read-only (no code, tables, or settings changed)

---

## 1. PROJECT OVERVIEW

### 1.1 What the app does (plain language)

A single-user (bureau staff) CRM for a marriage bureau. Staff keep records of
marriage candidates ("profiles"), including religion (maslak/sect), biradari
(caste), family details, residence, photos, and each candidate's partner
requirements. The app scores every profile against every other profile's
requirements to suggest matches, produces a shareable biodata card (image/PDF),
and can import/export data to Excel/CSV/JSON. It is a staff-side tool: there
are no client accounts, no login, and no way for the public to submit profiles.

### 1.2 Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript 5 + Vite 5 |
| UI | Tailwind CSS 3, lucide-react icons, custom components (no UI kit) |
| Routing | None (no react-router); internal page switcher in `App.tsx` |
| Charts/PDF/Image | html2canvas, jspdf, jspdf-autotable |
| Spreadsheets | SheetJS (`xlsx`) for XLSX/CSV import and export |
| Database | Supabase (Postgres) — tables `profiles`, `settings`, `meta` |
| File storage | Supabase Storage bucket `profile-photos` (public read) |
| Auth | None (Supabase client created with `persistSession: false`, no sign-in UI) |
| Secrets | `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` via `.env` (anon key ships to browser by design) |
| Hosting | Static build (`dist/`), Bolt preview / static host |

### 1.3 Pages / screens

| Screen | What it does |
|---|---|
| Dashboard | Hero with bureau name/logo, stat cards (Total / Boys / Girls), quick search (name, ID, city, caste, profession), "recent profiles" (first 20 in list order — see §5), quick add. |
| Profiles | Grid of all profiles. Text search (name, ID, city, caste, profession, education) + gender filter. Per-card: view, edit, duplicate, delete (with confirm). |
| Add / Edit Profile | One long form, 7 sections: Photos, Basic, Religion, Residence, Family, Partner Requirements, Admin ("Entered By"). Draft auto-save. Keyboard "Fast Mode" navigation. |
| View Profile | Full biodata, photo viewer (zoom, download, print), "Recommended Matches" (top 8), WhatsApp buttons, edit/share/delete. |
| Search | Advanced filters (full list in §3.3). Results grid with view/edit links. |
| Matches | Pick a profile → ranked list of opposite-gender candidates with % score ring and green/red reason chips per criterion. |
| Import / Export | CSV/XLSX/JSON export & import, full backup/restore, single-profile JSON export (buggy — §5), storage usage check, database repair. |
| Settings | Bureau name, WhatsApp, address, logo, theme color (maroon/navy/emerald/charcoal), defaults (city, nationality), Admin Mode toggle, storage estimate, repair, settings backup, reset. |
| Share Modal | Per-profile: share text (WhatsApp / Web Share), share with photo, copy text, PNG biodata card, PDF, print. |

---

## 2. DATABASE (Supabase)

Three tables, all in `public`, all with RLS enabled. No foreign keys exist
anywhere — the schema is a flat, single-table design.

### 2.1 Table: `profiles` (primary key `id`, text)

All text columns default to `''`, array columns to `'{}'`, integers and
timestamps are nullable. "Required" = NOT NULL via default; no column is
truly mandatory except `id`.

| Column | Type | Required | Default | Used for |
|---|---|---|---|---|
| id | text | Yes | — | Profile ID, e.g. `ALM0021` (from sequence in `meta`) |
| created_at | timestamptz | Yes | now() | Record creation time |
| updated_at | timestamptz | Yes | now() | Last edit time |
| full_name | text | Yes | '' | Candidate name |
| father_mother_name | text | Yes | '' | Parent name (father/mother) |
| gender | text | Yes | '' | `Male` / `Female` / '' |
| age | integer | Optional | — | Age in years |
| height | text | Yes | '' | Free text, e.g. `5'9"` |
| marital_status | text | Yes | '' | Enum list §2.3 |
| disability_status | text | Yes | '' | Enum list §2.3 |
| education | text | Yes | '' | Qualification |
| college_university | text | Yes | '' | College / university |
| profession_type | text | Yes | '' | `Government Job` / `Private Job` / `Business` |
| profession | text | Yes | '' | Job / business details |
| monthly_income | text | Yes | '' | Income (free text) |
| whatsapp_number | text | Yes | '' | Candidate's WhatsApp |
| contact_person_name | text | Yes | '' | Who to contact |
| sect_maslak | text | Yes | '' | Maslak / sect |
| caste | text | Yes | '' | Biradari / caste |
| sub_caste | text | Yes | '' | Sub-caste |
| local_muhajir | text | Yes | '' | `Local` / `Migrated` / '' |
| residence_type | text | Yes | '' | `Own House` / `Rental House` / '' |
| house_size | text | Yes | '' | House size (free text) |
| city | text | Yes | '' | City |
| village | text | Yes | '' | Village |
| nationality | text | Yes | '' | Nationality / country |
| address | text | Yes | '' | Full address |
| property_details | text | Yes | '' | Property details |
| father_occupation | text | Yes | '' | Father's occupation |
| mother_occupation | text | Yes | '' | Mother's occupation |
| brothers | integer | Optional | — | Number of brothers |
| married_brothers | integer | Optional | — | Married brothers |
| sisters | integer | Optional | — | Number of sisters |
| married_sisters | integer | Optional | — | Married sisters |
| pref_age_from / pref_age_to | integer | Optional | — | Partner age range |
| pref_height_from / pref_height_to | text | Yes | '' | Partner height range |
| pref_city | text[] | Yes | {} | Preferred cities |
| pref_caste | text[] | Yes | {} | Preferred castes |
| pref_education | text[] | Yes | {} | Preferred education |
| pref_profession | text[] | Yes | {} | Preferred professions |
| pref_maslak | text[] | Yes | {} | Preferred maslak |
| pref_nationality | text[] | Yes | {} | Preferred nationality |
| pref_marital_status | text[] | Yes | {} | Preferred marital status |
| pref_disability_status | text | Yes | '' | Preferred disability status |
| photos | jsonb | Yes | `[]` | Array of `{id, path, name, addedAt}` refs into Storage |
| entered_by | text | Yes | '' | Staff member who entered the profile |

**MISSING COLUMN — data loss bug:** the app writes a `pref_local_muhajir`
preference (Local/Migrated partner preference), but there is **no
`pref_local_muhajir` column** in the table. The database silently ignores the
field, so this preference is never saved, never shown after reload, and never
used in matching. It exists only in the front-end types.

Also note: `job_business_details` exists as a column (added by a later
migration) but the front-end maps `profession` → `profession`, so
`job_business_details` appears unused by the UI.

### 2.2 Table: `settings` (primary key `key`)

Single row (`key = 'app'`). All bureau settings live in one JSON blob
(`value`): bureau name, bureau WhatsApp, address, logo (data URL), theme
color, default city, default nationality, admin mode flag.

### 2.3 Table: `meta` (primary key `key`)

Key/value JSON store used for: `seq` (profile-ID counter), `reset_done_v1`
(one-time reset flag), `almshaadi_draft` (in-progress form auto-save).

### 2.4 Enums / fixed lists (all enforced in the UI, NOT in the database)

The database has **no enum types and no check constraints** — every value is
free text. These lists exist only as hard-coded UI options:

| Field | Fixed values |
|---|---|
| Gender | Male, Female |
| Marital status | Never Married, Divorced, Widowed, Awaiting Divorce, Annulled |
| Disability status | None, Physical Disability, Hearing Impairment, Visual Impairment, Other |
| Residence type | Own House, Rental House |
| Profession type | Government Job, Private Job, Business |
| Local / Migrated | Local, Migrated |
| Pref. cities | Lahore, Karachi, Islamabad, Rawalpindi, Faisalabad, Multan, Hyderabad, Peshawar, Quetta, Any |
| Pref. caste (biradari) | Jutt, Rajput, Arain, Gujjar, Butt, Mughal, Syed, Qureshi, Awan, Malik, Sheikh, Pathan, Any |
| Pref. education | MBBS, Engineer, BS IT, BSc, MSc, MBA, PhD, FA, BA, MA, Masters, Any |
| Pref. profession | Doctor, Engineer, Government Job, Private Job, Business, Businessman, Teacher, Government Employee, Any |
| Pref. maslak | Barelvi, Deobandi, Ahl-e-Hadees, Shia, Sunni, Any |
| Pref. nationality | Pakistan, UAE, Saudi Arabia, UK, Canada, USA, Any |
| Pref. marital | Same as marital status + Any |
| Pref. local/muhajir | Local, Migrated, Any |
| Theme colors | Maroon, Navy, Emerald, Charcoal |

Important: the profile's own Maslak, Caste, City, Nationality, Education and
Profession fields are **free-text inputs**, not dropdowns — so typed values
can drift from the preference lists above (e.g. "Jat" vs "Jutt"), and
matching/searching compares them loosely (substring match).

### 2.5 Relationships

None. No foreign keys. `photos` is a JSON array of storage paths inside the
`profiles` row, not a related table. `settings` and `meta` are standalone
key-value tables.

### 2.6 Storage

| Item | Value |
|---|---|
| Bucket | `profile-photos` |
| Public? | **Yes — public bucket** (anyone with the URL can view a photo) |
| Size limit | None |
| MIME restriction | None (any file type can be uploaded by anyone) |
| Layout | One folder per profile: `<profile_id>/<photo_id>` |
| Current usage | 42 photo objects, 42 profiles |

Photos are uploaded from the browser after client-side compression (max
1200px, JPEG 0.85) and a canvas-drawn watermark (profile ID strip) is applied
to newly uploaded photos. Public URLs are stored in the row's `photos` JSON.

---

## 3. FEATURES AND FUNCTIONALITY (A to Z)

Status key: FULLY = fully working · PARTIAL = partially working · NOT = not working / missing.

### 3.1 Profile management

| Feature | Where | Status | Notes |
|---|---|---|---|
| Add profile | Profiles → Add / Dashboard → Quick Add | PARTIAL | Works, but only "Full Name" is validated; ID auto-allocated (`ALM####`). |
| View profile | Profile card → View | FULLY | Full biodata + photo viewer. |
| Edit profile | View → Edit | FULLY | Same form as Add. |
| Delete profile | Card / View → Delete | FULLY | Confirm dialog; also deletes the profile's Storage folder (best effort). |
| Duplicate profile | Profiles → card menu | FULLY | New ID, "(Copy)" suffix, shares photo files with the original. |
| Draft auto-save | Add/Edit form | PARTIAL | Saves to `meta` after 2s idle; restore prompt uses a plain browser confirm; no draft list. |
| Admin Mode ("Entered By" field) | Settings → Admin Mode | PARTIAL | Client-side UI toggle only — no security value (anyone can flip it in the browser). |

### 3.2 Photos

| Feature | Where | Status | Notes |
|---|---|---|---|
| Photo upload | Add/Edit → Photos | FULLY | Up to 6 photos, auto-compressed client-side. |
| Watermark on upload | automatic | FULLY | Vertical strip with profile ID baked into the image. |
| Set main / remove photo | Add/Edit → Photos | FULLY | Reorder to front / remove. |
| Photo viewer | View → click photo | FULLY | Zoom 50–400%, keyboard +/−/Esc, download. |
| Photo display in cards | everywhere | FULLY | Public Storage URLs. |

### 3.3 Search & filters

| Filter | Where | Status |
|---|---|---|
| Quick keyword (name, ID, city, caste, profession) | Dashboard | FULLY |
| Keyword across ~28 fields (incl. address, notes-like fields, preference arrays) | Search page | FULLY |
| Gender (Any/Male/Female) | Profiles, Search | FULLY |
| Age From / Age To | Search | FULLY |
| Height From / Height To (parses `5'6"`, cm, etc.) | Search | FULLY |
| City (dropdown built from existing data) | Search | FULLY |
| Village (free text) | Search | FULLY |
| Caste (dropdown from data) | Search | FULLY |
| Education (dropdown from data) | Search | FULLY |
| Profession (dropdown from data) | Search | FULLY |
| Marital Status | Search | FULLY |
| Maslak (dropdown from data) | Search | FULLY |
| Nationality / Country (dropdown from data) | Search | FULLY |
| Local / Migrated | Search | FULLY |
| Reset filters | Search | FULLY |

No saved searches, no URL-based filter state, no pagination.

### 3.4 Matching system

| Feature | Where | Status |
|---|---|---|
| Ranked matches for a chosen profile | Matches page | FULLY |
| Recommended matches on profile view | View → "Recommended Matches" (top 8) | FULLY |
| Reason chips per criterion | Matches page | FULLY |

**How the score is calculated** (in `src/lib/matching.ts`):

- Pool: all profiles whose gender differs from the selected profile.
- 11 criteria are each scored 0–100:
  - **Age**: inside preferred range = 100; unknown age = 50; outside range loses 15 points per year of distance (floor 0).
  - **Height**: same logic, converted to inches; 12 points lost per inch of distance; unparseable = 50.
  - **City, Caste, Education, Profession, Maslak, Nationality, Marital status, Local/Migrated**: 100 if the candidate's value matches any preferred value (case-insensitive substring match), 100 if preference is empty or "Any", 80 for partial substring match, else 0.
  - **Disability**: exact match = 100, preference "Any" = 100, empty preference with "None" = 100, empty value = 50, else 0.
- **Final score = simple average of all 11 sub-scores**, rounded, shown as a percentage ring (green ≥ 80, gold ≥ 60, red below).
- Matches with score 0 are dropped; the rest are sorted highest first.
- Matching is **one-directional** (A's requirements vs B's attributes); there is no mutual/two-way score, no saved shortlists, no "both sides interested" flow.
- The missing `pref_local_muhajir` column means the Local/Migrated preference is always empty in practice → always scores 100. See §2.1.

### 3.5 Communication / sharing

| Feature | Where | Status | Notes |
|---|---|---|---|
| WhatsApp button (candidate) | View / cards | FULLY | Builds `wa.me` link, normalizes PK numbers (strips 0, adds +92). |
| Bureau WhatsApp button | View / share | FULLY | Uses the bureau number from Settings. |
| Share profile text | Share modal | FULLY | Web Share API → falls back to WhatsApp with encoded text. |
| Share photo + text | Share modal | FULLY | Uses Web Share with files; falls back to download + copy. |
| Copy text | Share modal | FULLY | Clipboard. |
| Biodata card PNG | Share modal → Card | FULLY | Canvas-drawn, includes photo + **candidate WhatsApp number and contact person** (see §5). |
| Biodata PDF | Share modal → PDF | FULLY | jsPDF A4 wrapping the card image. |
| Print | View / Share modal | FULLY | `window.print()`. |
| Public profile link | — | NOT | No public shareable URLs exist. |

### 3.6 Data portability (import / export / backup)

| Feature | Where | Status | Notes |
|---|---|---|---|
| Export CSV | Import/Export | FULLY | All fields except photos (photo **count** only). |
| Export XLSX | Import/Export | FULLY | Same as CSV, one sheet. |
| Export JSON (all) | Import/Export | FULLY | Includes photo URLs. |
| Export single profile JSON | Import/Export | **NOT** | Always exports `profiles[0]` — no profile picker; broken. |
| Import CSV / XLSX | Import/Export | PARTIAL | ~60 column aliases, arrays split on `\|`; no row-level validation (near-empty rows become profiles). |
| Full backup / restore (replace or merge) | Import/Export | FULLY | Replace deletes all rows first; merge upserts. |
| JSON backup with embedded photos | Import/Export | FULLY | Photos inlined as base64; replace-mode restore also wipes Storage folders. |
| Settings export / import | Settings | FULLY | JSON file. |
| Database repair | Settings / Import-Export | PARTIAL | Only fixes IDs matching the **old `MB####` pattern** — today's IDs are `ALM####`, so the repair logic is outdated and could misfire (see §5). |
| Storage usage estimate | Settings | PARTIAL | Reports **browser** storage, not the Supabase bucket; misleading. |

### 3.7 Dashboard / stats

| Feature | Where | Status |
|---|---|---|
| Total / Boys / Girls counts | Dashboard | FULLY |
| Quick search | Dashboard | FULLY |
| Recent profiles | Dashboard | PARTIAL — "Recent Profiles" is just the first 20 rows of the list (newest-first by creation, but edits do not resurface items). |
| Reports / charts | — | NOT — no charts, no date-range or funnel reports. |

### 3.8 Notes, follow-up, status tracking

| Feature | Status |
|---|---|
| Free-text notes on a profile | **NOT FOUND** — no notes field anywhere. |
| Follow-ups / reminders | **NOT FOUND**. |
| Proposal status tracking (sent / accepted / rejected / married) | **NOT FOUND** — the only "status" is the candidate's own marital status. |
| Contact history / activity log | **NOT FOUND**. |

For a bureau CRM, this is the biggest functional gap: there is no way to
record that a proposal was sent to family X on date Y, or that a match was
accepted.

---

## 4. SECURITY AND ACCESS

### 4.1 Authentication

**There is no login.** The app opens straight into the CRM. The Supabase
client uses the anon key with `persistSession: false`, and no auth calls exist
anywhere in the code. "Admin Mode" in Settings is a cosmetic toggle stored in
the settings JSON — it only hides the "Entered By" field.

### 4.2 Row Level Security

RLS is technically **enabled on all 3 tables** — but every policy is
`USING (true)`, i.e. allow-everything for anonymous visitors:

| Table | RLS enabled | Policies (for `anon` + `authenticated`) | Effect |
|---|---|---|---|
| profiles | Yes | SELECT/INSERT/UPDATE/DELETE — all `true` | Anyone on the internet can read, create, edit, delete **every profile** |
| settings | Yes | Same 4, all `true` | Anyone can change bureau settings, logo, WhatsApp number |
| meta | Yes | Same 4, all `true` | Anyone can reset the ID sequence, delete drafts |
| storage.objects (profile-photos) | Yes | 4 policies scoped to bucket `profile-photos`, all allow anon | Anyone can upload/overwrite/delete any photo file |

In practice RLS provides **zero protection** here.

### 4.3 Are photos / personal data accessible without login?

Yes, completely. The bucket is public, the table policies allow anonymous
reads, and the app itself performs no gate-keeping. Anyone who obtains the
site URL (or the Supabase project URL) can list/read all biodata — names,
ages, photos, phone numbers, addresses — and modify or delete everything.
This is acceptable only for a private single-user tool used by one trusted
person, and even then the public Supabase URL remains exposed to anyone who
opens the site once.

### 4.4 Where keys/secrets are used

| Secret | Used in | Notes |
|---|---|---|
| `VITE_SUPABASE_URL` | `src/lib/supabase.ts` | Public project URL (not secret). |
| `VITE_SUPABASE_ANON_KEY` | `src/lib/supabase.ts` | Anon key, shipped to the browser by design; safe only when RLS actually restricts access (here it does not). |
| Service-role key | Not used in the front end | — |

No secrets are hardcoded in source files. `.env` values are not reproduced here.

### 4.5 Security risks (summary)

| # | Risk | Severity |
|---|---|---|
| 1 | No authentication + allow-all RLS on every table → full public read/write/delete of all profiles, photos, settings | **Critical** |
| 2 | Public Storage bucket with no MIME or size limits → anyone can upload any file, overwrite photos | High |
| 3 | Highly sensitive personal data (photos, phone numbers, addresses, religion, caste) exposed anonymously | High |
| 4 | The ID-generating function `get_next_profile_id` is SECURITY DEFINER, callable by `anon`, with no `search_path` pinned | Medium |
| 5 | Shareable biodata card (PNG/PDF) embeds the candidate's WhatsApp number and contact person — leaks contact info outside the app | Medium |
| 6 | "Admin Mode" is client-side only; false sense of control | Low |
| 7 | CSV/XLSX import accepts any file content without row validation | Low |

---

## 5. KNOWN PROBLEMS AND MISSING THINGS

### 5.1 Confirmed bugs

| # | Problem | Impact |
|---|---|---|
| 1 | **Type-check fails** (11 TypeScript errors): duplicate `pref_city` declaration in the DB layer, wrong type in one mapping, and an import/export mapping referencing a nonexistent field (`jobBusinessDetails`). The bundler skips type checking, so the site still builds, but the code does not compile clean. | High for maintenance; risks runtime surprises |
| 2 | **"Local / Migrated" partner preference is never saved** — the app sends `pref_local_muhajir` but the column does not exist in the table, so the value is silently dropped. Matching against it always passes. | Data loss |
| 3 | **"Export single profile JSON" always exports the first profile in the list** — no picker; the button misleads. | Wrong data exported |
| 4 | **Database Repair expects `MB####` IDs but the system now issues `ALM####`** — running repair can misidentify valid IDs as invalid and renumber them, and writes the wrong sequence value afterwards. | Can corrupt IDs when used |
| 5 | "Recent Profiles" on the Dashboard is just the first 20 rows, not truly recent activity. | Minor |
| 6 | Import generates `IMP-xxxx` IDs, breaking the `ALM####` convention. | Minor inconsistency |
| 7 | Misleading UI text: Settings claims data "is stored locally in your browser via IndexedDB" and that restore needs "no internet" — in reality everything lives in Supabase. | User confusion |
| 8 | Biodata card/PDF embeds candidate WhatsApp number and contact person, while the text share deliberately omits them. Inconsistent privacy handling. | Privacy leak in shared images |
| 9 | Dead files in the source tree: `db.ts.bak`, `types.ts.bak`. | Hygiene |
| 10 | The app writes an outdated "one-time reset" routine that wipes all profiles/settings on first run if a flag is missing. Harmless now, but a dangerous piece of code to keep. | Risk if flag is ever lost |
| 11 | Two overlapping backup systems (DB-level backup vs JSON-with-photos backup) with different replace/merge semantics. | Confusing |

### 5.2 Incomplete / missing features

- No notes field, no follow-ups, no proposal/marriage status pipeline (§3.8).
- No charts, reports, or date filters on the Dashboard.
- No public profile links or share URLs.
- No pagination anywhere; the whole profiles table is loaded into memory on
  every page — fine for dozens of records, will get slow at hundreds+.
- Bulk PDF export of all profiles: not available (PDF is per-profile only).
- No way to see *mutual* matches (both profiles matching each other's prefs).

### 5.3 What breaks with many concurrent users

- **ID allocation race**: `get_next_profile_id` reads, increments and writes
  the counter row. It uses a `SELECT … FOR UPDATE` inside the function, so
  concurrent calls should serialize correctly, but two users saving at the
  same moment can still end up with confusing near-simultaneous IDs if any
  client-side caching of "next ID" is involved. The bigger risk is that the
  counter lives in `meta` where **any anonymous user can write**, so a
  malicious visitor could reset the sequence and cause duplicate-ID conflicts
  on insert.
- **Whole-table reads**: every screen fetches all profiles; concurrent edits
  by two staff members overwrite each other silently (last write wins, no
  row versioning, no realtime sync).
- **Photo collisions on replace-restore**: a merge/replace restore from two
  machines at once can interleave storage deletions and uploads.
- No realtime subscriptions are used, so two open browsers show stale data
  until reload.

---

## 6. SUGGESTED NEXT STEPS (path to a public app)

To let clients sign up, create their own profile, see matches, send requests,
and reveal contact details only after acceptance, the following is needed, in
a sensible order:

1. **Add authentication (Supabase Auth)** — email/password sign-up and login;
   every profile row gets an `owner_id` linking it to the logged-in user;
   staff/bureau accounts get a staff role.
2. **Rewrite RLS policies to real rules** — profiles: public read of
   *limited* fields, write only by owner; contact fields (WhatsApp, phone,
   address, contact person, photos optionally) moved to a separate
   "contact info" area gated behind accepted requests; storage: private
   bucket with signed URLs and per-user folder policies.
3. **Fix the current data layer first** — add the missing
   `pref_local_muhajir` column, fix the ID-repair logic for `ALM####`,
   resolve the 11 TypeScript errors, delete the `.bak` files, remove the
   one-time-reset routine.
4. **Client-facing pages** — sign up, build my profile (same form, self-
   service), my profile preview, browse/search limited profiles, request
   flow.
5. **Interest/request system** — new tables `contact_requests` (from
   profile → to profile, status: pending/accepted/rejected) plus bureau
   moderation; contact details unmasked only when a request is accepted by
   the other side (or by bureau staff on their behalf).
6. **Status / pipeline tracking** — add a `profile_status` (active, paused,
   married, archived) and a proposals/notes timeline so staff can track
   sent/accepted/rejected proposals (this is missing entirely today).
7. **Dashboard & reports** — real charts, date filters, conversion counts.
8. **Operational hardening** — pagination/virtualized lists, realtime
   updates, rate limits on upload, MIME/size restrictions on the bucket,
   fix the misleading "stored locally" texts.

Sections 2–4 above describe today's single-user staff tool; steps 1–2 and 5
are the minimum viable path to the multi-user public app you described.

*End of report.*