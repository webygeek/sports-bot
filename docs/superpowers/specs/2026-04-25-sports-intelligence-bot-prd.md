# Sports Intelligence Bot — PRD v2

**Status:** Draft for review
**Date:** 2026-04-25
**Supersedes:** `sports_intelligence_bot_prd.docx` (v1)
**Companion doc:** [`PRODUCT-BRIEF.md`](../../../PRODUCT-BRIEF.md) (go/no-go analysis)

---

## 1. Overview

An AI-powered sports intelligence bot on Telegram that delivers pre-match predictions, daily tipster picks, and fantasy team suggestions for cricket and football. The product turns data (fixtures, form, H2H, venue, lineups, toss, weather) into decision-ready output — picks + reasoning + calibrated confidence — at a cost-flat scale.

Two front-door narratives, one backend: **India-anchored cricket analysis/fantasy** and **global-anchored football analysis/tipster**.

**The thesis:** existing fantasy/tipster tools either give picks without reasoning (Dream11Guru, tipster Telegram channels) or publish stats without decisions (ESPNcricinfo, Cricbuzz). An LLM-backed pipeline that explains *why* a pick works, with a public hit-rate scorecard, can win the slice of users who want to understand their decisions, not just follow them.

---

## 2. Target users (ICP)

**Wedge audience:** sports fans and bettors who already consume fantasy/prediction content and want sharper, explained picks — not casual fans looking for general news.

| Segment | Geo | Entry point | Monetization shape |
|---|---|---|---|
| **Fantasy grinder** | India-heavy | Cricket | Pays for edge, brutal on accuracy |
| **Global tipster follower** | UK / EU / AU / NZ / regulated US | Football | Pays for sharp picks + CLV evidence |
| **Analytics-curious fan** | Global | Either sport | Free-tier consumer; conversion is secondary |

**Explicitly not v1 targets:** first-time fantasy users who need education, pure content readers with zero willingness to pay, day traders of in-play markets.

**Geo detection:** self-reported at onboarding via Telegram keyboard reply; stored on `users.geo`. Drives currency, framing language, and ToS surface. A user who self-selects "UK" to unlock bettor framing is legally responsible for that declaration.

---

## 3. Positioning & legal posture

| Dimension | Cricket (all geos) | Football (India + unregulated) | Football (UK / EU / AU / NZ / regulated) |
|---|---|---|---|
| **Primary framing** | Analysis + fantasy | Match analysis + predictions | Tipster: value bets, odds, CLV |
| **Language** | "predicted outcome," "confidence," "recommended XI" | Same as cricket | "bet," "edge," "value," "CLV," "units" |
| **Compliance surface** | Dream11 adjacency — not a bookmaker, not a broker | Analysis only | Tipster service; no bet placement, no affiliate of illegal books |
| **Disclaimer** | "For informational purposes. Not gambling advice." | Same | "18+. For entertainment. Gamble responsibly." + national helpline |

**Permanently out of scope:** taking bets, placing bets, holding user funds, operating as an exchange, affiliate promotion of unlicensed books, serving bettor framing to users self-reporting from non-regulated geos.

**Legal-review trigger** before public launch: a qualified Indian legal opinion on the tipster/analysis positioning, plus a UK GC advisor review of the tipster SKU.

---

## 4. Scope (v1)

**In scope:**
- Telegram bot (aiogram)
- Cricket: India launch, international + domestic (IPL primary)
- Football: global launch post-v1 (Weeks 7–10), EPL + top 5 European leagues + UCL
- Pre-match analysis with prediction + calibrated confidence + reasoning
- Daily tipster/picks feed
- Fantasy XI with captain/VC (Dream11, cricket only)
- On-demand `/analyze`, `/why`, `/alternatives` (paid, rate-limited)
- Free tier (Match of the Day + hit-rate scorecard) with 7-day Pro trial
- Per-sport subscriptions + bundle, dual-currency (INR / USD)
- Razorpay (INR) + Stripe (USD) billing
- Running hit-rate publication (weekly, per sport)

**Explicitly NOT in v1 (anti-goals):**

| Item | Status | Reason |
|---|---|---|
| Live in-match predictions/commentary | Deferred → Phase 2 | 10× API cost, real-time infra, weaker accuracy in-play |
| Web dashboard | Deferred → Phase 2 | Telegram is the wedge channel |
| Native mobile app | **Permanent** | Telegram is the app; web goes PWA if needed |
| Sports beyond cricket + football | Deferred → Phase 3 | Each sport = new data provider + prompts + domain |
| Multi-platform fantasy (MPL / My11Circle / 11Wickets) | Deferred → Phase 3 | Dream11 is 80%+ of Indian market; each platform = different rules |
| In-bot bet placement | **Permanent** | Requires gambling operator licensing |
| Voice / video / image generation | Deferred → unlikely | Player/team IP minefield; marginal value |
| Community / chat / social features | Deferred → unlikely | Moderation cost; focus drift |

---

## 5. Features

### 5.1 Free tier (permanent)

- **Match of the Day per sport** — one curated match daily, full analysis: prediction, confidence %, 2–3 sentence reasoning. Posted at fixed times:
  - Cricket: 10:00 IST
  - Football: 18:00 UTC
- **Hit-rate scorecard** — published weekly per sport, running 30d rolling hit rate.
- **Headline-only tease** on non-MotD matches — prediction + confidence, reasoning paywalled.
- **7-day Pro trial on first signup**, no card required. Day-6 nudge with conversion CTA.

### 5.2 Pro tier

| Feature | Cricket | Football | Notes |
|---|---|---|---|
| All matches, full analysis | ✅ | ✅ | Cached, pre-generated T-2h |
| `/picks` — daily tipster feed | ✅ | ✅ | 2–5 highest-conviction picks/day |
| `/xi <match>` — fantasy XI | ✅ | — | Dream11 rules; captain + VC |
| `/analyze <match>` | ✅ | ✅ | Per-request LLM, rate-limited |
| `/why <topic>` | ✅ | ✅ | Per-request LLM, rate-limited |
| `/alternatives <match>` | ✅ | ✅ | Contrarian picks with rationale |
| Alerts | ✅ | ✅ | Injury, lineup, toss (cricket) |
| CLV tracking on picks | — | UK/EU/AU/NZ only | Published on weekly scorecard for bettor SKU |

### 5.3 Command surface

| Command | Tier | Cost shape | Rate limit |
|---|---|---|---|
| `/start` | free | flat | — |
| `/today` | free (MotD) / Pro (all) | cached read | — |
| `/match <id>` | free (headline) / Pro (full) | cached read | — |
| `/picks` | Pro | cached read | — |
| `/xi <match>` | Pro (cricket) | cached read | — |
| `/analyze <match>` | Pro | per-request LLM | 10/user/day |
| `/why <topic>` | Pro | per-request LLM | counted in the 10/day |
| `/alternatives <match>` | Pro | cached read | — |
| `/stats` | free | DB query | — |
| `/subscribe` | — | Stripe/Razorpay link | — |
| `/settings` | — | profile edit | — |

---

## 6. Monetization

**Per-sport pricing with bundle.** Each sport is an independent SKU; bundle combines both at a discount. New sports ship as new SKUs without repricing existing ones.

| SKU | INR (Razorpay) | USD (Stripe) |
|---|---|---|
| Cricket Pro | ₹299 / month | $9 / month |
| Football Pro | ₹399 / month | $14 / month |
| Both-sport bundle | ₹499 / month | $19 / month |
| Annual | 10× monthly (2 months free) | 10× monthly (2 months free) |

**Billing rail selection:**
- User geo = India → Razorpay, INR
- Else → Stripe, USD
- Self-reported geo at onboarding is authoritative.

**Bundle behavior:** not a lock. User on Cricket can upgrade to Bundle mid-period; we credit the unused Cricket portion toward the Bundle. Prevents "commit to both upfront or pay full later" friction.

**Trial:** 7 days full Pro on first signup. Day-6 nudge references the user's sport's current hit rate as social proof.

---

## 7. Architecture (Approach 2+)

**Design principles:**
- **Cost-flat:** one LLM generation per match per day, cached in Postgres. User scale does not drive LLM spend.
- **Labeled data from day 1:** every prediction stored with input snapshot → training dataset for Phase 2 numeric model.
- **Framing is a formatting concern, not a prompt concern:** one prediction renders differently per geo + sport via templates.
- **Failure isolation:** ingestor down ≠ bot down.

### 7.1 Components

| Component | Tech | Responsibility |
|---|---|---|
| Bot Gateway | Python + aiogram | Parse commands, entitlement check, framing selection, read cached predictions |
| Data Ingestor | FastAPI + APScheduler | Scheduled polling of CricAPI + API-Football; writes to `raw_data` |
| Prediction Worker | Python worker | T-2h: prompt build, LLM call, parse, calibrate, persist |
| LLM Router | OpenAI SDK + Anthropic SDK | Routes to GPT-4o-mini (cached path) or Claude Sonnet (per-request path); ensemble flag |
| Result Reconciler | Python worker | Post-match: fetch result, join with prediction, write to `reconciliations` |
| Calibration Layer | Python stats job (nightly) | Recompute per-bucket hit rate, update `calibration_factors` |
| Billing Webhook Receiver | FastAPI endpoints | Stripe + Razorpay; signature verify + idempotency via Redis |
| Postgres | — | Source of truth for all persistent state |
| Redis | — | Rate limiting, session state, hot prediction cache (<5min TTL), webhook idempotency |

### 7.2 Data model (core tables)

```
users               (id, telegram_id, geo, sport_prefs, trial_ends_at, created_at)
subscriptions       (user_id, sku, rail, period_start, period_end, status)
matches             (id, sport, league, start_time, home, away, venue, status)
raw_data            (match_id, kind, payload_jsonb, fetched_at)
predictions         (id, match_id, sport, model, input_snapshot_jsonb, prediction_jsonb,
                     raw_confidence, published_confidence, status, generated_at, updated_at)
reconciliations     (prediction_id, actual_result, hit_bool, computed_at)
calibration_factors (sport, bucket, factor, sample_size, updated_at)
hit_rate_weekly     (sport, week, predictions_count, hit_count, rate)
llm_costs           (id, user_id_nullable, command, model, tokens_in, tokens_out, cost_usd, ts)
webhook_events      (event_id, provider, payload_jsonb, processed_at)   -- idempotency
```

### 7.3 Tech stack summary

- Python 3.12 + FastAPI + aiogram + SQLAlchemy 2.x + APScheduler
- PostgreSQL 16 (managed — Neon or RDS)
- Redis 7 (managed — Upstash or ElastiCache)
- OpenAI SDK (GPT-4o-mini primary for cached path) + Anthropic SDK (Claude Sonnet for per-request path)
- Razorpay + Stripe SDKs
- Sentry for errors, simple cost dashboard from `llm_costs` table
- Docker + Docker Compose locally; deploy target TBD (Railway / Fly.io / Render — decision deferred to plan)

---

## 8. Data flow

### 8.1 Pre-match pipeline (the main path)

```
T-24h   Ingestor polls fixtures for next 24h           → matches
T-6h    Ingestor polls form, H2H, venue, weather       → raw_data
T-2h    Prediction Worker:
          reads raw_data → builds prompt → LLM call →
          parses → applies calibration_factor →
          writes predictions (status=ready)
T-30m   Ingestor final poll (toss, confirmed XI)
        If material change: Prediction Worker regenerates (status=updated)
T+0     Match starts. Bot serves predictions as-is.
T+end   Reconciler fetches actual result → writes reconciliations
Nightly Calibration Layer recomputes calibration_factors per bucket
Weekly  Hit-rate scorecard published to free-tier users
```

### 8.2 User read path

```
User → Bot Gateway → load user + subscription
                   → query predictions (sport, date, tier filter)
                   → apply framing (geo + sport → template)
                   → reply
```

### 8.3 Per-request LLM path

```
User: /analyze <match-id>
  → entitlement check (Pro + rate limit)
  → load raw_data + existing prediction context
  → LLM Router → Claude Sonnet
  → log llm_costs row
  → stream reply
```

### 8.4 Subscription path

```
User: /subscribe <sku>
  → detect geo → pick rail
  → create Checkout Session with metadata
  → reply with payment link
  ⇣
  Webhook → verify signature → Redis SET NX (idempotency) →
    upsert subscriptions → notify user
```

### 8.5 Trial path

```
/start (first time)       → users row + trial_ends_at = now + 7d
                          → Pro entitlement until trial_ends_at
Day 6 (scheduled job)     → nudge with hit-rate proof + CTA
Day 7+1                   → downgrade to free tier (MotD only)
```

### 8.6 Timing gates

| Gate | Purpose |
|---|---|
| **T-2h initial generation** | Enough lead time for users; late enough for most lineup info |
| **T-30m regeneration** | Captures toss + confirmed XI — largest single accuracy lever |
| **Nightly calibration** | Keeps published confidence honest as model drifts |
| **Weekly hit-rate publish** | Free-tier trust builder |

---

## 9. Data providers

| Provider | Sport | Tier needed | Purpose |
|---|---|---|---|
| CricAPI | Cricket | Paid (hobby tier rate-limited; production plan required before launch) | Fixtures, lineups, H2H, venue, scores, toss |
| API-Football | Football | Paid (Pro plan) | Fixtures, lineups, H2H, form, injury, odds |
| (optional) OpenWeather | Both | Free / paid | Venue weather for prediction prompt |
| (optional) Scraped pitch reports | Cricket | — | Supplement CricAPI's thin venue data (manual curation acceptable for MVP) |

**Rate-limit model:** predictions are pre-generated per match, not per user. At 10 cricket matches + 40 football matches per week = ~50 prediction generations/week, well within paid tiers of both providers. On-demand `/analyze` calls read from already-cached `raw_data`, no additional provider calls.

---

## 10. Quality, calibration, and the Phase 2 numeric model path

**MVP accuracy levers (no ML required):**
1. Fresh data (T-30m regeneration)
2. Rich prompt features (venue-specific stats, last-5 at ground, weather, H2H)
3. **Calibration layer**: after 100 predictions per sport, adjust published confidence so quoted % matches actual hit rate per bucket.
4. (Optional) Dual-LLM ensemble: GPT-4o-mini + Claude Sonnet; consensus = publish, disagreement = low conviction tag.

**Published accuracy target:** ≥55% hit rate per sport, rolling 30d. Internal stretch target 60% (not published).

**Phase 2 numeric model trigger (concrete, not aspirational):**
- Labeled dataset ≥ 500 predictions per sport (expected ~Week 16–20)
- Train logistic regression or XGBoost on venue / form / H2H / rest-days features
- Run 2-week shadow test: numeric model + LLM predict in parallel, no user impact
- Promote if numeric model hit rate ≥ LLM + 3 points on holdout
- On promotion: numeric model produces confidence, LLM writes the reasoning

---

## 11. Reliability, observability, testing

### 11.1 Failure handling

| Failure | Behavior |
|---|---|
| Data provider down / rate-limited | Exponential backoff; serve last-known with "data >6h old" warning; ops alert after 2 consecutive misses |
| LLM API timeout (>30s) | Fallback to secondary provider; if both fail, `status=failed`, hide match or show "pending" |
| LLM malformed output | Structured outputs + schema validation; retry once with stricter prompt, else `status=failed` |
| Duplicate webhook | Redis SET NX on `event_id` (24h TTL); duplicates dropped silently |
| User rate limit hit | Soft cap: 10 `/analyze` + `/why` per Pro user per day; overage message resets 00:00 UTC |
| Data gap (e.g., no H2H) | Prompt gets `data_gaps=[…]`, LLM told to publish lower confidence and flag gap in reasoning |

### 11.2 Observability (from day 1)

- Every prediction logs: `input_snapshot`, `prompt_hash`, `model`, `tokens_in/out`, `cost_usd`, `latency_ms`
- Daily cost dashboard per sport (per-query and per-worker)
- Hit-rate rolling dashboards (7d / 30d per sport per confidence bucket)
- Sentry for uncaught exceptions

### 11.3 Testing strategy

| Layer | Scope |
|---|---|
| Unit | Framing layer, calibration math, entitlement logic, webhook signature verify |
| Integration | Ingestor ↔ Postgres; Worker ↔ LLM (mocked); Reconciler joins |
| Contract | CricAPI + API-Football response schemas; detect breaking changes early |
| Backtest harness | Replay ≥100 historical matches per sport → measure hit rate on holdout |
| Launch gate | MVP launches only after backtest ≥55% hit rate per sport |
| Staged rollout | 20% of `/today` traffic on new prompt template for 1 week pre-cut-over |
| E2E smoke | Nightly: bot receives test commands, verifies response shape |

---

## 12. Success metrics & kill thresholds

| Milestone | Signups | Paying | MRR | Action if missed |
|---|---|---|---|---|
| Week 6 | 100 | 10 | ₹5K | Re-examine distribution |
| Week 12 | 400 | 40 | ₹15K | Pivot messaging or ICP |
| Week 20 | 1,000 | 100 | ₹40K | **Kill / pivot decision** |

**Quality kill threshold:** 4 consecutive weeks below 55% published hit rate → halt new signups, audit model / prompts / data pipeline before resuming.

**Distribution plan (pre-launch requirement):**
- 2 fantasy Telegram channel partnerships (50K+ combined)
- 1 cricket/fantasy YouTuber collab
- 1 Reddit community post at launch (r/Dream11, r/CricketShitpost, r/fantasyfootball)

If distribution isn't locked before launch, Week-6 milestone is unreachable and expectations should reset to Week-12.

---

## 13. Roadmap

**Resourcing assumption:** timelines below assume **1 full-time senior Python developer** (or equivalent: founder + contractor). If built solo nights/weekends, multiply all timelines by ~2× (MVP becomes Weeks 1–12, Week-20 kill point becomes Week-40). The resourcing model must be named before the implementation plan is committed.

| Phase | Timeline (FT) | Scope |
|---|---|---|
| **v1 MVP** | Weeks 1–6 | Cricket India. Telegram, pre-match + daily picks + fantasy XI, trial, billing, free MotD, calibration |
| **v1.1** | Weeks 7–10 | Football global. Hard tipster framing for regulated geos, CLV tracking, Stripe USD SKU |
| **v2** | Weeks 11–20 | PWA web dashboard: public hit-rate page, subscription management, shareable pick pages (SEO / affiliate). Begin numeric model training once 500 labeled predictions/sport |
| **v2.1** | Weeks 20–28 | Numeric model shadow-mode → promote if +3 pts. Live in-match predictions. Alert-rich push upgrades |
| **Phase 3** | Month 7+ | New sport (tennis or F1 — data-cheap), multi-platform fantasy (MPL / My11Circle), premium tier |

---

## 14. Open questions & deferred decisions

| # | Question | Decide by |
|---|---|---|
| 1 | Deploy target (Railway / Fly.io / Render / self-host on Hetzner) | Implementation plan |
| 2 | Dual-LLM ensemble enabled at MVP or after calibration only? | Pre-launch, after cost modeling |
| 3 | Alert opt-in UX (per-alert toggle vs. global) | During bot design iteration |
| 4 | Annual plan discount structure (10×, 10.5×, 11×) | Week 4, after early adopter interviews |
| 5 | Legal counsel engagements (India + UK) — which firms, what scope | Before public launch |
| 6 | Pitch-report supplementation strategy (scraping vs. manual vs. paid provider) | Pre-launch if CricAPI venue data proves thin |
| 7 | Referral program design | Post-launch (Week 8+) |

---

## 15. Glossary

- **CLV (Closing Line Value)** — the difference between the odds you took and the final pre-kickoff odds. Positive CLV = you got a better price than the market closed at; over time, the strongest predictor of long-term betting profitability.
- **MotD (Match of the Day)** — daily curated free-tier match; one per sport.
- **Hit rate** — share of published predictions that resolved correctly (2-way for cricket winner / football 1X2).
- **Calibration** — statistical adjustment that aligns quoted confidence with actual hit rate per bucket (e.g., all 70%-confidence predictions historically hit at 70%).
- **Approach 2+** — the architecture pattern: pre-generated cached predictions (Approach 2) + calibration layer + labeled-data capture for future numeric model (Approach 3 ramp).
- **Dream11 grinder** — high-volume fantasy player entering 20+ contests per match across platforms.

---

## 16. Change log

| Date | Version | Change |
|---|---|---|
| 2026-04-25 | v2 draft | Rewritten from v1 `.docx`. Closed 10 gaps identified in `PRODUCT-BRIEF.md`: ICP wedge, geo/legal posture, sport scoping, MVP feature set, per-sport pricing, success thresholds with kill dates, published hit-rate posture, anti-goals, architecture (Approach 2+), data provider rate modeling. |
