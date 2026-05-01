# Sports Intelligence Bot

An AI-powered sports prediction and analysis service delivered via Telegram. Targets cricket fans in India (primary) and football fans globally (secondary).

## What This Project Does

Delivers **explained predictions** — not just picks but the reasoning behind them — with a published hit-rate scorecard for accountability. Users get curated match analysis, fantasy team suggestions (Dream11 for cricket), and value bet recommendations (football).

## Quick Start

### Prerequisites
- Python 3.12+
- PostgreSQL 16
- Redis 7
- Telegram Bot Token (from @BotFather)
- API keys: OpenAI, Anthropic, CricAPI, API-Football

### Setup

```bash
# Install dependencies
uv sync

# Set environment variables
cp .env.example .env
# Edit .env with your API keys and tokens

# Run database migrations
alembic upgrade head

# Start the bot
uv run python -m sportsbot.bot
```

### Environment Variables Required

| Variable | Description |
|----------|-------------|
| `TELEGRAM_BOT_TOKEN` | Telegram bot token from @BotFather |
| `OPENAI_API_KEY` | OpenAI API key for cached predictions |
| `ANTHROPIC_API_KEY` | Anthropic API key for per-request analysis |
| `CRICAPI_KEY` | CricAPI key for cricket data |
| `API_FOOTBALL_KEY` | API-Football key for football data |
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_URL` | Redis connection string |
| `STRIPE_SECRET_KEY` | Stripe for USD payments |
| `RAZORPAY_KEY` | Razorpay for INR payments |

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Python 3.12 |
| Web Framework | FastAPI |
| Telegram Bot | aiogram 3.x |
| Async HTTP | httpx |
| ORM | SQLAlchemy 2.x (async) |
| Database | PostgreSQL 16 |
| Cache/Rate Limiting | Redis 7 |
| Migrations | Alembic |
| AI Models | OpenAI GPT-4o-mini, Anthropic Claude Sonnet |
| Billing | Stripe (USD), Razorpay (INR) |
| Scheduling | APScheduler |
| Observability | structlog, Sentry |
| Package Manager | uv |

## Project Structure

```
sports-bot/
├── src/sportsbot/
│   ├── config.py           # Pydantic settings configuration
│   ├── logging_.py         # Structlog setup
│   ├── sentry_.py          # Sentry initialization
│   ├── app.py              # FastAPI factory
│   ├── health.py           # Health check endpoints
│   ├── db/
│   │   ├── base.py         # SQLAlchemy base
│   │   ├── session.py      # Database session management
│   │   └── models.py       # ORM models
│   ├── providers/
│   │   ├── cricapi/        # Cricket data client (CricAPI)
│   │   ├── apifootball/    # Football data client (API-Football)
│   │   └── cricsheet/      # Historical data loader
│   ├── ingest/             # Scheduled data ingestion
│   ├── llm/                # LLM router + clients
│   ├── prompts/            # Jinja2 prompt templates
│   ├── predict/            # Prediction worker
│   ├── calibrate/          # Calibration layer
│   ├── reconcile/          # Result reconciliation
│   ├── billing/            # Stripe + Razorpay integration
│   ├── jobs/               # Scheduled jobs (APScheduler)
│   ├── admin/              # Admin API routes
│   ├── backtest/           # Backtest harness
│   └── bot/
│       ├── runtime.py      # Bot runtime configuration
│       ├── lifespan.py     # Bot lifecycle management
│       ├── middleware/      # User, entitlement, rate_limit middleware
│       ├── handlers/        # Command handlers
│       ├── framing/        # Geo+sport-aware formatting
│       └── replies.py      # Response formatters
├── migrations/versions/    # Alembic migrations
├── tests/                  # Unit + integration tests
├── data/                   # Venues.yml, cricsheet data
├── docs/                   # Specifications and plans
├── docker-compose.yml
├── pyproject.toml
└── README.md
```

## Features

### Free Tier (Permanent)
- **Match of the Day**: One curated match per sport daily
- **Hit-rate Scorecard**: Weekly rolling 30-day published scorecard
- **Headline Teases**: Brief headlines on non-MotD matches
- **7-day Pro Trial**: On first signup

### Pro Tier
- **All Matches**: Full analysis on every match
- **`/picks`**: Daily tipster feed (2-5 highest-conviction picks)
- **`/xi <match>`**: Fantasy XI with captain/VC (cricket only)
- **`/analyze <match>`**: Per-request deep-dive analysis
- **`/why <topic>`**: Explanation of predictions
- **`/alternatives <match>`**: Contrarian picks with rationale
- **Alerts**: Injury, lineup, toss notifications
- **CLV Tracking**: Football, regulated markets only (UK, EU, AU, NZ)

### Bot Commands
| Command | Description |
|---------|-------------|
| `/start` | Welcome + onboarding |
| `/today` | Today's matches overview |
| `/match <id>` | Specific match details |
| `/picks` | Top conviction picks |
| `/xi <match>` | Fantasy XI (cricket) |
| `/analyze <match>` | Deep analysis |
| `/why <topic>` | Why this prediction |
| `/alternatives <match>` | Contrarian options |
| `/stats` | Personal hit-rate stats |
| `/subscribe` | Upgrade to Pro |
| `/settings` | Preferences |

## Pricing

| SKU | INR (Razorpay) | USD (Stripe) |
|-----|----------------|--------------|
| Cricket Pro | Rs. 299/month | $9/month |
| Football Pro | Rs. 399/month | $14/month |
| Both-sport Bundle | Rs. 499/month | $19/month |
| Annual | 10x monthly (2 months free) | same |

## Implementation Phases

### Phase 1: Foundations + Data Ingestor (Weeks 1-3)
- PostgreSQL setup with Alembic migrations
- Redis for caching and rate limiting
- CricAPI integration for cricket data
- Scheduled ingestion pipeline

### Phase 2: Prediction Pipeline + Calibration (Weeks 3-5)
- LLM router (OpenAI cached + Anthropic per-request)
- Jinja2 prompt templates
- Prediction worker with cost-flat design
- Calibration layer

### Phase 3: Bot Gateway + Commands (Weeks 5-7)
- aiogram 3.x integration
- Command handlers with rate limiting
- Geo+sport-aware framing
- User entitlement middleware

### Phase 4: Billing + Subscriptions (Weeks 7-9)
- Stripe integration (USD)
- Razorpay integration (INR)
- Webhook handlers
- Trial lifecycle management

### Phase 5: Reconciliation + Observability (Weeks 9-11)
- Result fetching and reconciliation
- Weekly hit-rate scorecard generation
- Admin dashboard API
- Backtest harness
- Sentry observability

### Phase 6: Football v1.1 (Weeks 11-14)
- API-Football integration
- Hard-tipster framing
- CLV tracking for regulated markets
- Football-specific SKUs

## Key Architecture Decisions

### Cost-Flat Design
One LLM generation per match per day, cached in Postgres. User scale does not drive LLM spend.

### Labeled Data Capture
Every prediction stored with input snapshot — foundation for a future numeric model (Phase 2).

### Framing as Formatting
One prediction renders differently per geo + sport via templates; the prompt does not vary.

### Scheduled Pipeline
| Timing | Action |
|--------|--------|
| T-24h | Fixture ingestion |
| T-6h | Context (form, H2H, venue) |
| T-2h | Prediction generation |
| T-30min | Lineup/toss update + regeneration |
| Match end | Result reconciliation |
| Nightly | Calibration recompute |
| Weekly | Hit-rate publication |

## Success Metrics

| Milestone | Signups | Paying | MRR | Action if Missed |
|----------|--------|--------|-----|------------------|
| Week 6 | 100 | 10 | Rs. 5K | Re-examine distribution |
| Week 12 | 400 | 40 | Rs. 15K | Pivot messaging or ICP |
| Week 20 | 1,000 | 100 | Rs. 40K | Kill or pivot |

**Quality Threshold**: 4 consecutive weeks below 55% published hit rate → halt new signups, audit.

## Documentation Files

| File | Purpose |
|------|---------|
| `PRODUCT-BRIEF.md` | Go/no-go analysis — recommends wizard-of-oz MVP |
| `prd_extracted.txt` | High-level PRD (v1) |
| `docs/superpowers/specs/2026-04-25-sports-intelligence-bot-prd.md` | Detailed PRD v2 |
| `docs/superpowers/plans/plan-01*.md` through `plan-06*.md` | Implementation blueprints |

## Status

**Currently in planning phase.** The codebase has not been written yet. All implementation plans are documented and ready for execution.
