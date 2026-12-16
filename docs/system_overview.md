# System Overview — Silverline Procurement & Demand Funnel

- **For:** Blake / Continental Silverline Products, LLC
- **Last updated:** 2026-06-28
- **What this is:** the living architecture doc — how the whole system works end to end, what each
  component does, and where the human sits in the loop. Start here to understand the system; the deep
  strategy/rationale is in [`research/strategic_review_2026-06-28.md`](research/strategic_review_2026-06-28.md).

## 1. Mission (one line)
Be a **funnel** that surfaces the **best** and **all** institutional-mattress opportunities — **public**
(government bids) and **private** (pre-RFP construction demand) — ranked by what we can actually **win**,
and never silently miss one.

It runs as **two parallel lanes** feeding one ranked, human-gated output:

```
                     ┌─ PROCUREMENT lane (public bids: "who's buying now") ─┐
 SOURCES ─ INGEST ──┤                                                       ├─ RANK ─ SURFACE ─ ACT
                     └─ DEMAND lane (private pre-RFP: "who'll buy soon") ────┘
```

## 2. End-to-end flow
**Sources → Ingest → Classify → Route → Rank → Surface → Act** — automated on a schedule (GitHub
Actions), with humans gating the two decisions that matter: what enters the active bid pipeline, and who
gets outreach.

### Stage 1 — Sources
Three mechanical intake shapes (everything must arrive as one of these):
- **RSS/Atom** — `configs/feeds.json` (government Bonfire tenants; **demand feeds** added here with `kind:"demand"`).
- **JSON API** — SAM.gov contract opportunities.
- **Email (IMAP)** — portal alert emails (IonWave/BidNet/BuyBoard/ESBD/co-ops) forwarded to the
  `silverlinesleep.com` inbox, since those portals have no public feed/API.

Registry of what we're registered to: [`active_registrations.md`](active_registrations.md) and
`sources/procurement_sources.json`.

### Stage 2 — Ingest (the adapters)
| Tool | Source |
|---|---|
| `tools/ingest_rss.py` | RSS/Atom feeds; routes each by `kind` (procurement vs demand) |
| `tools/ingest_sam.py` | SAM.gov (title + NAICS 337910 + PSC 7210/7105 sweeps, deduped) |
| `tools/ingest_email.py` | IMAP mailbox; unwraps forwarded portal alerts |
| `tools/ingest_portal_csv.py` (+ `portal_csv_mapping.py`) | manual portal-export paste fallback |
| `tools/ingest_permits.py` | municipal permit open data (Austin pilot, Socrata); demand lane only |

All adapters dedupe against prior rows **including archives**, so dead leads don't re-enter each sweep.

### Stage 3 — Classify (two brains)
- **`tools/relevance.py`** (`classify`) — the **procurement** brain. Decides if text is a real
  mattress/bedding *solicitation*: STRONG/WEAK include terms, procurement cues (RFP/IFB/solicitation),
  exclude tiers (air/concrete mattress → hard reject; aviation/disposal → demote). Returns
  **ACCEPT / REVIEW / REJECT** + confidence 0–100 + detected states. **This is the single source of
  product-fit; do not retune it casually — everything downstream consumes its confidence.**
- **`tools/demand_signal.py`** (`classify_demand`) — the **demand** brain. Scores construction/opening
  language the procurement brain rejects by design: facility (hotel / senior-living / student-housing /
  healthcare / correctional / shelter) × project stage (breaks ground / PIP / opening) × bed-count, and
  derives an **estimated buy-window** (when FF&E/mattresses get ordered). Returns ACCEPT/REVIEW/REJECT +
  segment + scale + buy-window.

### Stage 4 — Route (where things land)
| Verdict | Procurement lane → | Demand lane → |
|---|---|---|
| ACCEPT | candidate for `bids/active/_pipeline.csv` (**human-gated**) | `leads/demand/_demand_radar.csv` |
| REVIEW | `leads/review/_lead_radar.csv` (watch list) | `leads/demand/_demand_radar.csv` |
| REJECT | dropped → `logs/rejects/` (audit trail) | dropped → reject log |

> **Hard rule:** nothing enters `bids/active/_pipeline.csv` automatically. A confirmed product-fit bid is
> promoted by a human (`tools/lead_radar.py promote`, then `tools/promote_draft.py` for draft→active).
> The active pipeline stays clean and real.

### Stage 5 — Rank (the Win Engine)
- **`tools/win_score.py`** — `win_score = product_fit × value_tier × win_probability × strategic_fit`
  (0–100). `product_fit` = relevance confidence; weights **value** (bed-count/$), **win-probability**
  (in-region, incumbent, structural blockers), **strategic fit** (home region, correctional/dorm,
  recurring). Brand-restricted (Norix/Purple), blocked-federal (SAM not Active), past-due, and
  out-of-region items **sink toward 0**; in-region mattress/correctional and recurring co-op vehicles
  **rise**. It's the SORT key for lists/digest/email.
- **`tools/readiness.py`** + `configs/capabilities.json` — maps each opportunity's *requirements*
  (SAM Active? 16 CFR 1633 / TB 117? brand authorization? GPO eligibility? bonding?) against our
  *capabilities*, writes the gate columns (`gate_status`/`procurement_risk`/`compliance_blocker`), and
  produces a **"fix-this-to-unlock-the-most-pipeline" backlog** (SAM is #1 — it gates all three recurring
  federal channels: VA/VHA, BOP, Army/DoD barracks).

### Stage 6 — Surface (how it reaches you)
- **`tools/notify_push.py`** — the email digest, sorted by **win_score**, with three clearly-separated
  sections: **Active bid fits**, **Lead Radar**, **Demand Radar (upcoming buy-windows)**.
- **`tools/dashboard.py`** — at-a-glance state (top opportunities by win_score, counts, risks).
- **`.github/workflows/procurement_digest.yml`** — the scheduled digest that also runs the **re-bid prep
  calendar** (`lead_radar.py calendar`) and the **readiness backlog**.

### Stage 7 — Act (the human + helpers)
- **Bids:** `tools/draft_bid_response.py`, `tools/generate_procurement_packet.py`; `tools/validate_vendor_profile.py`
  checks the legal identity/profile is correct before submitting.
- **Re-bid positioning:** `lead_radar.py calendar --emit` → dated **prep windows** (expiry − lead-time)
  with a 5-step checklist; push to Google Calendar (operator/assistant MCP step).
- **Private demand:** `tools/demand_radar.py outreach <id>` → marks a signal for sales contact.

## 3. Data stores (the system's memory)
| File | Lane | Meaning |
|---|---|---|
| `bids/active/_pipeline.csv` | procurement | **Confirmed, biddable** product-fit bids (human-promoted only); carries `win_score` + gate columns |
| `bids/archive/_pipeline_archive.csv` | procurement | No-bid decisions + history |
| `leads/review/_lead_radar.csv` | procurement | Watch list — broad/co-op/recurring signals, 2027–2031 re-bid windows, buyer contacts |
| `leads/demand/_demand_radar.csv` | demand | Pre-RFP private signals, keyed by estimated buy-window, with an `outreach` lifecycle |
| `logs/rejects/` | both | Audit trail of rejected items — so misses are visible, not just hits |
| `configs/feeds.json` | both | Feed list (`kind` flag selects the lane) |
| `configs/capabilities.json` | win | Eligibility matrix (SAM / certs / brands / GPO) |

## 4. Reliability layer ("no news = genuinely no opportunities")
- **RSS feed failures exit non-zero** → the `if: failure()` alert fires (a dead feed used to pass green
  with zero rows — that's how the ~90-fit Bernalillo RFB was missed).
- **Reject logs** (`logs/rejects/`) make misclassifications reviewable.
- **SAM 429 throttle** is distinct from "empty week" (retry + `SAM THROTTLED` marker).
- **`tools/email_watchdog.py`** — alerts if the email channel goes silent (broken-forward detection).
- **`tools/workflow_check.py`** — CI gate: data integrity (future dates, posted>due, score ranges) **and**
  governance (ERROR if a row is biddable while a compliance blocker is open).
- **`tools/pii_lint.py`** + the machine-path leak check — keep PII/secrets out of the repo.

## 5. Automation (GitHub Actions, on cron)
| Workflow | Role |
|---|---|
| `daily_email_ingest.yml` | daily IMAP pull → triage PR (no email; rows surface in the digest) |
| `weekly_rss_ingest.yml` / `weekly_sam_ingest.yml` | RSS + SAM sweeps |
| `weekly_email_ingest.yml` | Graph fallback path for the email channel |
| `procurement_digest.yml` | **the one report.** Assemble the digest (failed runs + pipe health + new rows since last digest + bids + leads + demand + calendar + readiness) and email it over SMTP to the `DIGEST_EMAIL_TO` secret (beford@silverlinesleep.com). Chained to the RSS ingest via `workflow_run`, one fallback cron, and a send-once guard (keys off the "Send digest email" step having succeeded since 00:00 UTC of the latest Mon/Thu, so one digest per slot). Nothing is posted to a GitHub issue. The old standalone `email_watchdog.yml` is folded in as the "Email-alert pipe health" section |
| `ci.yml` | tests + leak/PII checks + `workflow_check` |
| `cleanup_auto_branches.yml` | hygiene |

Ingest runs that find something open a **PR** (human-reviewed) rather than writing straight to `main`.

## 6. Where the human sits in the loop (assistive, not autonomous)
Two gates stay with the operator:
1. **Promotion to the active bid pipeline** — confirm a real product-fit bid (`lead_radar.py promote`).
2. **Outreach on private demand** — choose which Demand Radar signals get a sales call
   (`demand_radar.py outreach`).
Everything upstream (find → classify → rank → position → alert) is automated.

## 7. Live vs. needs setup
- **Live now:** public procurement lane (RSS + SAM + email), relevance classification, Lead Radar,
  win-ranking, readiness, digest, reliability alerts.
- **Demand Radar — Google Alerts feeds OFF since 2026-10-30.** The two-cycle stop line (set 2026-10-23) fired
  with 0 keepers, so the 7 `kind:"demand"` entries were removed from `feeds.json`; the Austin permit adapter
  (next bullet) is now the only demand source. History of the pilot, kept for context: the engine + routing + surfacing are merged **and
  7 Texas-first Google Alerts RSS feeds are wired into `feeds.json` with `kind:"demand"`** (Pilot A hotel
  PIP/re-flag ×5 + Pilot B independent hospitality ×2; PR #96, merged 2026-06-30). The Mon/Thu ingest now
  reads them. **Current state: 0 demand rows captured** — feeds start empty and fill as Google finds
  matches. **Next milestone:** the first ingest PR with real demand rows → **triage each by hand**
  (route-to-market is manual in `next_action`/`notes`; see [`demand_radar_feed_setup.md`](demand_radar_feed_setup.md)
  §2). No schema/tooling changes until ~20–50 real rows justify them. Pilot C (shelter/workforce) + geo
  expansion are parked until A/B prove signal. The end-to-end plan is in
  [`demand_radar_next_steps.md`](demand_radar_next_steps.md).
- **Municipal permit open-data adapter: BUILT 2026-09-11 (Austin pilot).** The Google Alerts tripwire
  fired (the 2026-09-10 ingest produced 5 demand rows, all noise), so `tools/ingest_permits.py` now runs in
  the same Mon/Thu workflow: it pulls City of Austin issued commercial building permits whose description
  names a hotel / dorm / student-housing / senior-living / shelter-type project, groups one project's
  trade permits into one signal, classifies it with `demand_signal.py`, and appends to the Demand Radar
  with `signal_source` "Permits: City of Austin". **Decision rule:** run two ingest cycles, count the rows
  that survive human triage, then decide whether to add San Antonio (CKAN CSV; Houston's portal only has
  monthly summaries and is unverified).
- **Optional next builds:** construction-data email alerts (paid), incumbent/award-intel capture, buyer CRM.

## 8. Mental model
**Two lanes, one ranked funnel, two human gates.** The public lane = *who's buying now*; the demand lane
= *who'll buy soon*; the Win Engine = *which can I win*; readiness = *what's blocking me*; the reliability
layer = *if it's quiet, it's genuinely quiet*.

---

### Tool index (quick reference)
- **Ingest:** `ingest_rss.py` · `ingest_sam.py` · `ingest_email.py` · `ingest_portal_csv.py` (+`portal_csv_mapping.py`) · `ingest_permits.py`
- **Classify:** `relevance.py` (procurement) · `demand_signal.py` (demand)
- **Stores/CLIs:** `pipeline.py` (bids) · `lead_radar.py` (watch + calendar) · `demand_radar.py` (private)
- **Rank/eligibility:** `win_score.py` · `readiness.py`
- **Surface:** `notify_push.py` · `dashboard.py`
- **Act:** `draft_bid_response.py` · `generate_procurement_packet.py` · `promote_draft.py` · `validate_vendor_profile.py`
- **Reliability/governance:** `workflow_check.py` · `email_watchdog.py` · `pii_lint.py` · `source_review.py`

### Scope note
Living doc — update it when components change. PII (EIN, taxpayer #, banking, street address) stays out of
version control; the SAM UEI is public.

## Notification policy (2026-09-08)

One email, one mailbox, every few days:

- The **only** scheduled email is the Mon/Thu `procurement_digest.yml` send to
  `DIGEST_EMAIL_TO` (beford@silverlinesleep.com). Ingest workflows never email.
- Failures are listed at the top of the digest ("Failed automation runs since
  the last digest") and recorded on a GitHub issue with no assignee/@mention.
  The single exception: if the digest itself fails, it emails a short failure
  note to the same mailbox, because there is no digest to carry it.
- No GitHub issue is a mail channel. The pre-09-08 design posted digests as
  comments on tracking issue #43 and, after that issue was closed, created a
  new assigned issue per run - three GitHub notification emails per run to the
  Gmail account, four runs per digest day. Do not reintroduce issue comments,
  assignees, or `cc @beford782` mentions in automation.
- Dead-man's switch: `HEALTHCHECK_URL` is set (2026-09-08) to a healthchecks.io
  check "Silverline procurement digest (Mon/Thu)", cron `0 13 * * 1,4` UTC with a
  12-hour grace. The digest pings it only after the email is sent, so a missed
  or failed Mon/Thu send raises a healthchecks alert without depending on
  GitHub's scheduler or on GitHub notification mail.
- Mon/Thu kickoff (2026-12-14): GitHub's cron had drifted to 14-19 hours
  late, so the Dec 3/7/10 digests went out after midnight and tripped the
  healthcheck. The chain is now started by an outside timer (cron-job.org,
  Mon+Thu 13:00 UTC) that calls the `workflow_dispatch` API for
  `weekly_sam_ingest.yml` with `kickoff=true`, using a fine-grained token
  limited to this repo with Actions read/write only. The run is titled
  "[kickoff]"; the RSS ingest chains off it via `workflow_run`, and the digest
  chains off RSS as before. GitHub's own crons stay as a backup and become
  no-ops through the once-per-slot guards (each counts runs since 00:00 UTC of
  the latest Mon/Thu). If the digest is late again, first check
  the cron-job.org job history and whether that token has expired.
- `NOTIFY_EMAIL_TO` is no longer read by any workflow (the tools keep it only
  as a CLI fallback); it can be deleted from the repo secrets.
