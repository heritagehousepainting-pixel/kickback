# WorkVouch — Master Roadmap (v2 Macro Plan)

**Product owner:** Jonathan Morris (Heritage House Painting, Main Line PA)
**Document date:** 2026-06-22
**Naming:** Product name = **WorkVouch** (selected 2026-06-22; pending live USPTO TESS clearance in IC 035/042). "Kickback" was KILLED — the word also denotes a criminal bribe, disqualifying it for a contractor/legal audience. The "Trade___" stem is off-limits (collides with the TradeSource venture). See `week1/legal-naming-brief.md`.

**Decisions log (2026-06-22):**
- **Standalone suite:** all three apps (FirstBack, JobMagnet, WorkVouch) onboard STANDALONE — no app requires another.
- **Standalone guardrail fix** *(refined by the Email-first decision below — the nudge to the Vault page is now an email, not a text):* a standalone WorkVouch contractor has no FirstBack-provisioned Twilio number, so job-done confirmation happens on the no-login Vault WEB page (homeowner taps "confirm"), with an optional contractor nudge via tap-to-text (an `sms:` deep link, prefilled, sent from the contractor's OWN phone). v1 sends ZERO platform SMS to homeowners → preserves the TCPA guardrail without per-contractor number provisioning. A2P/Twilio is only needed later for automated reminders.
- **Attorney timing:** the ~$500 PA opinion letter is deferred until the 5-partner validation passes the kill rule.
- **Email-first (2026-06-22) — SUPERSEDES earlier SMS-first / A2P notes:** WorkVouch v1 is now EMAIL-FIRST. Referral invites and the job-done confirmation nudge go to the homeowner by email (a link/button to the no-login Vault page). The no-login intake form captures the homeowner's EMAIL as the primary contact (phone optional). The no-login Vault and Visible Pending Vault mechanics are UNCHANGED — they are delivered/nudged by email instead of SMS. The contractor still pays the referrer off-platform and taps "Mark Paid" — v1 holds NO money (unchanged). Compliance shifts from TCPA/SMS to CAN-SPAM/email (much lighter): every email needs a working unsubscribe link, a valid physical mailing address in the footer, accurate From/Subject headers, and honored opt-outs. The realtor + insurance/restoration EXCLUSION via dual attestation is UNCHANGED. A2P 10DLC registration is NO LONGER a v1 blocker — it is removed from the critical path. Email needs no carrier registration. SMS reminders remain a documented FUTURE enhancement (added later, once A2P clears), not a v1 dependency. HONEST TRADEOFF: email engages less than SMS (lower open/response rate). Mitigations: these are warm/transactional emails (homeowner who just had work done); the concierge contractor can still personally text a nudge from their own phone; SMS can be added later. This is a deliberate founder decision trading channel strength for speed-to-market (no A2P wait) and lighter compliance.

---

## What this product is (one paragraph)

A contractor-owned referral tool. A contractor subscribes (~$79/mo or $790/yr), sets a fixed cash reward, and their EXISTING network of non-competing trade partners + delighted past customers refers new jobs via a no-login link/QR (email-first; no app install for anyone but the contractor). The core mechanic is the **Visible Pending Vault**: a no-login per-job status page ("pending $150 for the Morris job — paid June 28"), delivered and nudged by email.

**v1 HOLDS NO MONEY.** The contractor pays the referrer off-platform (their own Venmo/Zelle/cash) and taps "Mark Paid." The app is the RECORD + the NUDGE, not a payment rail. This deliberately deletes money-transmitter / Stripe-ToS / chargeback / KYC / 1099 / fraud-tail risk.

**v1 is a CONCIERGE MVP** — Jonathan is the manual backend for customers 1–10.

---

## Pricing

| Plan | Price | Notes |
|---|---|---|
| Monthly | $79/mo | Stripe product to be created by Jonathan (human task) — deferred to Week 3, billing is manual for customers 1–10 |
| Annual | $790/yr | ~17% discount vs monthly; same Stripe product, second price ID |

For customers 1–10, billing is **manual/concierge** — no Stripe automation ships before Week 3.

---

## LOCKED legal guardrails (do not violate without attorney sign-off)

1. **v1 moves no money.** The platform never sees, holds, routes, or instructs the payment. It records a contractor-asserted status only. The contractor pays the referrer with their own Venmo/Zelle/cash/check, off-platform.
2. **Job-done confirmation is captured on the no-login Vault web page** (the homeowner taps "confirm"), reached via a transactional, CAN-SPAM-compliant email (unsubscribe link + physical address in footer). The platform sends NO SMS to homeowners in v1; SMS reminders are a future enhancement gated on A2P. (The contractor may always send a personal nudge from their own phone.)
3. **Licensed realtors are EXCLUDED as PAID referrers** via affirmative dual attestation; they are routed to a NON-CASH "Realtor Advantage" (co-branding / priority scheduling) only.
4. **Insurance / restoration contractors are EXCLUDED as PAID referrers** via the same dual attestation (avoids insurance-claim referral-fee exposure).
5. **Dual attestation is the legal record:** the referrer self-certifies "I am not a licensed real estate agent / not an insurance-restoration contractor" and the exact displayed text is stored verbatim at submission time.

All five guardrails are pending confirmation from a PA-licensed attorney (see Week-1 legal brief + `SETUP_NEEDED.md`).

---

## Kill criteria (decide BEFORE building)

**Demand-validation kill rule (gates the entire Week-2 build):**
Jonathan texts 5 real Heritage trade partners asking whether they'd actually use a link to track + get paid for referrals. Apply the ratio-based kill rule on actual responses (N):

| Partners reached (N) | NO count that = STOP |
|---|---|
| 5 | 3 |
| 4 | 3 |
| 3 | 2 |
| 2 | 2 |

**If more than half of actual responses are NO → STOP. Do not build the referrer-facing product.** The contractor-records angle may still be worth building; the referrer-pull mechanic is not validated. See `week1/validation-toolkit.md`.

**Rework signal (different from kill):** If most say YES but their "how I currently track" answer is "I just trust you / I forget about it / I never expected anything," the pain is the CONTRACTOR's, not the referrer's. That changes the marketing angle ("contractors love clean records"), not the build.

---

## Phased plan

### WEEK 1 — DE-RISK FIRST  **[IN PROGRESS]**
*No production app code ships this week. Four items, two of them human-gated.*

- [IN PROGRESS] **Validate demand (HUMAN-GATED):** Jonathan texts 5 real trade partners. Assets ready in `week1/validation-toolkit.md`. **Only Jonathan can send these.**
- [DONE] **Audit FirstBack infra** to confirm Pending Vault build-readiness for Week 2. Real filesystem inspected; findings + corrections in `week1/firstback-readiness.md`.
- [IN PROGRESS] **TM knockout** on "Kickback" / "BirdDog"; pick a name. Directional findings done; **live TESS clearance is human-gated.** See `week1/legal-naming-brief.md`.
- [IN PROGRESS] **Brief a PA-licensed attorney** for one ~$500 opinion letter. Copy-paste-ready brief drafted; **hiring/sending is human-gated.** See `week1/legal-naming-brief.md`.

### WEEK 2 — BUILD THE CONCIERGE MVP  *(GATED: only begins if ≥3 of 5 partners say yes)*
- Stand up `kickback` as a SIBLING app under `/Users/jonathanmorris/apps/kickback/` (separate Flask process, suggested port `:8801`, its own `kickback.db`).
- DB foundation: `referrals` + `attestations` tables; two-token architecture (`intake_token` per contractor, `vault_token` per referral).
- Referral intake form `/r/<intake_token>` (no login) + dual attestation; captures homeowner EMAIL as primary contact (phone optional).
- Pending Vault status page `/v/<vault_token>` (no login); link delivered by email.
- Contractor dashboard: Referrer Roster + Mark Paid (login required).
- Onboarding (reward amount + share link); QR as a Day-5 nice-to-have.
- Transactional email provider (Resend or Postmark) set up with SPF/DKIM/DMARC on a WorkVouch sending domain, CAN-SPAM physical address, and working unsubscribe link. No A2P registration needed — email replaces SMS for all homeowner-facing communication in v1.
- See `week1/firstback-readiness.md` for the ordered checklist and the two P0 sync-mechanism corrections.

### WEEK 3 — BILLING + REALTOR ADVANTAGE + LINK HYGIENE
- Kickback Stripe product + price IDs ($79/mo, $790/yr); plan-check middleware.
- Full Realtor Advantage page (non-cash track).
- Link rotation (`kickback_intake_token` rotation + `link_rotated_at`).
- Automated referral follow-up email nudges via `scheduled_messages`.
- FUTURE / OPTIONAL: SMS reminders (requires A2P 10DLC registration — 4–6 week lead time; add after A2P clears as a supplement to email, not a replacement).

### WEEKS 4–6 — RUN REAL REFERRALS (concierge)
- Onboard customers 1–10 by hand. Run real referrals end-to-end (duct-tape where needed).
- Fill the Kickback Proof Sheet from real completed referrals — the artifact shown to the next contractor.
- Evaluate email engagement rates; if low, begin A2P 10DLC registration to add SMS as a supplemental channel (4–6 week lead time from start).

### WEEKS 7–9 — HARDEN + SELF-SERVE ONBOARDING
- Move from concierge to self-serve contractor onboarding.
- Per-job referral tokens (v2 of the link model).
- Referral analytics / ROI dashboard for the contractor.
- Decide the Twilio-number provisioning path for Kickback-only contractors (see Blocker #2).

### WEEKS 10–12 — SCALE + SEED TRADESOURCE
- Multi-product unified DB architecture (retire the duplicate `businesses` row across `firstback.db` / `kickback.db`).
- Every confirmed referral = a verified contractor↔homeowner↔referrer edge → seeds the TradeSource marketplace graph.
- Evaluate a v2 money-movement tier ONLY with a fresh attorney opinion (re-opens money-transmitter/KYC/1099 risk that v1 deliberately avoids).

---

## Suite context

WorkVouch REUSES FirstBack's contractor data model and auth/token architecture, and seeds TradeSource (the vetted-contractor marketplace finale). The comms layer is a NEW EMAIL BUILD (Resend or Postmark) — FirstBack's SMS layer (`tc_messaging.py`) is NOT the v1 reuse target for homeowner-facing communication. Sibling apps under `/Users/jonathanmorris/apps/`: FirstBack, JobMagnet, Kickback, TradeSource. Shared kernel = `trades_core/` (vendored copies, sync discipline required — see readiness doc).

---

## Honesty ledger (what is real vs pending)

- **Real / verified:** FirstBack infra audit (filesystem inspected 2026-06-22). A2P status CONFIRMED `unregistered` (not a v1 blocker — email-first). `contacts` table CONFIRMED empty (0 rows). No `kickback/` directory exists yet — no code shipped.
- **Human-gated / NOT done:** texting the 5 partners; hiring the attorney; live TESS name clearance; Stripe product creation; importing real contacts; transactional email provider setup (Resend/Postmark) + SPF/DKIM/DMARC.
- **Future / optional (not v1-gated):** A2P 10DLC registration (needed only if SMS reminders are added as a supplemental channel post-launch).

Nothing human-gated is presented as complete.
