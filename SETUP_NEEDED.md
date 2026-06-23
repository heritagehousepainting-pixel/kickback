# SETUP NEEDED — What Jonathan Must Do Himself

**Date:** 2026-06-22
**Purpose:** Everything an agent CANNOT do for you — to move Kickback from simulated → live, and to unblock Week 2. Two of these are the locked WEEK-1 HUMAN GATES and must happen before any build.

---

## THE TWO WEEK-1 HUMAN GATES (do these first)

### GATE 1 — Text 5 real trade partners (demand validation) — BLOCKS THE ENTIRE WEEK-2 BUILD
- **What:** Text 5 real Heritage trade partners using the scripts in `week1/validation-toolkit.md`. Send from your PERSONAL cell — not a platform number, not your business line.
- **Why only you:** these are your relationships; an agent cannot and must not text your real partners.
- **Time:** ~10 min of active typing, spread across a day or two as replies come in (you must wait for each reply before sending the follow-up — this is NOT one sitting).
- **Decision after:** apply the ratio-based KILL RULE (more than half NO = stop and rework the referrer tier). Details in the toolkit.

### GATE 2 — Hire / brief a PA-licensed attorney ($500 opinion letter)
- **What:** Copy the ready-to-send brief from `week1/legal-naming-brief.md` (Part B), add your phone number, and email a PA-licensed attorney.
- **Find one:** PA Bar Lawyer Referral Service — 1-800-692-7375 / pabar.org. Local alternative: Montgomery County Bar (montgomerybar.org). Ask for business/payments/licensing experience.
- **Why only you:** agents cannot retain counsel or draw legal conclusions on your behalf.
- **What it covers:** money-transmitter status of no-money v1; contractor-to-contractor cash referral legality in PA (UTPCPL + HICPA); Realtor Advantage non-cash track (RESPA/NAR); dual-attestation evidentiary weight; out-of-state referrers; AND the referrer-SMS A2P-campaign-scope question (carried over from the infra audit's Blocker #1).

---

## CRITICAL-PATH ACCOUNT / KEY ACTIONS (start these NOW)

### Transactional email provider — WEEK-2 PREP — FAST (~hours, not weeks)
WorkVouch v1 is **email-first**. You need a transactional email provider before any homeowner-facing send can go live. This replaces A2P 10DLC as the v1 comms setup task.

- **Pick a provider:** Resend (resend.com) or Postmark (postmarkapp.com). Both are built for transactional deliverability and have generous free tiers. Resend has a slightly simpler onboarding; Postmark has a longer track record with ISPs. Either works.
- **What to set up:**
  1. Create an account and add a WorkVouch sending domain or subdomain (e.g., `mail.workvouch.com` or a subdomain of whatever domain you register for WorkVouch).
  2. Authenticate the sending domain: add the SPF, DKIM, and DMARC DNS records the provider gives you. This is a ~30-minute DNS task; propagation takes up to 24 hours.
  3. Get the API key and add it to Kickback's `.env`.
  4. Set a CAN-SPAM-compliant physical mailing address (your LLC or business address) for the email footer.
  5. Wire in a working unsubscribe link on every outgoing email. Transactional confirmation emails (tied to a specific job the homeowner is part of) are lower-risk than marketing email but still include unsubscribe.
- **Time:** account setup ~30 min; DNS auth up to 24 hours (set it early so it's clear before you send). No carrier registration, no 4–6 week wait.
- **CAN-SPAM rules (short version):** accurate From/Subject, working unsubscribe honored within 10 business days, physical mailing address in footer. Much lighter than TCPA.

### A2P 10DLC registration — FUTURE / OPTIONAL (NOT a v1 blocker)
- A2P 10DLC is **removed from the v1 critical path**. WorkVouch v1 sends no platform SMS to homeowners — email handles all homeowner-facing communication.
- **Status on disk (for reference):** Heritage House Painting (business id 1) is `a2p_status = unregistered`. This is fine for v1.
- **When to revisit:** if you add SMS reminders as a supplemental channel after launch (Weeks 4–6+), initiate A2P 10DLC brand + campaign registration at that time. The 4–6 week clock still applies when you get there.
- **Also ask the attorney (if/when you add SMS):** whether referral-confirmation SMS to trade-partner referrers falls under the existing FirstBack A2P campaign or needs a new campaign. Sending under the wrong campaign is a Twilio ToS violation.

### Twilio credentials (not needed for v1; keep commented out)
- The three Twilio lines are commented out in firstback's `.env` (lines 30–32). Leave them commented out for v1 — WorkVouch v1 does not use platform SMS.
- Do NOT uncomment Twilio credentials until A2P status is confirmed `approved` AND you are ready to add SMS as a supplemental channel (future, not v1).

### Stripe product (needed before any paid subscriber; deferred to Week 3)
- Create a Kickback Stripe product with two price IDs: $79/mo and $790/yr. ~10-minute task in the Stripe dashboard.
- Not a Week-2 blocker — billing is manual for customers 1–10. Agents cannot authenticate to Stripe on your behalf.

---

## NAME CLEARANCE (human-gated)
- Have a trademark attorney run a LIVE USPTO TESS search on your chosen name in IC 035 and IC 042 (and IC 009 if software is distributed rather than SaaS). The directional findings in the legal brief are NOT clearance.
- Avoid the "Trade___" stem — it collides with your own TradeSource venture. Pick the final name only after TESS clearance.

---

## DATA / CONTENT YOU MUST PROVIDE
- **Import your real contacts.** CONFIRMED on disk: the `contacts` table in `firstback.db` is EMPTY (0 rows), and `contacts_consent` is empty too. The Referrer Roster view will render its empty state until you import trade partners + past customers. Confirm or import before expecting populated data.
- **Your phone number** for the attorney brief (placeholder in the draft).
- **Legal entity name** for the email footer physical address block (CAN-SPAM requirement) and the attorney brief (placeholder).
- **Physical mailing address** for the CAN-SPAM email footer (your LLC or business address; required on every outgoing email).
- **WorkVouch sending domain/subdomain** — decide before Week-2 email setup (e.g., `mail.workvouch.com`). You need a domain registered for WorkVouch to authenticate SPF/DKIM/DMARC.

---

## DECISION YOU MUST MAKE BEFORE WEEK-2 DAY 4
- **Are Kickback contractors required to also be FirstBack subscribers?** With email-first v1, this is less load-bearing than with SMS (no Twilio number needed for homeowner comms). However, you still need a `businesses` row for each Kickback contractor in the new `kickback.db`. State the assumption in the Kickback README. If non-FirstBack contractors are allowed (likely for v1 concierge), plan to create a `businesses` row at Kickback onboarding time.

---

## QUICK STATUS TABLE

| Item | Who | Status | Lead time |
|---|---|---|---|
| Text 5 partners (Gate 1) | Jonathan | Not started — assets ready | hours–days |
| Brief attorney (Gate 2) | Jonathan | Not started — brief ready | ~1 week |
| Pick email provider (Resend/Postmark) | Jonathan | Not started | ~30 min (Week-2 prep) |
| Set up sending domain + SPF/DKIM/DMARC | Jonathan | Not started | ~30 min setup + up to 24h DNS |
| CAN-SPAM physical address for footer | Jonathan | Not started | ~5 min |
| Stripe product | Jonathan | Not created | ~10 min (Week 3) |
| Live TESS name clearance | Jonathan + TM atty | Directional only | with attorney |
| Import real contacts | Jonathan | CONFIRMED empty (0 rows) | your time |
| FirstBack-subscriber assumption | Jonathan | Undecided | before Day 4 |
| A2P 10DLC registration | Jonathan | CONFIRMED `unregistered` — NOT a v1 blocker | 4–6 weeks (future/optional SMS) |
| Twilio creds live | Jonathan | Commented out (`.env` 30–32) — not needed v1 | after A2P (future) |
