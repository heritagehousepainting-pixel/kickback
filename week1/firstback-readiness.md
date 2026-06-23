# FirstBack → Kickback: Build-Readiness Audit
### Week-1 Deliverable — Lane A (Infrastructure Audit)
**Date:** 2026-06-22 | **Auditor:** Claude (agent, Lane A) | **Status:** Spec/readiness doc only — no production code ships this week

---

## UPDATE 2026-06-22 — EMAIL-FIRST PIVOT

**Product decision:** WorkVouch v1 is now EMAIL-FIRST, not SMS-first. This changes what FirstBack reuse is relevant for the comms layer.

**Impact on this document:**
- **FirstBack's SMS layer (`tc_messaging.py`, `messaging.py`) is NO LONGER the v1 comms reuse target for homeowner-facing communication.** The email-sending layer is a NEW BUILD using a transactional email provider (Resend or Postmark), not adapted from FirstBack's Twilio-backed SMS infrastructure.
- FirstBack likely has no existing email-sending capability (no email provider integration observed in the audit). If in doubt, verify on disk — but do not assume reuse here.
- **Reuse that REMAINS VALID:** contractor data model (`businesses` table), no-login token architecture (`intake_token` / `vault_token`), auth (`auth.py`), consent ledger (`consent.py`), suppression check (`db.py`), audit log, UI components, and route patterns. These are unchanged.
- **A2P 10DLC is DROPPED from the v1 critical path.** BLOCKER #0 and BLOCKER #1 (A2P 10DLC / campaign-scope questions) are now LOW-PRIORITY FUTURE items, not Week-2 gates. The Week-2 build checklist below is updated accordingly.
- **Compliance shifts from TCPA/SMS to CAN-SPAM/email:** every outgoing email needs a working unsubscribe link, a valid physical mailing address in the footer, accurate From/Subject, and honored opt-outs. Transactional confirmation emails (tied to a specific job the homeowner is part of) are lower-risk than marketing email but still include unsubscribe.
- **HONEST TRADEOFF (do not bury):** email engages less than SMS (lower open/response rate). Mitigations: these are warm/transactional emails (homeowner who just had work done); the concierge contractor can still personally text a nudge from their own phone; SMS can be added later once A2P clears. This was a deliberate founder decision trading channel strength for speed-to-market.

---

> **Verification basis:** Every line number, schema claim, row count, and status below was inspected on the REAL filesystem at `/Users/jonathanmorris/apps/` on 2026-06-22. Where a draft assumption was wrong, it is corrected here and the correction is grounded in what was observed on disk.

---

## IMPORTANT HUMAN GATE

**Do not begin any Week-2 build task until Jonathan has received responses from at least 3 of 5 trade partners and the result is ≥3 yes.** The entire Week-2 checklist below is contingent on that validation gate passing. If fewer than 3 say yes, the referrer tier is broken and the plan must be reworked before any code is written.

---

## Section 1: Infrastructure Audit Summary

**Canonical path:** `/Users/jonathanmorris/apps/firstback/` — this is where the FirstBack codebase lives. Any note, memory doc, or external reference citing `~/ringback` or port `8800` is stale and wrong. **Confirmed on disk: `~/ringback` does NOT exist** (and `/Users/jonathanmorris/apps/kickback/` does not exist yet either — no code has shipped). Disregard the `~/ringback` references everywhere.

FirstBack is a production-quality Flask application written in Python 3.14.5 (venv) / 3.14.6 (system). It is backed by a single-file SQLite database (`firstback.db`), is multi-tenant by `business_id`, and has a shared kernel at `/Users/jonathanmorris/apps/trades_core/` that is vendored (copied, not symlinked or imported at runtime) into each product. The app has 33 top-level templates + 8 UI components (41 total files under `templates/`) — confirmed by count on disk.

SMS is wired for Twilio but is currently in an uncredentialed state: the three Twilio lines (`TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER`) are commented out in `.env` (lines 30–32). When those variables are absent, `messaging.configured()` returns `False`.

**CORRECTION (was wrong in the draft): there IS a "simulated" state, and it is the explicit, honest fallback.** When Twilio is unconfigured, `send_sms()` returns `{"status": "simulated"}` (observed at `messaging.py` lines 155 and 222; the module docstring at line 16 describes "demo mode" that records sends honestly). So unconfigured sends are RECORDED as `"simulated"`, not merely "logged and dropped." Builders must look for `status == "simulated"` in send responses. The mechanism (absence of creds → `configured()` False) is right; the "no simulated mode" framing was wrong.

The codebase is clean and demonstrates real production intent (suppression checks, consent ledger, A2P compliance gate, quiet hours, audit logging). Kickback can reuse a substantial portion as-is — with two important mechanism corrections in Section 2.

---

## Section 2: Reuse Map

### ⚠️ TWO P0 SYNC-MECHANISM CORRECTIONS (read before any Day-1 build step)

**P0-1 — `sync.py` will NOT seed a fresh `kickback/` directory.** The file map lives in the `SHARED` dict inside `/Users/jonathanmorris/apps/trades_core/check_sync.py`, and that dict targets ONLY `JM` (jobmagnet) and `RB` (firstback) — confirmed by reading the file. Running `python3 trades_core/sync.py` against a new `kickback/` directory does **nothing** because kickback isn't in the map. **Fix:** Day-1 must FIRST add kickback target paths to the `SHARED` dict in `check_sync.py`, THEN run sync. Treat this as a 2-step edit, not a turnkey command.

**P0-2 — the shared messaging module is vendored as `tc_messaging.py`, NOT `messaging.py`.** Confirmed on disk: the `SHARED` dict maps canonical `messaging.py` → each app's `tc_messaging.py`. Each app keeps its OWN, larger, NON-synced `messaging.py` (firstback's is 28KB and imports `tc_messaging` at line 33) that contains the actual `send_sms()` (line 77), the A2P gate (line 140), the `is_suppressed` calls (lines 110, 201), and the `"simulated"` logging. So the draft's headline claim — "Kickback calls `send_sms()` in `messaging.py` unchanged, drop-in" — is WRONG. `send_sms()` lives in firstback's app-specific, non-synced `messaging.py` and must be **COPIED AND ADAPTED into Kickback**, not synced. The synced kernel is exactly: `convos.py, auth.py, llm.py, consent.py, db_core.py, tc_messaging.py, test_compliance_core.py, static/assistant.css, static/tokens.css`. **`messaging.py` is NOT in that list.** This is the single most consequential correction for the builder.

### Bucket A — Reuse (corrected mechanism per file)

| Component | Source file(s) | Reuse mechanism |
|---|---|---|
| Email send seam | NEW BUILD — Resend or Postmark SDK | **NOT a FirstBack reuse.** FirstBack has no email-sending layer (verify on disk). Build a new `email.py` in Kickback using the chosen provider's SDK. Include CAN-SPAM unsubscribe + physical address in all sends. |
| SMS send seam (FUTURE only) | `messaging.py` — `send_sms()` (line 77) | NOT needed for v1. If SMS reminders are added later: COPY-AND-ADAPT into Kickback (app-specific, NOT synced). Suppression, quiet hours, A2P gate, `"simulated"` logging all included. |
| Outbound policy core (SMS, FUTURE only) | `tc_messaging.py` (synced kernel) | NOT needed for v1 email path. Relevant later if/when SMS is added. |
| Opt-out / unsubscribe | `consent.py` (synced) + new email unsubscribe token | Synced kernel for consent-ledger events. For email: also wire a per-recipient unsubscribe token (store in `referrals` or a new `email_preferences` table) and honor opt-outs within 10 business days (CAN-SPAM). |
| Consent ledger | `consent.py` — `ensure_ledger()`, `record()`, `current_status()` | Synced kernel. Append-only, idempotent. NOTE: the `consent_ledger` TABLE is lazy-created at boot by `ensure_ledger()` — confirmed absent on disk until first run; Kickback must call it during init. |
| Suppression check | `db.py` — `is_suppressed(business_id, number)` at line 2257 | Called by the copied `messaging.py` as `db.is_suppressed(biz_id, to)` (lines 110, 201). NOT in `consent.py`. |
| Contractor data model | `db.py` — `businesses` table | Kickback subscriber = a `businesses` record. Columns include `twilio_number`, `stripe_customer_id`, `a2p_status`, `micro_site_slug`. **Do NOT clone `firstback.db` as a seed — it holds 359 test/fixture business rows.** |
| Referrer roster seed | `db.py` — `contacts` + `contacts_consent` tables | **CONFIRMED EMPTY: 0 rows in both.** The Roster renders its empty state until Jonathan imports contacts. |
| Lead / job record | `db.py` — `leads` table | Schema: `id, business_id, name, phone, source` (default `'missed_call'`), `status, urgent, created_at`. **Confirmed: the only `source` value on disk is `'missed_call'` (488 rows, all test/missed-call data).** `source='referral'` is a NEW value. Requires one migration column (Bucket B). |
| Message thread | `db.py` — `messages` table | Referral SMS thread stored like a FirstBack thread (`lead_id` FK). |
| Scheduled nudges | `db.py` — `scheduled_messages` table | Referral follow-up SMS has a storage home. |
| Audit trail | `db.py` — `audit_log` table | Schema: `id, business_id, action, detail, created_at`. Mark Paid writes here. |
| Auth / session | `auth.py` (synced kernel) — `login_required` | Apply to all `/dashboard/*` Kickback routes. |
| Token pattern | `app.py` — `secrets.token_urlsafe(32)` (line 427) | Kickback uses the same stdlib pattern for `intake_token` / `vault_token`. No new dependency. |
| UI components | `templates/components/ui/` — `badge, button, card, chat_bubble, data_table, empty_state, input, stat_tile` (.html) | All 8 confirmed present; usable as-is. |
| Config / env | `config.py` | Twilio wiring, quiet hours, timezone, env loading. Kickback's own `.env` populates the same pattern. |
| Stripe wiring | `db.py` — `stripe_customer_id` on `businesses`; `billing.py` | Infrastructure exists. Kickback needs only a new price ID + plan-check middleware (Week 3). |

### Bucket B — Reuse with minor extension

| Component | Extension needed |
|---|---|
| consent ledger | Add a `dual_attested` event type string when recording the referrer's self-certification. No schema change — `event` is free-text. |
| `leads` table | Add `referral_id INTEGER` FK → new `referrals` table. One `ALTER TABLE`; existing columns and the `source` default are unchanged. |
| `businesses` table | Add `kickback_reward_amount INTEGER` (cents) + `kickback_intake_token TEXT UNIQUE`. One migration (or a separate `kickback_settings` table — inline is simpler for v1). |
| `.env` | Add email provider API key (Resend or Postmark). Twilio lines (FUTURE only — NOT v1): populate the three Twilio lines after A2P approval if/when SMS reminders are added. Add `KICKBACK_SECRET` for token signing if needed. |

### Bucket C — Not needed for Kickback v1 (explicitly excluded)

`appointments`, `busy_days`, `voice_calls`, `assistant_*` tables, `llm_usage`, `number_reputation`, `spam_flags`, `calls`, `roi_milestones` — skip entirely.

### Architecture note on `trades_core` imports

Kickback's `app.py` imports from its LOCAL synced/copied kernel files, not from `trades_core` directly. There is no runtime import path to `trades_core`; `from trades_core import messaging` raises `ImportError`. Workflow: edit the canonical file in `/Users/jonathanmorris/apps/trades_core/`, then run `python3 trades_core/sync.py` to push to every product copy — but FIRST add kickback to the `SHARED` map (P0-1). Editing a product copy directly causes silent divergence; `check_sync.py` fails loudly on drift.

### Route pattern reuse (not template reuse)

The `/c/<slug>` route in `app.py` (line 530) looks up a business by `micro_site_slug` and renders `microsite.html` — a legal-identity / A2P compliance page for Twilio review, NOT a transactional page. **Kickback borrows the route PATTERN only** (public route, no auth, Jinja template, graceful 404). The Pending Vault and intake templates are written from scratch; the CSS skeleton of `microsite.html` may be referenced for mobile-first layout, nothing more.

---

## Section 3: New Components (built from scratch)

### Two-token architecture (resolve before Day 1)

- **`intake_token`** — one standing token per contractor (on `businesses.kickback_intake_token`). The shareable `/r/<intake_token>` link. Permanent in v1.
- **`vault_token`** — one unique token per referral submission (on `referrals.vault_token`). Powers the Pending Vault URL `/v/<vault_token>`. Unique per row.

Using one value for both would break the `UNIQUE` constraint on the second submission via the same link. Name them differently everywhere.

### New component list

**1. `referrals` table**
```
id INTEGER PRIMARY KEY AUTOINCREMENT
business_id INTEGER NOT NULL          -- FK → businesses.id
referrer_contact_id INTEGER           -- FK → contacts.id (NULL if referrer is new)
referred_lead_id INTEGER              -- FK → leads.id
job_name TEXT
reward_amount_cents INTEGER           -- copied from businesses.kickback_reward_amount at submission
status TEXT DEFAULT 'pending'         -- 'pending' | 'won' | 'paid'
vault_token TEXT UNIQUE NOT NULL      -- generated at submission; powers /v/<vault_token>
created_at TEXT
won_at TEXT
paid_at TEXT
intake_token_used TEXT                -- which contractor intake_token was used (audit)
link_rotated_at TEXT                  -- reserved for Week-3 link rotation; NULL in v1
```

**2. `attestations` table**
```
id INTEGER PRIMARY KEY AUTOINCREMENT
business_id INTEGER NOT NULL
referrer_contact_id INTEGER
referral_id INTEGER NOT NULL          -- FK → referrals.id
attested_at TEXT NOT NULL
realtor_flag INTEGER DEFAULT 0        -- 1 = self-identified licensed realtor
insurance_restoration_flag INTEGER DEFAULT 0
ip TEXT                               -- remote IP at attestation (legal record)
attestation_text TEXT                 -- exact displayed language, stored verbatim
```

**3. `GET /r/<intake_token>`** — intake form (no login): referrer name/phone, homeowner name/phone, job description, plus the dual-attestation checkboxes (exact language in Section 5). Maps `intake_token` → a `businesses` row; friendly 404 if not found.

**4. `POST /r/<intake_token>`** — handler (no login): validate both attestation boxes; if `realtor_flag` OR `insurance_restoration_flag` → do NOT create a referral, redirect to the Realtor Advantage stub. Else generate `vault_token = secrets.token_urlsafe(20)`; create `referrals` (pending), `attestations` (store `attestation_text` verbatim + IP), `leads` (source='referral', referral_id FK); record consent-ledger event for the referrer; send an OWNER-alert EMAIL via the new `email.py` module (transactional, CAN-SPAM compliant, includes unsubscribe); redirect to `/v/<vault_token>`. NOTE: the intake form captures the homeowner's EMAIL as the primary contact field (phone optional).

**5. `GET /v/<vault_token>`** — Pending Vault (no login): look up by `vault_token`; render reward amount, status badge (Pending/Won/Paid), job name, paid date if paid. Mobile-first, zero chrome, uses `badge.html`. Friendly 404. Template from scratch; borrow `microsite.html` CSS skeleton only.

**6. `POST /dashboard/referrals/<id>/mark-paid`** — Mark Paid (login required): set `paid_at`, `status='paid'`; write `audit_log` (`action='mark_paid'`). Send a "Mark Paid" confirmation EMAIL to the referrer via the new `email.py` module (CAN-SPAM compliant, includes unsubscribe). Check whether the referrer has unsubscribed before sending; write an `"email_suppressed"` audit entry and surface a visible warning to the contractor if so. Apply `login_required`. NOTE: no A2P gate needed — email bypasses carrier registration entirely.

**7. `GET /dashboard/referrals`** — Referrer Roster (login required): all referrals for the contractor's `business_id`, rendered with `data_table.html`. Empty state via `empty_state.html` (expected until contacts/referrals exist). Apply `login_required`.

**8. Kickback onboarding step** — contractor sets reward amount (integer cents on `businesses.kickback_reward_amount`); system generates `intake_token = secrets.token_urlsafe(20)` → `businesses.kickback_intake_token`; show shareable `/r/<intake_token>` link + QR. Separate Kickback onboarding route.

**9. QR code** — `GET /dashboard/referrals/qr` returns a PNG QR for the intake link. New dependency: the pure-Python `qrcode` wrapper (see RISK 4 — now LOW). Fallback: the share link works without QR; QR is a Day-5 nice-to-have, not a gate.

**10. Kickback Stripe billing — DEFERRED to Week 3.** Jonathan creates the product (human task). Billing is manual for customers 1–10.

**11. Realtor Advantage stub** — static HTML (Week-2 stub): "Thank you — as a licensed real estate agent we can't offer a cash referral, but we'd love to offer Realtor Advantage: co-branding + priority scheduling. [Contact us]." Full page is Week-3 scope.

---

## Section 4: Ordered Week-2 Build Checklist

> **GATE: Do not begin until ≥3 of 5 trade partners have said yes to Jonathan's outreach.**

### Day 1 — DB foundation + email provider setup
1. Create `/Users/jonathanmorris/apps/kickback/` — a SIBLING of firstback, not a subdirectory.
2. **FIRST edit `trades_core/check_sync.py`: add a `KB = ROOT / "kickback"` target and add kickback paths to the `SHARED` dict** (P0-1). THEN run `python3 trades_core/sync.py` to vendor the synced kernel (`convos.py, auth.py, llm.py, consent.py, db_core.py, tc_messaging.py`) into kickback. NOTE: `tc_messaging.py` is synced but is NOT the email layer — it is the SMS policy core and will sit idle for v1.
3. **Build new `email.py` in kickback** — this is a NEW file, not copied from firstback (firstback has no email layer). Install Resend or Postmark SDK (`pip install resend` or `pip install postmarker`). Wire CAN-SPAM footer (physical address + unsubscribe link) into every outgoing send. Store the API key in kickback's `.env`.
4. Create `kickback.db` at `/Users/jonathanmorris/apps/kickback/kickback.db`. Set `DB_PATH` in Kickback's own `.env`. **Do NOT clone `firstback.db` (359 fixture rows).**
5. Write `kickback_db.py` migration: `referrals` + `attestations` tables, plus the subset of FirstBack tables Kickback uses (`businesses, contacts, leads, messages, audit_log, scheduled_messages`). Add an `email_unsubscribes` table or an `unsubscribed` boolean on `contacts` to honor CAN-SPAM opt-outs. The `consent_ledger` table is created at boot via `ensure_ledger()` — call it during init.
6. Add `referral_id INTEGER` FK column to `leads`.
7. Add `kickback_reward_amount INTEGER`, `kickback_intake_token TEXT UNIQUE`, and `homeowner_email TEXT` to `businesses` / `referrals` as needed for the email channel.
8. Verify with `sqlite3 kickback.db .schema` — confirm all tables + constraints.

### Day 2 — Referral intake + attestation
9. `GET /r/<intake_token>` route + intake form template (exact attestation language, Section 5). Capture homeowner **EMAIL** as the primary contact field (phone optional).
10. `POST /r/<intake_token>` handler: attestation validation, Realtor Advantage redirect, referral/attestation/lead creation, consent-ledger record, owner-alert EMAIL via `email.py`, redirect to `/v/<vault_token>`.
11. Manual test: submit → confirm `referrals`/`attestations`/`leads` rows created; confirm owner-alert email received; confirm NO row when attestation boxes unchecked.

### Day 3 — Pending Vault
12. `GET /v/<vault_token>` + `pending_vault.html` (mobile-first, `badge.html`, borrow `microsite.html` CSS skeleton).
13. Friendly 404 on token-not-found (no stack trace).
14. `pending`/`won`/`paid` badge rendering.
15. Manual test: submit → follow redirect → confirm "Pending $[amount] for the [job] job."

### Day 4 — Contractor dashboard
16. `GET /dashboard/referrals` Roster (`data_table.html`, `login_required`).
17. `POST /dashboard/referrals/<id>/mark-paid`: set `paid_at`, update status, write audit log; check whether referrer has unsubscribed from email before sending, surface a visible warning if so (do not silently fail); `login_required`.
18. Wire "Mark Paid" confirmation EMAIL via `email.py`. No A2P gate needed. The UI should show the contractor confirmation that the email was sent (or suppressed due to unsubscribe).
19. Realtor Advantage stub (static HTML).
20. **Decide the FirstBack-subscriber assumption BEFORE this day:** does a Kickback-only contractor need a new `businesses` row in `kickback.db`? (Less load-bearing than before since no Twilio number is needed for v1 homeowner comms.)

### Day 5 — Onboarding + QR + pre-flight (now LOWER risk)
21. Onboarding route: set reward amount, generate + store `kickback_intake_token`, show `/r/<token>` link.
22. Pre-flight: `pip install qrcode` in the kickback venv. **Pillow already builds (see RISK 4) — only the pure-Python `qrcode` wrapper is needed; this is near-trivial.**
23. If install succeeds: `GET /dashboard/referrals/qr` returning PNG QR.
24. Smoke test end-to-end: intake (capture homeowner email) → vault → mark paid → audit log written, email sends confirmed via provider dashboard.
25. **Do not uncomment Twilio credentials** — not needed for v1. SMS remains a future supplemental channel.

### Deferred to Week 3
Kickback Stripe billing · full Realtor Advantage page · per-job referral tokens · referral analytics · link rotation (`link_rotated_at`) · automated follow-up email nudges.

### Deferred / Future (post-launch, optional)
A2P 10DLC registration · Twilio credentials · SMS reminder channel (supplement to email, not a replacement).

---

## Section 5: Blockers and Risks

### ~~BLOCKER #0~~ — DOWNGRADED: no longer a v1 blocker — A2P 10DLC / SMS gate
~~`messaging.py` line 140 (verified verbatim): A2P gate blocks all `gate=True` SMS sends.~~ WorkVouch v1 is now email-first. The A2P gate in `messaging.py` is irrelevant for v1 homeowner-facing communication. A2P 10DLC registration is a future/optional item for when SMS reminders are added. Heritage House Painting remains `a2p_status = unregistered` — this is acceptable for v1. No action needed before Week-2 build.

### ~~BLOCKER #1~~ — DOWNGRADED: future/optional — A2P campaign scope for referrer SMS
~~A2P campaign scope question for referrer SMS.~~ Not a v1 concern since v1 sends no platform SMS to homeowners or referrers. When/if SMS reminders are added later, revisit whether the existing FirstBack A2P campaign covers referrer confirmation messages or if a new campaign is needed.

### BLOCKER #2 (renumbered) — SEVERITY: LOW (downgraded) — contractor `businesses` row for email
With email-first v1, there is no Twilio number dependency for homeowner comms. The remaining question is only whether Kickback-only contractors need a new `businesses` row in `kickback.db`. For concierge v1 (1–10 customers Jonathan onboards himself), this is straightforward: create a `businesses` row at Kickback onboarding. Document the assumption in the README. Severity is now LOW — there is no broken guardrail risk as there was with the SMS-from-platform-number scenario.

### RISK 3 — SEVERITY: MEDIUM — `trades_core` sync discipline
Editing a product copy directly (instead of `trades_core/`) silently diverges the apps. Rule: edit in `trades_core/`, run `python3 trades_core/sync.py`; run `python3 trades_core/check_sync.py` before any commit. Remember P0-1 (kickback must be added to `SHARED`) and P0-2 (`messaging.py` is app-specific and NOT synced — only `tc_messaging.py` is). Document both in the README.

### RISK 4 — SEVERITY: LOW (downgraded from MEDIUM) — QR dependency on Python 3.14
**Verified on disk: Pillow 12.2.0 already builds and imports cleanly in the firstback venv (Python 3.14.5).** The C-extension build hazard this risk was premised on is already cleared. Only the pure-Python `qrcode` wrapper (no C extensions) needs installing — near-zero risk. Keep the Day-5 `pip install qrcode` as a trivial pre-flight; do not treat QR as a real hazard. If anything fails, the share link works without QR.

### RISK 5 — SEVERITY: MEDIUM — Dual attestation requires exact displayed language
A checkbox with no displayed text has no legal meaning. The intake form must display the following verbatim (subject to attorney review — legal lane):

> "I confirm that I am not a licensed real estate agent and I am not an insurance-restoration contractor acting in a professional capacity. I understand that cash referral rewards are not available to licensed real estate agents or insurance-restoration contractors."

Store the exact text shown in `attestations.attestation_text` at submission. If the attorney recommends different language, update the stored value — the stored text is the legal record.

### RISK 6 — SEVERITY: NOT APPLICABLE FOR V1 — Twilio credentials not yet populated
The three Twilio lines are commented out in `.env` (30–32). This is fine for v1 — WorkVouch v1 is email-first and does not use platform SMS. If/when SMS reminders are added as a future supplemental channel: populate the three lines only after A2P is `approved`.

### RISK 7 — SEVERITY: LOW — Contacts table is CONFIRMED empty
**Verified: `contacts` = 0 rows, `contacts_consent` = 0 rows in `firstback.db`.** The Referrer Roster renders its empty state until Jonathan imports contacts. (`leads` has 488 rows, but they're test/missed-call data, not referrers.)

### RISK 8 — SEVERITY: LOW — Standing link has no expiry/rotation in v1
The `kickback_intake_token` is permanent in v1. If it leaks, anyone can submit fake leads. `referrals.link_rotated_at` is reserved for a Week-3 rotate button. For concierge v1 (1–10 customers) the risk is acceptable; flag it in onboarding copy.

### RISK 9 — SEVERITY: LOW — Stripe plan ID for Kickback
Kickback needs a new Stripe product + price IDs ($79/mo, $790/yr). Jonathan creates it (human task). Not a Week-2 blocker — billing is manual for customers 1–10.

---

## Section 6: Separation Architecture

Kickback runs as a SEPARATE Flask process in its own directory (`/Users/jonathanmorris/apps/kickback/`) on a separate port (suggested `:8801`), with its own `kickback.db`, its own `.env`, and its own `app.py` that imports its LOCAL synced/copied kernel files. It is NOT routes bolted onto firstback's `app.py`. The two products are siblings under `/Users/jonathanmorris/apps/`. The `trades_core/` kernel is the shared source of truth; each app holds a vendored copy. A contractor who is both a FirstBack and Kickback user has two `businesses` rows (one per DB) — acceptable for concierge v1; a unified multi-product DB is a v2 concern.

---

## Quick Reference: File Locations

| Item | Path |
|---|---|
| FirstBack app root | `/Users/jonathanmorris/apps/firstback/` |
| FirstBack DB | `/Users/jonathanmorris/apps/firstback/firstback.db` |
| trades_core kernel | `/Users/jonathanmorris/apps/trades_core/` |
| trades_core sync map | `/Users/jonathanmorris/apps/trades_core/check_sync.py` (`SHARED` dict) |
| trades_core sync script | `/Users/jonathanmorris/apps/trades_core/sync.py` |
| Proposed Kickback app root | `/Users/jonathanmorris/apps/kickback/` (does NOT exist yet) |
| Proposed Kickback DB | `/Users/jonathanmorris/apps/kickback/kickback.db` |
| SMS send seam (COPY, not synced) | `/Users/jonathanmorris/apps/firstback/messaging.py` (`send_sms` line 77) |
| Outbound policy core (SYNCED) | `/Users/jonathanmorris/apps/firstback/tc_messaging.py` |
| A2P gate | `/Users/jonathanmorris/apps/firstback/messaging.py` line 140 |
| a2p_ready | `/Users/jonathanmorris/apps/firstback/compliance.py` line 42 |
| Suppression check | `/Users/jonathanmorris/apps/firstback/db.py` line 2257 |
| Consent ledger | `/Users/jonathanmorris/apps/firstback/consent.py` |
| UI components | `/Users/jonathanmorris/apps/firstback/templates/components/ui/` |
| TCR microsite (pattern only) | `/Users/jonathanmorris/apps/firstback/app.py` line 530, `microsite.html` |
