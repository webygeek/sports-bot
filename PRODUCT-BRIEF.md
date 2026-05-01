# Sports Intelligence Bot — Product Brief

**Source:** `sports_intelligence_bot_prd.docx` (10-section high-level PRD)
**Verdict:** ⚠️ **Not ready for implementation.** Build a 2-week thesis test first.

---

## 1. Who is this for?

**PRD says:** "Fantasy sports players (Dream11 users). Secondary: sports enthusiasts and bettors."

**Too vague.** "Dream11 users" = 200M+ people across very different segments. Pick one:

- **Casual weekend player** — enters 1–3 contests/week, ₹49 entry, wants "tell me who to pick" in 30 seconds. Low willingness to pay.
- **Grinder** — enters 20+ contests/match across multiple platforms, already uses Fantasy Handle / Dream11Guru / Excel sheets. High willingness to pay, but brutal on accuracy.
- **New user** — doesn't understand credits/captain logic. Needs onboarding, not predictions.

**Ship-blocker:** until you pick one, every feature decision is a coin flip. **Recommend: grinder.** That's where money is and where current tools are weakest for *explanations* (they give picks, not reasoning).

Also: "bettors" as secondary audience is a **legal landmine** — do not list in public-facing materials. Real-money sports betting is illegal in most Indian states.

---

## 2. What's the pain?

**PRD says:** "Decision-focused insights with explanations, not just stats."

**Not quantified.** Before writing code, answer:

- How long does the target user currently spend picking a team? (Grinders: 20–60 min/match across tools.)
- What do they use today? Dream11Guru, FantasyKhiladi, 11Wickets prediction tools, YouTube previews, Telegram tipster channels, Excel.
- What specifically fails? Likely: conflicting advice, no reasoning, late updates on injuries/toss, no captain logic.

**Action:** Interview 10 grinders this week. If pain < 6/10 or < 15 min/match saved, kill the project.

---

## 3. Why now?

**PRD is silent.** This is the weakest part.

Fantasy prediction bots have existed for 5+ years. OpenAI isn't novel. What changed?

Plausible answers — pick one and own it:

- **(a) LLMs can finally explain reasoning** at low cost (GPT-4o-mini pricing) — old tools were regression-model black boxes.
- **(b) Telegram MAU in India + bot discovery tools** make CAC viable vs. app-store.
- **(c) API data freshness** — CricAPI/API-Football are now real-time enough for in-match calls.

If none of these are your actual edge, **there is no "why now."** Don't build.

---

## 4. The 10-star version

Not articulated in PRD. A strong 10-star looks like:

> User sends `/analyze IND vs AUS 7PM` → bot replies within 5s with: toss-conditional XI, captain/VC with confidence %, 3 contrarian picks with reasoning tied to pitch report + last-5-match form + H2H, updated automatically 30 min before toss.

If the team can't articulate this in one paragraph, the vision isn't concrete enough to ship against.

---

## 5. The MVP

**PRD says:** "MVP: Telegram bot."

That's a delivery channel, not a thesis test. The real MVP question: **what's the smallest thing that proves a grinder will pay ₹199/mo?**

**Recommended MVP (4–6 weeks, not the full stack in the PRD):**

- Telegram bot, cricket only, IPL or current active series only
- 3 commands: `/team <match>`, `/captain <match>`, `/why <player>`
- Hand-curate predictions for the first 2 weeks (Wizard-of-Oz) — **skip OpenAI, skip API-Football, skip Postgres**
- Charge ₹99 for 30 days of picks from day 1
- Ship to 50 users from 2–3 fantasy Telegram groups

If 10+ pay and renew, then build the real system. If not, the PRD is fiction.

---

## 6. Anti-goals (missing from PRD — ADD THIS)

**None listed — this is the single biggest risk.** Explicit anti-goals for v1:

- ❌ Football (cricket only until retention proves out)
- ❌ Web dashboard (Phase 2 in PRD — kill it or defer 6 months)
- ❌ Mobile app (Phase 3 — kill it, bot is the product)
- ❌ Live in-match updates (cost/complexity sink; pre-match only)
- ❌ Betting/odds content (legal)
- ❌ Multi-platform fantasy (Dream11 only, ignore MPL/My11Circle)

---

## 7. Success metric

**PRD says:** "User growth, retention, conversion."

**Unquantified = unactionable.** Commit to numbers:

- **Week 4:** 100 bot users, 10 paying (10% conversion)
- **Week 8:** 40% WAU/MAU ratio (fantasy is match-cadence, weekly is the right frame)
- **Week 12:** ₹20K MRR or kill

If founder can't commit to thresholds, there's no failure condition, so no learning.

---

## Top Risks (in priority order)

| # | Risk | Mitigation |
|---|------|------------|
| 1 | **Legal/jurisdiction** — Dream11 adjacency + "bettors" audience + Indian state-level bans (TN, AP, TG, OR, SK, NG, AS) | Legal review before public launch; geofence; remove "bettors" from all copy |
| 2 | **Accuracy liability** — user loses ₹ on bot pick, blames bot | Always-on disclaimer; confidence bands not point predictions; no guarantees copy |
| 3 | **No moat** — Dream11Guru + every LLM wrapper competes directly; Dream11 itself could ship this | Edge must be reasoning quality + data freshness + community, not "we use GPT" |
| 4 | **Unit economics** — OpenAI per-query + API-Football/CricAPI paid tiers vs. freemium | Aggressive caching (Redis TTL on match-level context); pre-generate answers once per match, not per user; budget alert at ₹X/day |
| 5 | **Tech stack mismatch** — .NET Core in a Node/Python-dominant Indian fantasy ecosystem | Reconsider. Node+TS or Python+FastAPI has 10x the contractor pool at 1/2 the rate. Only keep .NET if the founder is already expert |
| 6 | **Cold-start distribution** — Telegram bot discovery is brutal | Pre-commit to 3 distribution beachheads: partner with 2 tipster channels, 1 YouTuber, 1 Reddit community before code |
| 7 | **API rate limits** — CricAPI free tier ~100 req/day; API-Football hobby tier similar | Model this before writing code. At 1K users × 5 queries/match × 10 matches/week = 50K/week. Paid tier mandatory from day 1 |
| 8 | **Scope creep** — roadmap already has bot → web → mobile with no retention proof | Freeze Phases 2 & 3 from the PRD until MVP hits the Week-12 MRR bar |

---

## Gaps the PRD must close before engineering starts

1. **ICP statement** in one sentence (grinder/casual/newbie — pick one)
2. **10 user interviews** documenting current workflow + pain quantified
3. **Pricing decision** — free tier limits, paid tier price, what gates what
4. **Legal review** — state geofencing policy, disclaimers, terms
5. **Unit economics sheet** — cost per active user per month (APIs + LLM + infra) vs. ARPU
6. **Competitive teardown** — Dream11Guru, Fantasy Handle, top 3 tipster Telegram channels: what they do, what users complain about
7. **Data freshness SLA** — how fresh must injury/toss data be? That choice drives 60% of architecture
8. **Anti-goals list** (see §6) written into the PRD
9. **Numeric KPIs** with kill thresholds (see §7)
10. **Distribution plan** — first 100 users come from *where*, named sources

---

## Go / No-Go

**No-Go on the current PRD.** It's a product sketch, not a decision document. Roughly: vision-level ambition (cricket + football + web + mobile + freemium) paired with zero validation evidence and zero anti-goals is how fantasy-bot projects burn 6 months and ship to nobody.

**Conditional Go** on a revised scope:

> Cricket-only Telegram bot for Dream11 grinders during the current IPL window. Wizard-of-Oz MVP in 2 weeks. ₹99/mo paywall from day 1. Kill at Week 12 if MRR < ₹20K.

If the founder agrees to that scope, the next lane is `product-capability` to turn it into an implementation-ready capability plan. Until then, more engineering planning is premature.
