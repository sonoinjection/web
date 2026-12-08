# SonoInjection — Codebase Conventions

Notes for future Claude sessions working on this repo. Read this before making changes.

---

## 1. Hard constraints

- **Hosted on Vercel** at `sonoinjection.com` (DNS apex `A 76.76.21.21`, `www` `CNAME cname.vercel-dns.com`). Static HTML/CSS/JS for the marketing site and registration form; serverless functions under `api/` for the registration endpoint and admin board. Supabase Postgres for data, Resend for transactional email.
- **No build step.** Vanilla ES modules in the browser, ESM in Node (`"type": "module"` in `package.json`). Keep the no-build constraint unless we explicitly adopt a framework.
- The `.jsx` files under `design-system/` are **reference material, not production**. Do not import them. Translate their structure to static HTML when implementing.

## 2. Repo layout

```
/                          ← Vercel deploys from main; marketing site served from /
  README.md
  CLAUDE.md                ← this file
  package.json             ← Vercel-installed deps (@supabase/supabase-js, resend)
  package-lock.json        ← committed for deterministic Vercel installs
  vercel.json              ← `{}` — no custom routing
  design-system/           ← brand assets + tokens — IMMUTABLE source of truth
  instructor_pictures/     ← legacy faculty photos (deprecated — see /assets/faculty/)
  index.html, index-en.html, about*.html, courses*.html, faculty*.html
  courses/                 ← per-course detail pages (TR + EN)
  styles/  data/  assets/  ← marketing CSS, data, photos. See §3.
  scripts/                 ← browser render scripts AND Node-only diagnostics. See §3 / §11.
  kayit/                   ← registration form for the January 2027 course + the
                             CSS/JS every registration page shares. See §4.
  kayit-mart/              ← registration form for the April 2027 course; loads its
                             CSS and scripts from /kayit/. See §4.
  deneme-kayit/
    admin/                 ← admin board (TR, magic-link auth). URL deliberately kept
                             off /kayit/ as soft gating. Internal CSS/JS load from
                             /kayit/. See §4.
  api/                     ← Vercel serverless functions
    register.js            ← POST /api/register
    _shared.js _emails.js _log.js
    admin/
      _transitions.js
      list-events.js  list-registrations.js  get-registration.js
      update-status.js  update-registration.js  update-event.js
      add-log-entry.js
```

`index.html` and `index-en.html` are the canonical homepage, served directly from the apex. Production launched on Vercel at `sonoinjection.com` on 2026-05-09 (legacy GitHub-Pages-era root coming-soon pages and the `CNAME` file removed at the same time); the `/deneme/` sandbox prefix was retired and its content promoted to root, and `/deneme-kayit/` was renamed to `/kayit/`, on 2026-05-10. `/deneme-kayit/admin/` was deliberately left in place as URL gating for the admin board (alongside the magic-link auth — see §4/§5).

## 3. Marketing site structure

```
index.html, index-en.html            ← homepage (TR / EN)
courses.html, courses-en.html        ← course listing
faculty.html, faculty-en.html        ← faculty roster
about.html, about-en.html            ← about page
courses/
  <slug>.html, <slug>.en.html        ← one detail page per course
styles/
  tokens.css                         ← thin re-export of design-system/colors_and_type.css
  base.css                           ← reset + element defaults
  components.css                     ← .btn, .badge, .nav, .card, .footer, etc.
  pages/
    home.css                         ← homepage-only sections
    course-detail.css                ← course detail / inner page hero / prose layout
scripts/
  render-courses.js                  ← reads data/courses.js → injects into [data-course-grid]
  render-faculty.js                  ← reads data/faculty.js → injects into [data-faculty-grid]
  nav.js                             ← mobile menu toggle
data/
  courses.js                         ← course catalogue (multilingual fields)
  faculty.js                         ← faculty roster (multilingual fields)
  strings.js                         ← UI strings used by render scripts
assets/
  logo.svg, logo-dark.svg, favicon.svg
  faculty/<id>.jpeg                  ← canonical home for portraits
  hero/hero-{1..6}.jpeg              ← homepage hero photo-stack carousel
```

### Homepage hero photo stack

The right side of the dark hero on `index.html` and `index-en.html` is a CSS-only crossfading carousel — six photos under `assets/hero/`, ~6 seconds each, 36-second loop. All animation is keyframe-driven (`@keyframes hps-rotate` in `styles/pages/home.css`), no JS. The carousel hides itself below 900px viewport so the headline gets full width on mobile, and falls back to a single static photo for `prefers-reduced-motion`. To swap photos, replace files in place keeping the `hero-1.jpeg` … `hero-6.jpeg` filenames; to change count, update both the `.hps-pN` rules and the keyframe percentages so the timing still divides evenly. Originally adapted from a React/Vite handoff (`HeroPhotoStack.jsx`) — that JSX is not in the repo because the static build is the source of truth.

### How content is structured

Each HTML page sets two attributes on `<html>`:

- `data-lang="tr"` or `data-lang="en"` — selects which language fields the JS reads
- `data-base=""` (root pages) or `data-base="../"` (pages under `courses/`) — prepended to relative asset paths in render scripts

Render scripts find target containers by attribute:

- `<div data-course-grid data-limit="3"></div>` — renders the first 3 courses
- `<div data-faculty-grid></div>` — renders all faculty
- `<div data-faculty-grid data-ids="mahir-topaloglu,mert-zure"></div>` — renders specific faculty in order

### Adding things to the marketing site

**A course.** Add an entry to `data/courses.js` (see existing entries for the field shape: `id`, `slug`, `detail.{tr,en}`, `thumbLabel.{tr,en}`, `title.{tr,en}`, `level.{tr,en}`, `venue`, `city`, `date.{tr,en}`, `iso`, `spots`, `maxSpots`, `price` or `null`, `joints.{tr,en}`, `description.{tr,en}` (array of HTML strings), `signature.{tr,en}`, `signatureBy.{tr,en}`, `schedule.{tr,en}`, `facultyIds`). Create `courses/<slug>.html` and `<slug>.en.html` from the existing detail-page template.

**`llms.txt`.** `/llms.txt` is a hand-written Markdown summary of the site for LLM crawlers (courses, dates, fees, faculty, selling points, FAQ), written three times over: English, then a `## Türkçe` and a `## Deutsch` section. A change has to be made in all three. Nothing generates it: when a course, fee, early-bird deadline or faculty entry changes in `data/courses.js` or `data/faculty.js`, update `llms.txt` and its "Last updated" line too. Its lira figures are dated approximations of the USD fees — re-date or refresh them whenever the file is touched.

**A faculty member.** Drop a square JPEG into `assets/faculty/<id>.jpeg` (lowercase, hyphenated, ASCII: ş→s, ı→i, etc.). Add an entry to `data/faculty.js` with `id`, `photo`, `name` (TR display), `nameEn`, `title.{tr,en}`, `institution.{tr,en}`, `city.{tr,en}`, `role` (`director` | `faculty` | `coordination`). Reference by ID in a course's `facultyIds` if appropriate. A temporary profile may omit `photo` (and title/institution/city) and set `initials` instead; `render-faculty.js` then shows an initials disc. Set `roster: false` to keep someone off the faculty page and homepage teaser while still listing them on a course page via `data-ids`.

**A language (e.g. German).** Add a `de` key to every multilingual field in `data/*.js`. Create the German page variants (`index-de.html`, `courses-de.html`, etc.). Update the `nav__lang` switcher on every page.

## 4. Registration forms (/kayit/, /kayit-mart/) and /deneme-kayit/admin/ (admin board)

One public registration page per open course — `/kayit/` for the January 2027 course, `/kayit-mart/` for the April 2027 one (slug and URL still say "mart"/"03"). The admin board stays at `/deneme-kayit/admin/` as soft URL gating, layered with magic-link auth (see below). Every one of these pages shares the same CSS and the same `scripts/` directory under `/kayit/`, loaded via absolute paths — `/kayit-mart/index.html` and `/deneme-kayit/admin/index.html` hold markup and nothing else.

```
kayit/
  index.html                         ← registration page for 2027-01 (bilingual, TR + EN)
  styles/
    tokens.css                       ← thin re-export of design-system/colors_and_type.css
    base.css                         ← reset + element defaults
    components.css                   ← form, button, table, status pills, auth overlay
  scripts/
    events.js                        ← per-course wiring (endpoint, event id) + the hero
                                       strings that differ per course; see below
    i18n.js                          ← TR/EN strings shared by every course's form +
                                       applyTranslations(); merges in events.js strings
    shared.js                        ← validators, label dictionaries (incl. STATUS_LABELS_TR), formatters
    register.js                      ← public form handler; constants on top
    auth.js                          ← Supabase Auth browser wrapper (magic link)
    admin.js                         ← admin board: state, render, dialogs, optimistic updates, auth gate
    admin-api.js                     ← thin fetch() wrappers for the 7 admin routes; attaches Bearer token

kayit-mart/
  index.html                         ← registration page for 2027-03. Same markup as
                                       /kayit/index.html with a different
                                       <html data-event="…">; no CSS or JS of its own.

deneme-kayit/
  admin/
    index.html                       ← admin protected page (TR, magic-link auth);
                                       loads CSS and admin.js from /kayit/.
```

### The public form is bilingual

`/kayit/` serves both languages from **one** HTML file rather than a TR and an EN copy — the page had already drifted onto a stale course once, and a second copy doubles that risk. Language comes from `?lang=en`; anything else falls back to Turkish. `/kayit/?lang=en` is linkable and is what the English course page points at.

Strings live in `kayit/scripts/i18n.js`. Markup carries hooks rather than text:

```html
<label data-i18n="form.firstName">Ad</label>
<input data-i18n-placeholder="form.phonePlaceholder" />
<p data-i18n-html="success.contact"></p>   <!-- value contains markup -->
<a data-i18n-label="langToggleLabel">      <!-- sets aria-label -->
```

The Turkish text stays in the HTML as the no-JS fallback; `applyTranslations()` overwrites it on load. Field-level validation messages are keyed (`errorKey`) rather than hardcoded, so switching language re-renders any errors already on screen.

`api/apply.js` returns its error messages in whatever the form posts as `lang`, so an English applicant hitting `SEND_FAILED` reads English. `details` on a `VALIDATION_ERROR` stay Turkish — they are diagnostic, and the form shows its own per-field messages.

**Adding a string:** add it to *both* `STRINGS.tr` and `STRINGS.en`, then reference it from the markup. Both dictionaries must carry identical key sets.

### One page per open course — kayit/scripts/events.js

Two courses can take applications at once, and the form handles exactly one
course at a time, so each gets its own page. What differs between them is not
in the pages: it is one entry in `kayit/scripts/events.js`, keyed by course
slug, holding the endpoint, the event id and the hero strings (document title,
date, title, venue, address) in both languages.

A page says which course it is on its root element, and nothing else:

```html
<html lang="tr" data-event="2027-03-rmk-aimes">
```

`getEventConfig()` reads that attribute; an unknown or missing value falls back
to `DEFAULT_EVENT` (the January course) rather than returning nothing — a form
on the wrong course is visible on screen, a form on no course is not.
`register.js` takes its endpoint and event id from it; `i18n.js` merges its
strings over the shared dictionaries at module load, so `t()` and
`applyTranslations()` never learn that courses exist.

**Adding a course page** is three steps, all required — skip the second and the
endpoint answers `EVENT_NOT_ACTIVE`:

1. Add an entry to `kayit/scripts/events.js` keyed by the course slug.
2. Add the same slug to `api/_events.js` with `is_active: true` (§5).
3. Copy an existing registration page, change its `data-event`, its `<title>`,
   its `<meta name="description">` and the no-JS fallback date in the hero.
   Everything else on the page is course-independent.

Point the course's `registerUrl` in `data/courses.js` at the new page.

### Two pipelines — endpoint and event id, per course in events.js

The same form feeds either of two back ends. Both courses are currently wired
to **`/api/apply`**.

```js
'2027-03-rmk-aimes': {
  endpoint: '/api/apply',              // email-only
  eventId: '2027-03-rmk-aimes',        // course slug
  strings: { tr: {…}, en: {…} },
},
```

| | `/api/apply` (email-only) | `/api/register` (Supabase) |
|---|---|---|
| Record of the application | the email thread | `registrations` row |
| `EVENT_ID` is | course slug → `api/_events.js` | `events` table UUID |
| Emails sent | **one**, to applicant **and** `kayit@` | Email 1 to applicant, Email 2 to `kayit@` |
| Price quoted in | USD, KDV-inclusive total | TRY, net + KDV + total |
| Send failure | **fails the request** (502) | logged; request still succeeds |
| Capacity enforcement | none | `capacity − reserved_for_external` |
| Duplicate-email check | none | yes |
| Admin board | not fed | fed |
| Infrastructure | Resend only | Resend + a live Supabase project |

**`endpoint` and `eventId` must be changed together** — they use different event identifiers, so changing one alone produces `EVENT_NOT_ACTIVE`. Both live in the same entry in `events.js`, which is what keeps them from drifting apart.

Why the failure modes differ: `/api/register` commits the row before sending, so a Resend outage costs a notification, not an application. On `/api/apply` the email *is* the application, so a silent failure would lose it — hence the 502 and the error banner telling the applicant to write to `kayit@` directly.

The frontend `POST`s the form payload to `REGISTER_ENDPOINT` and reads the JSON `{ error, code }` body on non-2xx to surface the Turkish error message in the form's error banner. `USE_MOCK_RESPONSE = true` (in `events.js`, and shared by every course's form) is a local-dev fallback that simulates a 500ms-delayed success without hitting the API.

### Admin authentication (magic link)

Admins sign in by entering their email on the admin overlay; Supabase emails a one-click sign-in link. After clicking, the browser receives a JWT (session persisted via Supabase JS), and every request to `/api/admin/*` carries `Authorization: Bearer <token>`. Server-side, `requireAdmin()` in `api/_shared.js` validates the token via `supabase.auth.getUser(token)` and rejects any email not in `ADMIN_ALLOWLIST`. The authenticated email becomes `created_by` on every `registration_log` row (and `confirmed_by` on status changes).

Browser-side Supabase config (URL + anon publishable key) is served by `/api/auth-config`, which reads `SUPABASE_URL` and `SUPABASE_ANON_KEY` from env. The anon key is public-by-design — access control lives in `requireAdmin()`.

Adding an admin = append the email to `ADMIN_ALLOWLIST` in `api/_shared.js` and redeploy. The list is case-insensitive (the gate lowercases before comparing).

### Adding things to /kayit/

**A new event.** On the email-only pipeline: add it to `api/_events.js` and to `kayit/scripts/events.js`, then give it a page — see "One page per open course" above. On the Supabase pipeline: append a row to the `events` table with `is_active = true` and use its UUID as the entry's `eventId`.

**A new admin email.** Append it to `ADMIN_ALLOWLIST` in `api/_shared.js` (also documented in §5). Any email type works — Workspace, personal Gmail, anything — since magic links go via Supabase Auth's SMTP, not Google OAuth.

## 5. Vercel runtime (API routes, env, allowlist)

Stack:

- **Vercel** for hosting + serverless API routes. Static HTML at the apex and under `/kayit/` is served directly; routes under `api/` are auto-detected as serverless functions.
- **Supabase** for Postgres + Auth (magic-link email). Schema in §8. Access control is enforced at the application layer by `requireAdmin()` checking `ADMIN_ALLOWLIST` (see §4). RLS stays disabled — adding it is a future hardening step but not required for two-admin scale.
- **Resend** for transactional email. Four email types, see §6.

### Vercel API routes

All routes live under `api/` (Vercel auto-detects). Files prefixed with `_` are helpers, not endpoints. Service-role key is required server-side.

**Public**
- `POST /api/apply` — email-only pipeline. Validates the payload (shared `api/_validate.js`), resolves the event from the static `api/_events.js` catalogue, and sends **one** message to the applicant and `kayit@` in a single Resend call so the exchange lives in one thread. No database. Stable error codes: `VALIDATION_ERROR`, `EVENT_NOT_ACTIVE`, `SEND_FAILED`, `INVALID_BODY`, `METHOD_NOT_ALLOWED`.
- `POST /api/register` — receives the public form payload. Validates, enforces capacity (`capacity − reserved_for_external`) and duplicate-email checks, inserts a `registrations` row with `status = 'applied'`, dispatches Email 1 (registrant) + Email 2 (admin), and writes the corresponding `email_sent` log entries. Email failures don't fail the request. Stable error codes: `VALIDATION_ERROR`, `EVENT_NOT_ACTIVE`, `CAPACITY_FULL`, `DUPLICATE_REGISTRATION`, `INSERT_FAILED`, `CONFIG_ERROR`, `INVALID_BODY`, `METHOD_NOT_ALLOWED`.

**Admin** — every route runs `requireAdmin(req, res)` first (validates the Bearer JWT, rejects emails not in `ADMIN_ALLOWLIST`). The returned email is stamped as `created_by` on every log write and `confirmed_by` on status changes.
- `GET  /api/admin/list-events` — events sorted by `event_date desc`, each augmented with `counts` (`applied`, `paid`, `cancelled`, `refunded`, `active_count`, `total_count`).
- `GET  /api/admin/list-registrations?event_id=…` — registrations for an event + each row's most recent `registration_log` entry.
- `GET  /api/admin/get-registration?id=…` — one registration + full log timeline (desc).
- `POST /api/admin/update-status` — validates the status transition (see §9), updates the row and writes a `status_change` log. Sends nothing.
- `POST /api/admin/update-registration` — diff-based field updates (whitelisted fields only). One `admin_note` log entry per changed field.
- `POST /api/admin/update-event` — admin-edited event metadata. Whitelisted fields only; `price_gross_try` is generated by Postgres and never accepted as input.
- `POST /api/admin/add-log-entry` — manual `admin_note` and `contact` entries from the detail-modal Geçmiş timeline.

**Auth bootstrap**
- `GET /api/auth-config` — returns `{ supabaseUrl, supabaseAnonKey }` from env so the admin browser can construct a Supabase Auth client without hardcoding values. Anon key is public-by-design.

Cron / scheduled tasks are not implemented and no longer planned for email. The pre-course reminder (old Email 4) was dropped on 2026-09-11 along with Emails 3, 5 and 6. `registrations.reminder_sent_at` is retained but now unused — nothing writes it. A cron is still worth adding for a different reason: a weekly keep-alive query so the Supabase free tier never pauses for inactivity again.

There is **no automatic expiry** of `applied` registrations. Cancellations are admin-driven only.

### File layout under api/

```
api/
  apply.js                    ← public form handler, email-only pipeline (no DB)
  register.js                 ← public form handler, Supabase pipeline
  auth-config.js              ← public GET → {supabaseUrl, supabaseAnonKey} for the admin browser
  _shared.js                  ← Supabase + Resend client init, requireAdmin(), formatters, ADMIN_ALLOWLIST
  _validate.js                ← payload validation shared by both pipelines
  _events.js                  ← static event catalogue for /api/apply (mirrors data/courses.js);
                                one entry per course accepting applications
  _emails.js                  ← email templates (1, 2, application) + per-course mail
                                profiles + sendEmail()
  _log.js                     ← registration_log writers
  admin/
    _transitions.js           ← status enum + ALLOWED_TRANSITIONS + TR labels
    list-events.js
    list-registrations.js
    get-registration.js
    update-status.js
    update-registration.js
    update-event.js
    add-log-entry.js
```

### Required environment variables

Set these in Vercel project settings (Production + Preview). Mirror them in a local `.env.local` (gitignored) for the diagnostic scripts in §11.

- `SUPABASE_URL` — Supabase project URL.
- `SUPABASE_SERVICE_ROLE_KEY` — service-role key (server-only; used by every server function via `getSupabase()`).
- `SUPABASE_ANON_KEY` — Supabase anon/publishable key. Public-by-design; served to the admin browser via `/api/auth-config` so it can construct a Supabase Auth client.
- `RESEND_API_KEY` — Resend API key. The `from` address `kayit@sonoinjection.com` requires the `sonoinjection.com` domain to be verified in Resend.

### Admin allowlist (current)

Only the following emails are permitted to sign in to the admin UI. `requireAdmin()` in `api/_shared.js` checks the authenticated email (case-insensitive) against this set on every admin request.

- `info@sonoinjection.com`
- `kayit@sonoinjection.com`

To add an admin: append the email to `ADMIN_ALLOWLIST` in `api/_shared.js` and redeploy. Any email host works — Workspace, personal Gmail, etc. — since auth is magic-link, not Google OAuth. Removal is the same operation in reverse.

## 6. Email pipeline

All emails sent via Resend. Each event row has its own `bank_details_tr` so per-event details (price, IBAN, account holder, reference number rule) can vary. Templates live in `api/_emails.js` and are dispatched via `sendEmail()`.

### Mail profiles — one per concurrently open course

Every course's applications arrive in the same `kayit@` inbox, so each one
sends under its own subject line and opens each language block with its own
course tag:

| | Subject (application email) | Body opens with |
|---|---|---|
| January 2027 (default) | `SonoInjection — Başvurunuz Alındı / Your Application Has Been Received (‹name›)` | the greeting |
| April 2027 | `SonoInjection Nisan 2027 — Başvurunuz Alındı / … (‹name›)` | `SonoInjection · 3 Nisan 2027 · Lomber Bölge ve Fasya Plan Enjeksiyonları` |

`MAIL_PROFILES` in `api/_emails.js` is keyed by event id and falls back to
`DEFAULT_MAIL_PROFILE`, which is the wording the January course has sent since
launch — left untouched deliberately, so replies on live threads keep matching
their earlier messages. Supabase-pipeline events are keyed by UUID and so
always take the default.

To give a new course its own profile, add an entry keyed by its event id with
`banner` (`{ tr, en }`, or `null`), `applicationSubject(fullName)` and
`adminSubject(fullName)`. Everything else about the email — the pricing block,
the reply instruction, the receipt line, the signature — is shared, so a
profile stays three fields wide. Payment methods are not part of a profile:
they come from the event's `payment` block in `api/_events.js`.

Render either course's email without sending anything:

```sh
node scripts/preview-application-email.js --event 2027-03-rmk-aimes
node scripts/preview-application-email.js --event 2027-01-rmk-aimes --date 2026-11-20
```

1. **Registration received** → registrant's email
   *Trigger:* successful `POST /api/register` insert (immediate).
   *Body:* confirms the **application** was received ("başvurunuz alındı", not "rezervasyon") and embeds the per-event pricing breakdown (net price, KDV at `kdv_rate`, gross total).
   *Bilingual:* sent as one message — Turkish block, a divider rule, then the English block, both built by `renderEmail1Body()` from the `EMAIL1_COPY` table. Numbers and dates are formatted per locale (`formatTRY`/`formatEventDateTr` vs `formatTRYEn`/`formatEventDateEn`). The course title and venue render from `title_tr`/`location_tr` in **both** halves — the `events` table has no English columns yet.
   *Bank details — per course.* An event in `api/_events.js` with a `payment` block (currently only January 2027) lists its two payment methods in the email: the card link and the transfer details, including the instruction to work out lira payments at the TCMB selling rate on the payment date. Its `/kayit/` success message says the same, via a `success.body` override in `kayit/scripts/events.js`. For every other event `bank_details_tr` stays out of the email: the applicant replies to confirm the terms suit them, and the team sends account details in that reply. Either way, proof of a transfer goes to `kayit@sonoinjection.com` afterwards. No turnaround time is promised.
   *Two-tier pricing:* when the event carries an early-bird price + `early_bird_deadline`, the email lists **both** tiers and names the one that applies. The tier is chosen by the Istanbul calendar date of `registered_at` (`istanbulDateKey()` in `api/_shared.js`), and the deadline day itself still counts as early bird. The tier is locked at **application** time, so an applicant who applies before the deadline keeps the early-bird price even if they pay after it.
   *Currency — two shapes.* `resolvePricing()` handles either:
   - **USD** (`price_gross_usd` / `early_bird_price_gross_usd`, used by `api/_events.js`): a KDV-**inclusive** total per tier, one line each, with the rate moved into the heading — *"KURS ÜCRETİ (hekim başı, %20 KDV dahil)"*. No exchange rate is stored. Without a `payment` block, the lira equivalent is worked out by hand at confirmation and sent with the bank details, which is what the reply line promises; with one, the applicant calculates it at the TCMB rate the email states.
   - **TRY** (`price_net_try`, used by the Supabase `events` table): a net price, with net / KDV / total broken out per tier and the gross derived by Postgres.

2. **Application alert** → `kayit@sonoinjection.com`
   *Trigger:* same insert (immediate).
   *Body:* the full application (name, email, phone, specialty, position, institution, notes), the event, the application timestamp, the price tier the applicant qualifies for, and a deep-link to the admin board.
   *Reply-To is the applicant*, so hitting Reply in the `kayit@` inbox opens a message straight to them — this is how the bank-details reply gets sent. The alert is the team's only signal that an application arrived; with Emails 3–6 gone, nothing else notifies them.

**Emails 3–6 were removed on 2026-09-11.** Payment confirmation, the
pre-course reminder, cancellation and refund notices used to be sent
automatically or opt-in from the admin board. They no longer exist —
Email 1 is the only message a registrant receives automatically, and
everything after it is a human reply from `kayit@`. The admin board still
collects the "katılımcı haberdar edildi" confirmations, but they now
record that a person did the informing rather than gating a send.

**No automatic expiry.** `applied` registrations stay applied until an admin manually transitions them. Cancellations and refunds are admin-driven only.

## 7. Audience and language policy

- **Physicians-only audience.** Enforced softly by:
  - Name is collected as two separate fields — *Ad* (`first_name`) and *Soyad* (`last_name`) — both required, both validated as non-empty trimmed strings client-side and server-side.
  - The `Uzmanlık` field is an open-ended text input (max 120 chars). Server validation accepts any non-empty trimmed string; the admin board renders whatever was typed verbatim.
  - The `Pozisyon` field is a closed dropdown — *Uzman, Asistan*. No "student", "nurse", "marketing rep", etc.
  - The position dropdown starts with `Seçiniz` as the placeholder option.
- **Turkish only for v1.** All form copy, validation messages, success/error states, admin UI labels are Turkish. The schema's `*_tr` columns are intentionally suffixed so we can add `*_en` (and `*_de`) columns later without renaming.
- **No emoji in form copy.** Lucide line icons via CDN where icons are needed.

### Turkish number formatting

Monetary values render with Turkish locale grouping (`.` thousands separator, `,` decimal) and the suffix ` TL`. Always two fraction digits.

```js
function formatTRY(value) {
  return new Intl.NumberFormat('tr-TR', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  }).format(value) + ' TL';
}
// formatTRY(25000)      → "25.000,00 TL"
// formatTRY(25000.5)    → "25.000,50 TL"
// formatTRY(1234567.89) → "1.234.567,89 TL"
```

Do **not** use `Intl.NumberFormat('tr-TR', { style: 'currency', currency: 'TRY' })` — its symbol placement and abbreviation (`₺25.000,00` or `25.000,00 ₺`) is inconsistent across runtimes. The decimal+suffix form above is the canonical SonoInjection presentation.

Pricing breakdowns in Email 1 use this formatter for `price_net_try`, the KDV amount, and `price_gross_try`. Any future UI surface that displays pricing (course detail enrol card, admin table, invoice receipts) uses the same formatter.

## 8. Database schema (Supabase)

Authoritative reference. SQL kept inline here until we're ready for a real migration file under `db/`. The schema below is the **current applied state** — `reminder_sent_at` and `reserved_for_external` were added via manual `ALTER` (see "Applied migrations" below).

```sql
create table events (
  id                     uuid primary key default gen_random_uuid(),
  title_tr               text not null,
  description_tr         text,
  event_date             date not null,
  location_tr            text not null,
  capacity               int,
  reserved_for_external  int not null default 0,    -- seats held off-platform; effective online capacity = capacity - reserved_for_external
  price_net_try          numeric(10,2),             -- KDV-exclusive net price in TRY
  kdv_rate               numeric(5,2)  not null default 20.00,  -- VAT rate in percent (20.00 = 20%)
  price_gross_try        numeric(10,2) generated always as (
    round(price_net_try * (1 + kdv_rate / 100), 2)
  ) stored,                                         -- KDV-inclusive gross; auto-computed by Postgres
  price_eur              numeric(10,2),             -- optional EUR equivalent for international participants
  early_bird_price_net_try   numeric(10,2),         -- optional discounted net price; null = single-tier pricing
  early_bird_deadline        date,                  -- last day the early-bird price applies (inclusive, Europe/Istanbul)
  early_bird_price_gross_try numeric(10,2) generated always as (
    round(early_bird_price_net_try * (1 + kdv_rate / 100), 2)
  ) stored,
  bank_details_tr        text,
  is_active              boolean not null default false,
  created_at             timestamptz not null default now()
);

-- specialty is plain text since 2026-05-18 (was an enum specialty_t).
create type position_t as enum ('uzman','asistan');
create type registration_status_t as enum
  ('applied','paid','cancelled','refunded');
-- Default for new rows is 'applied'. Allowed transitions are documented
-- in §9 and enforced server-side by api/admin/_transitions.js.

create table registrations (
  id                  uuid primary key default gen_random_uuid(),
  event_id            uuid not null references events(id),
  first_name          text not null,
  last_name           text not null,
  email               text not null,
  phone               text not null,
  specialty           text not null,
  position            position_t not null,
  institution         text not null,
  notes               text,
  status              registration_status_t not null default 'pending',
  registered_at       timestamptz not null default now(),
  expires_at          timestamptz,                    -- LEGACY: nullable; not enforced; kept for backward compatibility
  confirmed_at        timestamptz,
  confirmed_by        text,
  cancelled_at        timestamptz,
  cancellation_reason text,
  payment_reference   text,
  reminder_sent_at    timestamptz                       -- LEGACY: nothing writes this since the reminder email was dropped (2026-09-11)
);

create index on registrations (event_id, status);
create index on registrations (email);
create index on registrations (last_name);
create index on registrations (event_id, status) where reminder_sent_at is null;

create type registration_log_entry_type_t as enum
  ('status_change','admin_note','contact','email_sent','system');

create table registration_log (
  id              uuid primary key default gen_random_uuid(),
  registration_id uuid not null references registrations(id) on delete cascade,
  entry_type      registration_log_entry_type_t not null,
  message         text,
  metadata        jsonb,
  created_by      text not null,           -- authenticated admin email (set by requireAdmin) or 'system'
  created_at      timestamptz not null default now()
);

create index on registration_log (registration_id, created_at desc);
```

`registration_log` is append-only. Every state-changing admin action writes one or more entries; reads concatenate them into the detail-modal Geçmiş timeline.

### Admin actions write to registration_log via the Vercel API only

Admin pages do **not** write directly to Supabase from the browser. All mutations go through the routes under `api/admin/` (see §5). This keeps validation and audit-log writes centralized server-side. RLS stays disabled — auth is enforced at the application layer by `requireAdmin()` in `api/_shared.js`, which validates the Bearer JWT and gates on `ADMIN_ALLOWLIST`.

`created_by` on every log entry is the authenticated admin's email returned by `requireAdmin()`. `'system'` is reserved for automated events (email dispatches by `api/register.js`, cron jobs once they ship).

### Applied migrations

These have already been applied to the live Supabase database manually. Tracked here so the schema block above stays self-explanatory and so a future migration file under `db/` can be reconstructed from history.

```sql
-- 2026-05-09 — split full_name into first_name + last_name (table was empty)
alter table registrations drop column full_name;
alter table registrations add column first_name text not null;
alter table registrations add column last_name  text not null;

-- 2026-05-09 — pre-course reminder + external-seat tracking
alter table registrations add column reminder_sent_at timestamptz;
alter table events        add column reserved_for_external int not null default 0;

-- 2026-05-09 — pricing restructure: net price + KDV rate, generated gross
alter table events drop column price_try;
alter table events add column price_net_try   numeric(10,2);
alter table events add column kdv_rate        numeric(5,2) not null default 20.00;
alter table events add column price_gross_try numeric(10,2)
  generated always as (round(price_net_try * (1 + kdv_rate / 100), 2)) stored;

-- 2026-05-09 — drop NOT NULL on expires_at so api/register.js can
-- insert without supplying a value (column is legacy per §6).
alter table registrations alter column expires_at drop not null;

-- 2026-05-18 — specialty: closed enum → open free-text field
alter table registrations alter column specialty type text using specialty::text;
drop type if exists specialty_t;

-- 2026-09-09 — PENDING (not yet applied; Supabase project was
-- deactivated for inactivity and must be restored first).
-- Two-tier early-bird pricing for the January 2027 course.
alter table events add column early_bird_price_net_try numeric(10,2);
alter table events add column early_bird_deadline      date;
alter table events add column early_bird_price_gross_try numeric(10,2)
  generated always as (round(early_bird_price_net_try * (1 + kdv_rate / 100), 2)) stored;

-- 2026-05-09 — schema rebuild for Session 1 admin board
-- registration_status_t enum: pending|confirmed|expired|cancelled  →  applied|paid|cancelled|refunded
-- registrations table truncated and rebuilt with the new enum default.
-- registration_log table added (see §8) for the audit timeline.
-- (Rebuild was performed manually in Supabase since registrations was
-- empty; documented here for traceability.)
```

### Seed (the only event for v1)

```sql
insert into events (
  title_tr,
  event_date,
  location_tr,
  is_active,
  description_tr,
  capacity,
  price_net_try,
  price_eur,
  bank_details_tr
) values (
  'Kadavrada Ultrasonografi Eşliğinde Omuz ve Alt Ekstremite Enjeksiyon Kursu',
  '2026-06-20',
  'RMK AIMES — Koç Üniversitesi Tıp Fakültesi Kampüsü, Davutpaşa Cd. No:4, Zeytinburnu/İstanbul 34010',
  true,
  null,            -- TODO: description_tr
  null,            -- TODO: capacity
  null,            -- TODO: price_net_try (price_gross_try computed automatically; kdv_rate defaults to 20.00)
  null,            -- TODO: price_eur
  null             -- TODO: bank_details_tr
);

-- The seed only specifies price_net_try; price_gross_try is computed by
-- the generated column. kdv_rate defaults to 20.00 unless overridden.
```

## 9. Admin actions and status transitions

The `registrations.status` enum has four values: `applied`, `paid`, `cancelled`, `refunded`. The state machine is enforced server-side in `api/admin/_transitions.js` and mirrored client-side in `kayit/scripts/shared.js` for UI affordances.

| From → To | Action label (TR) | Gating in dialog | Log entries written |
|---|---|---|---|
| `applied` → `paid` | **Ödeme Onayla** | "Ödemenin alındığını teyit ediyorum." checkbox required | `status_change` |
| `applied` → `cancelled` | **İptal Et** | "Katılımcı haberdar edildi." checkbox required | `status_change` |
| `paid` → `cancelled` | **İptal Et** | same as above | same as above |
| `paid` → `refunded` | **İade Et** | "Katılımcı haberdar edildi." AND "Banka tarafında tamamlandı." both required; refund amount and notes optional | `status_change` |
| `cancelled` → `applied` | **Yeniden Aktive Et** | reason input optional | `status_change` only |
| `refunded` → `paid` | **Yeniden Aktive Et** | reason input optional | `status_change` only |

Any transition not in the table is rejected with HTTP 409 + code `INVALID_TRANSITION` and a Turkish message naming the offending pair.

### Log entry types

| `entry_type` | Used for | `metadata` shape |
|---|---|---|
| `status_change` | Every status transition | `{ old_status, new_status, reason?, payment_reference?, refund_amount?, informed_confirmed?, refund_completed_confirmed?, sent_email }` |
| `admin_note` | Manual notes from the detail-modal "+ Not Ekle" button. Also used by `update-registration.js` for per-field change records (`metadata.kind = 'field_change'`, `field`, `old_value`, `new_value`). | varies |
| `contact` | "+ İletişim Kaydı Ekle" dialog | `{ contact_method: 'phone' \| 'email' \| 'in_person' }` |
| `email_sent` | Automated; written whenever an email is dispatched | `{ email_type, to_address }` |
| `system` | Reserved for automated events with no explicit category (cron runs, etc.) | varies |

Admin status changes write a single `status_change` entry. `email_sent` entries now come only from `api/register.js` (Email 1 and Email 2 on application) — `update-status.js` dispatches nothing.

## 10. Styling rules

- **Use design tokens, not raw values.** All colors, spacing, font sizes, radii, shadows, and durations come from the CSS custom properties in `design-system/colors_and_type.css` (e.g. `var(--teal-500)`, `var(--space-6)`, `var(--shadow-2)`).
- **Exceptions.** A small number of `rgba(255,255,255, 0.X)` overlays on dark sections are inlined where needed. If a new color is required, add it as a token first.
- Component classes use loose BEM: `.block`, `.block__element`, `.block--modifier`. New shared components belong in `components.css`. Page-specific layouts go under `styles/pages/`.
- Don't add a CSS file or stylesheet `<link>` without a clear reason. Prefer extending `components.css`.

## 11. Testing locally

```sh
cd /Users/denizsarikaya/SonoInjection/web
python3 -m http.server 8000
# open http://localhost:8000/  or  /kayit/  or  /kayit-mart/  or  /deneme-kayit/admin/
```

ES module imports require a server (won't work via `file://`).

Pre-commit checklist for the marketing site:
- TR↔EN switcher round-trips on every page
- The course detail language switcher points to the sister detail page (not the homepage)
- Faculty photos load on homepage, faculty page, and course detail
- DevTools console is clean

Pre-commit checklist for the registration forms and `/deneme-kayit/admin/`:
- **Each** registration page shows its own course in the hero — `/kayit/` says 17 Ocak 2027, `/kayit-mart/` says 3 Nisan 2027 — in both languages, and still does after the TR/EN toggle
- Both forms submit and show the success state (against the real API or with `USE_MOCK_RESPONSE = true`)
- All required fields enforce validation; `Seçiniz` placeholders cannot be left selected
- Admin page renders Supabase data, filters work, and per-row actions update the row in place
- Mock-mode banner is visible on `/deneme-kayit/admin/`
- Console is clean

### Diagnostic scripts (when /api/register misbehaves)

When the production API returns a 500 with no helpful Vercel logs, reproduce the failing call locally against the real Supabase:

1. Pull the production env into a local file: `vercel env pull .env.local` (or paste `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` by hand). The file is gitignored.
2. Run one of the scripts under `scripts/`:
   - `node --env-file=.env.local scripts/test-event-fetch.js` — verifies the events row exists and the URL/key are valid.
   - `node --env-file=.env.local scripts/test-register-insert.js` — runs the same insert payload `api/register.js` writes, with a synthetic email; cleans up on success. Surfaces the raw Postgres error (e.g. constraint violations) that the function masks behind `INSERT_FAILED`.

Each script prints the full Supabase response (`data`, `error` with all enumerable properties, HTTP status). Errors come back with a Postgres `code` like `23502` (not-null violation) or `23503` (foreign-key violation) that points directly at the offending column / table.

## 12. Deployment

Vercel auto-deploys every push to `main` on the `sonoinjection/web` GitHub repo. Production target is `sonoinjection.com`.

DNS (Squarespace, backed by Google Cloud DNS):
- Apex `A` → `76.76.21.21` (Vercel anycast)
- `www` `CNAME` → `cname.vercel-dns.com.`
- Google Workspace `MX` records and Resend's `send.` subdomain TXT/CNAME records are left in place — do not touch them when editing DNS.

GitHub Pages is decommissioned (`Settings → Pages → Source: None`).

Live URLs:
- `sonoinjection.com` — marketing site (TR + EN), served directly from `/`
- `sonoinjection.com/kayit/` — registration form, January 2027 course
- `sonoinjection.com/kayit-mart/` — registration form, April 2027 course
- `sonoinjection.com/deneme-kayit/admin/` — admin board (magic-link auth via Supabase + `ADMIN_ALLOWLIST`; URL deliberately kept off `/kayit/` as soft gating)
- `sonoinjection.com/api/*` — serverless functions (`register`, `admin/*`)

## 13. Voice & copy

- Course name is always written `SonoInjection` (one word, capital S and I).
- Brand voice: professional, confidence-building, second person ("you will…"). See `design-system/README.md`.
- No emoji in production copy. Lucide line icons (inlined SVG or CDN) only.
