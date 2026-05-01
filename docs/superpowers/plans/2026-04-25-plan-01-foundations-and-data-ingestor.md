# Plan 01 — Foundations + Data Ingestor Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Sign off 4 pre-flight gates (unit economics, distribution, backtest dataset, ensemble), then deliver a working Python project with a scheduled CricAPI ingestor that populates Postgres `raw_data` for cricket matches on T-24h / T-6h / T-30m cadences.

**Architecture:** Python 3.12 monorepo managed by `uv`, FastAPI app providing health endpoints + webhook surface, APScheduler driving ingestion jobs, httpx async clients against CricAPI, Postgres 16 + Redis 7 via Docker Compose locally, Alembic migrations, structlog + Sentry for observability. Plan 02+ layer the prediction worker, bot gateway, billing, and reconciler on top of these foundations.

**Tech Stack:** Python 3.12, uv, FastAPI, aiogram (configured, wired in Plan 03), APScheduler, SQLAlchemy 2.x (async), Alembic, Pydantic v2, pydantic-settings, httpx, structlog, Sentry, pytest + pytest-asyncio + respx, Docker Compose.

**Source spec:** [`docs/superpowers/specs/2026-04-25-sports-intelligence-bot-prd.md`](../specs/2026-04-25-sports-intelligence-bot-prd.md)

---

## File structure created by this plan

```
sports-bot/
├── .env.example
├── .gitignore
├── .python-version
├── README.md
├── docker-compose.yml
├── pyproject.toml
├── uv.lock
├── alembic.ini
├── docs/
│   └── preflight/                    # Phase 0 artifacts
│       ├── unit-economics.md
│       ├── distribution.md
│       ├── backtest-dataset.md
│       └── ensemble-decision.md
├── migrations/
│   ├── env.py
│   └── versions/
│       └── 0001_initial_schema.py
├── src/sportsbot/
│   ├── __init__.py
│   ├── config.py                     # pydantic-settings
│   ├── logging_.py                   # structlog setup
│   ├── sentry_.py                    # sentry init
│   ├── db/
│   │   ├── __init__.py
│   │   ├── base.py                   # SQLAlchemy Base + engine factory
│   │   ├── session.py                # async_sessionmaker
│   │   └── models.py                 # User, Match, RawData, etc.
│   ├── providers/
│   │   ├── __init__.py
│   │   ├── cricapi/
│   │   │   ├── __init__.py
│   │   │   ├── client.py             # httpx client
│   │   │   ├── schemas.py            # pydantic response models
│   │   │   └── rate_limit.py         # retry/backoff wrapper
│   ├── ingest/
│   │   ├── __init__.py
│   │   ├── scheduler.py              # APScheduler wiring
│   │   ├── fixtures.py               # T-24h job
│   │   ├── context.py                # T-6h job
│   │   └── lineup.py                 # T-30m job
│   ├── app.py                        # FastAPI app factory
│   └── health.py                     # /health, /ready routes
└── tests/
    ├── __init__.py
    ├── conftest.py
    ├── factories.py
    ├── fixtures/
    │   └── cricapi/                  # recorded JSON fixtures
    ├── unit/
    │   ├── test_config.py
    │   ├── test_cricapi_schemas.py
    │   └── test_rate_limit.py
    ├── contract/
    │   └── test_cricapi_client.py
    └── integration/
        ├── test_migrations.py
        ├── test_fixtures_ingest.py
        ├── test_context_ingest.py
        ├── test_lineup_ingest.py
        └── test_health.py
```

---

# Phase 0 — Pre-flight gates (no code)

Each gate produces a short Markdown artifact under `docs/preflight/`. No code starts until all four are signed off in the project's `README.md` (Task 1.2).

---

### Task 0.1: Unit economics model

**Files:**
- Create: `docs/preflight/unit-economics.md`

- [ ] **Step 1: Build the spend model**

Produce a table covering monthly recurring costs at three user scales (100, 1K, 10K active users) and break-even paying-user counts at each price tier.

```markdown
# Unit Economics — v1 MVP

## Monthly recurring cost model

| Line item | Formula | 100 users | 1K users | 10K users |
|---|---|---|---|---|
| CricAPI (Pro plan) | flat | $75 | $75 | $75 |
| API-Football (Pro) | flat | $40 | $40 | $40 |
| Postgres (managed) | flat + usage | $25 | $25 | $60 |
| Redis (Upstash / ElastiCache) | flat | $10 | $10 | $30 |
| Compute (Railway / Fly) | flat | $20 | $40 | $120 |
| Sentry (team tier) | flat | $26 | $26 | $26 |
| **Predictions LLM (GPT-4o-mini)** | 50 matches/week × 4 wks × $0.015/call | $3 | $3 | $3 |
| **Per-request LLM (Claude Sonnet)** | P×10/day×30×$0.04 where P=paying users | est $12 @ 10 paying | est $120 @ 100 | est $1,200 @ 1K |
| **Total** |  | ~$211 | ~$339 | ~$1,554 |

## Break-even paying users at each pricing tier (from PRD §6)

| SKU | Price (INR / USD) | Users needed at 10K-user scale to cover $1,554 |
|---|---|---|
| Cricket Pro | ₹299 / $9 | 173 @ $9 |
| Football Pro | ₹399 / $14 | 111 @ $14 |
| Bundle | ₹499 / $19 | 82 @ $19 |

## Assumptions
- LLM cost numbers are reality-checked against OpenAI / Anthropic pricing as of 2026-04.
- `$0.015` per cached prediction assumes ~3K tokens in, ~500 tokens out, GPT-4o-mini.
- `$0.04` per `/analyze` assumes Claude Sonnet 4.6, ~5K tokens in, ~800 tokens out.
- Paying user per-request LLM cap: 10/day (from PRD §5.3).

## Decision gates
- [ ] **Gate A (pricing):** Tier B pricing from PRD §6 is approved.
- [ ] **Gate B (infra):** Deploy target chosen: _____ (Railway / Fly.io / Render / Hetzner). Resolves Open Question #1.
- [ ] **Gate C (ensemble):** Dual-LLM ensemble decision: _____ (enabled / cut). Feeds Task 0.4.
```

Fill in the numeric values from live provider pricing at time of build (pricing shifts quarterly). The table above shows the *shape* — replace figures with current quotes.

- [ ] **Step 2: Commit the artifact**

```bash
git add docs/preflight/unit-economics.md
git commit -m "docs(preflight): unit economics model"
```

---

### Task 0.2: Distribution pre-commits

**Files:**
- Create: `docs/preflight/distribution.md`

- [ ] **Step 1: Build the outreach tracker**

```markdown
# Distribution Pre-Commits — v1 MVP

Launch-gated: Week-6 MRR milestone (₹5K / 10 paying users, PRD §12) is only reachable with warm distribution. This file tracks named pre-launch commitments.

## Required before launch

| # | Channel type | Named target | Contact | Status | Terms |
|---|---|---|---|---|---|
| 1 | Telegram channel (fantasy) | _____ (≥25K subs) | _____ | outreach / committed / live | _____ |
| 2 | Telegram channel (fantasy) | _____ (≥25K subs) | _____ | outreach / committed / live | _____ |
| 3 | YouTuber (cricket/fantasy) | _____ | _____ | outreach / committed / live | _____ |
| 4 | Reddit post | r/Dream11 + r/CricketShitpost | self-post | drafted / posted | organic |

## Gate criteria
- At least 2 of 4 rows in `committed` or `live` before v1 launches.
- If < 2 committed by Week 4, reset Week-6 milestone to Week-12 per PRD §13 resourcing caveat.

## Follow-up schedule
- Weekly recheck of `outreach` rows until launch.
- Post-launch: track referral attribution by UTM-tagged bot /start deeplinks (`/start ref=<channel>`).
```

- [ ] **Step 2: Commit**

```bash
git add docs/preflight/distribution.md
git commit -m "docs(preflight): distribution outreach tracker"
```

---

### Task 0.3: Backtest dataset sourcing

**Files:**
- Create: `docs/preflight/backtest-dataset.md`

- [ ] **Step 1: Identify historical data source for backtest gate**

```markdown
# Backtest Dataset Sourcing

PRD §11.3 requires ≥100 backtested predictions per sport at ≥55% hit rate before public launch. CricAPI free tier is thin on history; we need a source of labeled historical cricket matches (≥2 seasons worth) with structured: match result, lineup, toss, venue, date.

## Candidate sources

| Source | License | Match count | Labeled fields | Cost | Verdict |
|---|---|---|---|---|---|
| CricAPI Pro historical endpoint | commercial | 100K+ | all needed | included in $75/mo | **preferred** |
| Kaggle "T20 matches" dataset | CC0 | ~5K | most needed | free | backup |
| Cricsheet (cricsheet.org) | ODC-BY | 15K+ YAML match files | all needed + ball-by-ball | free | **preferred backup** |
| Manual scrape of ESPNcricinfo | questionable ToS | — | — | dev time | **avoid** |

## Plan
1. Use CricAPI Pro historical endpoint as primary source.
2. Cross-validate sample of 50 matches against Cricsheet YAML to catch provider bugs.
3. Backtest harness (built in Plan 05) replays matches chronologically, feeds prompt, records prediction, compares to actual result.

## Decision gate
- [ ] Historical data source confirmed accessible: _____ (source name)
- [ ] Sample fetch of 10 matches completes with all required fields populated.
```

- [ ] **Step 2: Commit**

```bash
git add docs/preflight/backtest-dataset.md
git commit -m "docs(preflight): backtest dataset sourcing"
```

---

### Task 0.4: Dual-LLM ensemble decision

**Files:**
- Create: `docs/preflight/ensemble-decision.md`

- [ ] **Step 1: Decide enable or cut**

```markdown
# Ensemble Decision — GPT-4o-mini + Claude Sonnet

PRD §7 leaves dual-LLM ensemble as a flag. Decide now, implement once.

## Cost impact
- Single LLM: $0.015/cached prediction × 50 matches/wk × 4 = **$3/mo**
- Dual LLM: $0.015 + $0.04 = $0.055/cached prediction × 50 × 4 = **$11/mo**
- Delta: **+$8/mo at 50 matches/wk, linear in match volume.**

## Accuracy impact (expected)
- Single LLM hit rate is the baseline target of ≥55%.
- Ensemble published only on consensus, flagged "low conviction" on disagreement. Expected +1–3 pts hit rate on consensus-only sample, smaller sample size published.

## Decision
- [ ] **Enabled at launch** — accept $8/mo cost for accuracy + conviction tagging.
- [ ] **Cut at launch, reconsider Week 4** — ship single-LLM, collect baseline, decide from data.

Default: **cut at launch**. Single-LLM baseline lets calibration layer do its job cleanly; dual-LLM adds noise during the period we're tuning prompts. Revisit at Week 4.
```

- [ ] **Step 2: Commit**

```bash
git add docs/preflight/ensemble-decision.md
git commit -m "docs(preflight): ensemble decision (cut at launch, reconsider Week 4)"
```

---

# Phase 1 — Project foundations

### Task 1.1: git init + baseline .gitignore

**Files:**
- Create: `.gitignore`
- Create: `.python-version`

- [ ] **Step 1: Initialize git**

Run in project root:

```bash
git init
git branch -m main
```

- [ ] **Step 2: Write .gitignore**

Create `.gitignore`:

```
# Python
__pycache__/
*.py[cod]
*.egg-info/
.venv/
venv/

# Environment
.env
.env.local
.env.*.local

# IDE
.vscode/
.idea/
*.swp

# Logs
*.log
logs/

# Test artifacts
.pytest_cache/
.coverage
htmlcov/
.tox/
.mypy_cache/
.ruff_cache/

# OS
.DS_Store
Thumbs.db

# uv
uv.lock.bak

# Project
docker-data/
```

- [ ] **Step 3: Pin Python version**

Create `.python-version`:

```
3.12
```

- [ ] **Step 4: Commit**

```bash
git add .gitignore .python-version
git commit -m "chore: initialize repo with .gitignore and python version pin"
```

---

### Task 1.2: Bootstrap uv project + README

**Files:**
- Create: `pyproject.toml`
- Create: `README.md`
- Create: `src/sportsbot/__init__.py`
- Create: `tests/__init__.py`

- [ ] **Step 1: Initialize uv project**

```bash
uv init --package --name sportsbot --python 3.12
```

- [ ] **Step 2: Replace generated `pyproject.toml`**

Write `pyproject.toml`:

```toml
[project]
name = "sportsbot"
version = "0.1.0"
description = "Sports Intelligence Bot — cricket and football predictions on Telegram"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115",
    "uvicorn[standard]>=0.32",
    "aiogram>=3.13",
    "apscheduler>=3.10",
    "sqlalchemy[asyncio]>=2.0",
    "asyncpg>=0.29",
    "alembic>=1.13",
    "pydantic>=2.9",
    "pydantic-settings>=2.6",
    "httpx>=0.27",
    "structlog>=24.4",
    "sentry-sdk[fastapi]>=2.17",
    "redis[hiredis]>=5.2",
    "tenacity>=9.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.3",
    "pytest-asyncio>=0.24",
    "pytest-cov>=6.0",
    "respx>=0.21",
    "ruff>=0.8",
    "mypy>=1.13",
    "factory-boy>=3.3",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/sportsbot"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
addopts = "-ra --strict-markers --cov=sportsbot --cov-report=term-missing"

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM", "RUF"]

[tool.mypy]
python_version = "3.12"
strict = true
plugins = ["pydantic.mypy"]
```

- [ ] **Step 3: Create package skeleton**

```bash
mkdir -p src/sportsbot tests
```

Write `src/sportsbot/__init__.py`:

```python
"""Sports Intelligence Bot."""

__version__ = "0.1.0"
```

Write `tests/__init__.py` (empty file):

```python
```

- [ ] **Step 4: Install and lock deps**

```bash
uv sync --all-extras
```

Expected: creates `.venv/` and `uv.lock`.

- [ ] **Step 5: Write README**

Create `README.md`:

```markdown
# Sports Intelligence Bot

AI-powered sports predictions and analysis delivered via Telegram. Cricket (India) and football (global).

**Source PRD:** [`docs/superpowers/specs/2026-04-25-sports-intelligence-bot-prd.md`](docs/superpowers/specs/2026-04-25-sports-intelligence-bot-prd.md)
**Implementation plans:** [`docs/superpowers/plans/`](docs/superpowers/plans/)

## Pre-flight sign-off (required before v1 launch)

- [ ] [Unit economics](docs/preflight/unit-economics.md)
- [ ] [Distribution pre-commits](docs/preflight/distribution.md)
- [ ] [Backtest dataset sourcing](docs/preflight/backtest-dataset.md)
- [ ] [Ensemble decision](docs/preflight/ensemble-decision.md)

## Local development

```bash
# Prereqs: Docker Desktop, uv (https://docs.astral.sh/uv/)
cp .env.example .env
docker compose up -d postgres redis
uv sync --all-extras
uv run alembic upgrade head
uv run pytest
uv run uvicorn sportsbot.app:create_app --factory --reload --port 8000
```

## Running tests

```bash
uv run pytest               # full suite
uv run pytest tests/unit    # unit only
uv run ruff check .         # lint
uv run mypy src             # type check
```
```

- [ ] **Step 6: Commit**

```bash
git add pyproject.toml uv.lock README.md src/sportsbot/__init__.py tests/__init__.py
git commit -m "chore: bootstrap uv project with core dependencies"
```

---

### Task 1.3: Docker Compose (Postgres + Redis)

**Files:**
- Create: `docker-compose.yml`
- Create: `.env.example`

- [ ] **Step 1: Write docker-compose.yml**

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: sportsbot
      POSTGRES_PASSWORD: sportsbot
      POSTGRES_DB: sportsbot
    ports:
      - "5432:5432"
    volumes:
      - ./docker-data/postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U sportsbot"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - ./docker-data/redis:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5
```

- [ ] **Step 2: Write .env.example**

```
# Database
DATABASE_URL=postgresql+asyncpg://sportsbot:sportsbot@localhost:5432/sportsbot

# Redis
REDIS_URL=redis://localhost:6379/0

# CricAPI
CRICAPI_API_KEY=changeme
CRICAPI_BASE_URL=https://api.cricapi.com/v1

# Observability
SENTRY_DSN=
LOG_LEVEL=INFO
ENVIRONMENT=dev

# Telegram (populated in Plan 03)
TELEGRAM_BOT_TOKEN=

# LLM (populated in Plan 02)
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
```

- [ ] **Step 3: Bring up services and verify**

```bash
cp .env.example .env
docker compose up -d postgres redis
docker compose ps
```

Expected output: both services `healthy`. If not, inspect logs with `docker compose logs`.

- [ ] **Step 4: Commit**

```bash
git add docker-compose.yml .env.example
git commit -m "chore: docker compose for local postgres + redis"
```

---

### Task 1.4: Pydantic settings

**Files:**
- Create: `src/sportsbot/config.py`
- Create: `tests/unit/test_config.py`

- [ ] **Step 1: Write failing test**

Create `tests/unit/test_config.py`:

```python
from sportsbot.config import Settings


def test_settings_load_from_env(monkeypatch):
    monkeypatch.setenv("DATABASE_URL", "postgresql+asyncpg://u:p@h/db")
    monkeypatch.setenv("REDIS_URL", "redis://localhost:6379/0")
    monkeypatch.setenv("CRICAPI_API_KEY", "test_key")
    monkeypatch.setenv("CRICAPI_BASE_URL", "https://api.cricapi.com/v1")
    monkeypatch.setenv("ENVIRONMENT", "test")

    s = Settings()

    assert s.database_url == "postgresql+asyncpg://u:p@h/db"
    assert s.cricapi_api_key == "test_key"
    assert s.environment == "test"
    assert s.log_level == "INFO"
    assert s.sentry_dsn is None


def test_settings_missing_required_raises(monkeypatch):
    monkeypatch.delenv("DATABASE_URL", raising=False)
    monkeypatch.delenv("CRICAPI_API_KEY", raising=False)

    import pytest
    from pydantic import ValidationError

    with pytest.raises(ValidationError):
        Settings(_env_file=None)
```

- [ ] **Step 2: Run to confirm it fails**

```bash
uv run pytest tests/unit/test_config.py -v
```

Expected: ImportError / ModuleNotFoundError for `sportsbot.config`.

- [ ] **Step 3: Write `src/sportsbot/config.py`**

```python
from functools import lru_cache
from typing import Literal

from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    # Database
    database_url: str = Field(...)
    redis_url: str = Field(...)

    # CricAPI
    cricapi_api_key: str = Field(...)
    cricapi_base_url: str = Field(default="https://api.cricapi.com/v1")

    # Observability
    sentry_dsn: str | None = None
    log_level: Literal["DEBUG", "INFO", "WARNING", "ERROR"] = "INFO"
    environment: Literal["dev", "test", "staging", "prod"] = "dev"

    # Optional — populated by later plans
    telegram_bot_token: str | None = None
    openai_api_key: str | None = None
    anthropic_api_key: str | None = None


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

- [ ] **Step 4: Run tests**

```bash
uv run pytest tests/unit/test_config.py -v
```

Expected: both tests pass.

- [ ] **Step 5: Commit**

```bash
git add src/sportsbot/config.py tests/unit/test_config.py
git commit -m "feat(config): pydantic-settings with env-driven configuration"
```

---

### Task 1.5: structlog setup

**Files:**
- Create: `src/sportsbot/logging_.py`

- [ ] **Step 1: Write logging module**

Create `src/sportsbot/logging_.py`:

```python
import logging
import sys

import structlog

from sportsbot.config import get_settings


def configure_logging() -> None:
    settings = get_settings()

    timestamper = structlog.processors.TimeStamper(fmt="iso")

    shared_processors: list = [
        structlog.contextvars.merge_contextvars,
        structlog.processors.add_log_level,
        timestamper,
        structlog.processors.StackInfoRenderer(),
        structlog.processors.format_exc_info,
    ]

    if settings.environment == "dev":
        processors = shared_processors + [structlog.dev.ConsoleRenderer(colors=True)]
    else:
        processors = shared_processors + [structlog.processors.JSONRenderer()]

    structlog.configure(
        processors=processors,
        wrapper_class=structlog.make_filtering_bound_logger(
            getattr(logging, settings.log_level)
        ),
        logger_factory=structlog.PrintLoggerFactory(file=sys.stdout),
        cache_logger_on_first_use=True,
    )


def get_logger(name: str | None = None) -> structlog.stdlib.BoundLogger:
    return structlog.get_logger(name)
```

- [ ] **Step 2: Smoke test manually**

```bash
uv run python -c "from sportsbot.logging_ import configure_logging, get_logger; configure_logging(); get_logger('smoke').info('hello', answer=42)"
```

Expected: colored log line containing `hello` and `answer=42`.

- [ ] **Step 3: Commit**

```bash
git add src/sportsbot/logging_.py
git commit -m "feat(logging): structlog with dev/prod renderers"
```

---

### Task 1.6: Sentry initialization

**Files:**
- Create: `src/sportsbot/sentry_.py`

- [ ] **Step 1: Write sentry module**

Create `src/sportsbot/sentry_.py`:

```python
import sentry_sdk

from sportsbot.config import get_settings


def configure_sentry() -> None:
    settings = get_settings()
    if not settings.sentry_dsn:
        return

    sentry_sdk.init(
        dsn=settings.sentry_dsn,
        environment=settings.environment,
        traces_sample_rate=0.1,
        profiles_sample_rate=0.0,
        send_default_pii=False,
    )
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/sentry_.py
git commit -m "feat(sentry): lazy init gated on SENTRY_DSN"
```

---

### Task 1.7: SQLAlchemy base + session factory

**Files:**
- Create: `src/sportsbot/db/__init__.py`
- Create: `src/sportsbot/db/base.py`
- Create: `src/sportsbot/db/session.py`

- [ ] **Step 1: Create db package**

```bash
mkdir -p src/sportsbot/db
```

Create `src/sportsbot/db/__init__.py` (empty):

```python
```

- [ ] **Step 2: Write Base**

Create `src/sportsbot/db/base.py`:

```python
from datetime import datetime

from sqlalchemy import DateTime, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    """Declarative base for all ORM models."""


class TimestampedMixin:
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        nullable=False,
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        onupdate=func.now(),
        nullable=False,
    )
```

- [ ] **Step 3: Write session factory**

Create `src/sportsbot/db/session.py`:

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

from sqlalchemy.ext.asyncio import (
    AsyncEngine,
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)

from sportsbot.config import get_settings

_engine: AsyncEngine | None = None
_sessionmaker: async_sessionmaker[AsyncSession] | None = None


def get_engine() -> AsyncEngine:
    global _engine
    if _engine is None:
        _engine = create_async_engine(
            get_settings().database_url,
            echo=False,
            pool_pre_ping=True,
            pool_size=10,
            max_overflow=5,
        )
    return _engine


def get_sessionmaker() -> async_sessionmaker[AsyncSession]:
    global _sessionmaker
    if _sessionmaker is None:
        _sessionmaker = async_sessionmaker(
            bind=get_engine(),
            expire_on_commit=False,
            class_=AsyncSession,
        )
    return _sessionmaker


@asynccontextmanager
async def session_scope() -> AsyncIterator[AsyncSession]:
    """Transactional session context — commits on clean exit, rollbacks on exception."""
    maker = get_sessionmaker()
    async with maker() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

- [ ] **Step 4: Commit**

```bash
git add src/sportsbot/db/
git commit -m "feat(db): SQLAlchemy async engine + session scope"
```

---

### Task 1.8: Initial ORM models (users, matches, raw_data)

**Files:**
- Create: `src/sportsbot/db/models.py`

Only the tables the ingestor writes to in this plan. Plans 02+ add the rest (`predictions`, `subscriptions`, etc.).

- [ ] **Step 1: Write models**

Create `src/sportsbot/db/models.py`:

```python
from datetime import datetime
from enum import StrEnum
from uuid import UUID, uuid4

from sqlalchemy import JSON, DateTime, ForeignKey, String, UniqueConstraint
from sqlalchemy.dialects.postgresql import JSONB, UUID as PG_UUID
from sqlalchemy.orm import Mapped, mapped_column, relationship

from sportsbot.db.base import Base, TimestampedMixin


class Sport(StrEnum):
    CRICKET = "cricket"
    FOOTBALL = "football"


class MatchStatus(StrEnum):
    SCHEDULED = "scheduled"
    LIVE = "live"
    COMPLETED = "completed"
    CANCELLED = "cancelled"


class RawDataKind(StrEnum):
    FIXTURE = "fixture"
    FORM = "form"
    H2H = "h2h"
    VENUE = "venue"
    WEATHER = "weather"
    LINEUP = "lineup"
    TOSS = "toss"
    SCORECARD = "scorecard"


class User(Base, TimestampedMixin):
    __tablename__ = "users"

    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
    telegram_id: Mapped[int] = mapped_column(unique=True, nullable=False, index=True)
    geo: Mapped[str | None] = mapped_column(String(8), nullable=True)  # ISO-3166-1 alpha-2
    sport_prefs: Mapped[list[str]] = mapped_column(JSONB, default=list, nullable=False)
    trial_ends_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True), nullable=True)


class Match(Base, TimestampedMixin):
    __tablename__ = "matches"

    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
    provider_id: Mapped[str] = mapped_column(String(64), nullable=False, index=True)
    sport: Mapped[Sport] = mapped_column(nullable=False, index=True)
    league: Mapped[str] = mapped_column(String(64), nullable=False)
    start_time: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False, index=True)
    home: Mapped[str] = mapped_column(String(128), nullable=False)
    away: Mapped[str] = mapped_column(String(128), nullable=False)
    venue: Mapped[str | None] = mapped_column(String(128), nullable=True)
    status: Mapped[MatchStatus] = mapped_column(default=MatchStatus.SCHEDULED, nullable=False)

    raw_data: Mapped[list["RawData"]] = relationship(back_populates="match", cascade="all, delete-orphan")

    __table_args__ = (
        UniqueConstraint("provider_id", "sport", name="uq_match_provider_sport"),
    )


class RawData(Base, TimestampedMixin):
    __tablename__ = "raw_data"

    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
    match_id: Mapped[UUID] = mapped_column(ForeignKey("matches.id", ondelete="CASCADE"), nullable=False, index=True)
    kind: Mapped[RawDataKind] = mapped_column(nullable=False)
    payload: Mapped[dict] = mapped_column(JSONB, nullable=False)
    fetched_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False, index=True)

    match: Mapped[Match] = relationship(back_populates="raw_data")

    __table_args__ = (
        UniqueConstraint("match_id", "kind", "fetched_at", name="uq_raw_per_kind_time"),
    )
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/db/models.py
git commit -m "feat(db): initial ORM models — User, Match, RawData"
```

---

### Task 1.9: Alembic migrations

**Files:**
- Create: `alembic.ini`
- Create: `migrations/env.py`
- Create: `migrations/script.py.mako`
- Create: `migrations/versions/0001_initial_schema.py`

- [ ] **Step 1: Initialize alembic**

```bash
uv run alembic init -t async migrations
```

Expected: creates `alembic.ini` and `migrations/` directory.

- [ ] **Step 2: Update alembic.ini**

Edit `alembic.ini`, set:

```
sqlalchemy.url =
```

(blank — the URL is loaded programmatically in `env.py`.)

- [ ] **Step 3: Replace `migrations/env.py`**

```python
import asyncio
from logging.config import fileConfig

from alembic import context
from sqlalchemy.ext.asyncio import async_engine_from_config
from sqlalchemy import pool

from sportsbot.config import get_settings
from sportsbot.db.base import Base
from sportsbot.db import models  # noqa: F401 — register ORM metadata

config = context.config
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata


def run_migrations_offline() -> None:
    url = get_settings().database_url
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )
    with context.begin_transaction():
        context.run_migrations()


def do_run_migrations(connection) -> None:
    context.configure(connection=connection, target_metadata=target_metadata)
    with context.begin_transaction():
        context.run_migrations()


async def run_migrations_online() -> None:
    configuration = config.get_section(config.config_ini_section, {})
    configuration["sqlalchemy.url"] = get_settings().database_url

    connectable = async_engine_from_config(
        configuration,
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)

    await connectable.dispose()


if context.is_offline_mode():
    run_migrations_offline()
else:
    asyncio.run(run_migrations_online())
```

- [ ] **Step 4: Generate initial migration**

```bash
uv run alembic revision --autogenerate -m "initial schema"
```

Expected: creates `migrations/versions/<hash>_initial_schema.py`. Rename the file to `0001_initial_schema.py` for ordering.

- [ ] **Step 5: Apply migration**

```bash
uv run alembic upgrade head
```

Expected: `INFO  [alembic.runtime.migration] Running upgrade  -> 0001, initial schema`.

- [ ] **Step 6: Verify tables exist**

```bash
docker compose exec postgres psql -U sportsbot -d sportsbot -c "\dt"
```

Expected output includes `users`, `matches`, `raw_data`, `alembic_version`.

- [ ] **Step 7: Commit**

```bash
git add alembic.ini migrations/
git commit -m "feat(db): alembic migrations with initial schema"
```

---

### Task 1.10: pytest fixtures + factories

**Files:**
- Create: `tests/conftest.py`
- Create: `tests/factories.py`
- Create: `tests/integration/__init__.py`
- Create: `tests/integration/test_migrations.py`

- [ ] **Step 1: Write conftest**

Create `tests/conftest.py`:

```python
import asyncio
from collections.abc import AsyncIterator

import pytest
import pytest_asyncio
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

from sportsbot.config import get_settings
from sportsbot.db.base import Base


@pytest.fixture(scope="session")
def event_loop():
    loop = asyncio.new_event_loop()
    yield loop
    loop.close()


@pytest_asyncio.fixture(scope="session")
async def _engine():
    settings = get_settings()
    # Force test DB URL
    test_url = settings.database_url.replace("/sportsbot", "/sportsbot_test")
    engine = create_async_engine(test_url, pool_pre_ping=True)

    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
        await conn.run_sync(Base.metadata.create_all)

    yield engine
    await engine.dispose()


@pytest_asyncio.fixture
async def session(_engine) -> AsyncIterator[AsyncSession]:
    maker = async_sessionmaker(bind=_engine, expire_on_commit=False)
    async with maker() as s:
        yield s
        await s.rollback()
```

- [ ] **Step 2: Create test DB**

```bash
docker compose exec postgres createdb -U sportsbot sportsbot_test
```

Expected: exits 0 (or "already exists" on re-run — acceptable).

- [ ] **Step 3: Write factories**

Create `tests/factories.py`:

```python
from datetime import datetime, timedelta, timezone
from uuid import uuid4

from sportsbot.db.models import Match, MatchStatus, RawData, RawDataKind, Sport, User


def make_user(**overrides) -> User:
    defaults = {
        "telegram_id": 100_000 + abs(hash(uuid4())) % 1_000_000,
        "geo": "IN",
        "sport_prefs": ["cricket"],
    }
    return User(**{**defaults, **overrides})


def make_match(**overrides) -> Match:
    defaults = {
        "provider_id": f"cricapi_{uuid4().hex[:12]}",
        "sport": Sport.CRICKET,
        "league": "IPL",
        "start_time": datetime.now(timezone.utc) + timedelta(hours=6),
        "home": "Mumbai Indians",
        "away": "Chennai Super Kings",
        "venue": "Wankhede Stadium",
        "status": MatchStatus.SCHEDULED,
    }
    return Match(**{**defaults, **overrides})


def make_raw_data(match: Match, **overrides) -> RawData:
    defaults = {
        "match_id": match.id,
        "kind": RawDataKind.FIXTURE,
        "payload": {"placeholder": True},
        "fetched_at": datetime.now(timezone.utc),
    }
    return RawData(**{**defaults, **overrides})
```

- [ ] **Step 4: Write migration smoke test**

Create `tests/integration/__init__.py` (empty):

```python
```

Create `tests/integration/test_migrations.py`:

```python
from sqlalchemy import text


async def test_database_has_expected_tables(session):
    result = await session.execute(
        text(
            "SELECT table_name FROM information_schema.tables "
            "WHERE table_schema = 'public' ORDER BY table_name"
        )
    )
    tables = {row[0] for row in result}
    assert {"users", "matches", "raw_data"}.issubset(tables)
```

- [ ] **Step 5: Run**

```bash
uv run pytest tests/integration/test_migrations.py -v
```

Expected: PASS.

- [ ] **Step 6: Commit**

```bash
git add tests/conftest.py tests/factories.py tests/integration/
git commit -m "test: pytest fixtures, factories, and migrations smoke test"
```

---

### Task 1.11: FastAPI app factory + health endpoints

**Files:**
- Create: `src/sportsbot/app.py`
- Create: `src/sportsbot/health.py`
- Create: `tests/integration/test_health.py`

- [ ] **Step 1: Write failing test**

Create `tests/integration/test_health.py`:

```python
import pytest
from httpx import ASGITransport, AsyncClient

from sportsbot.app import create_app


@pytest.mark.asyncio
async def test_health_endpoint_returns_ok():
    app = create_app()
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        r = await c.get("/health")
    assert r.status_code == 200
    assert r.json() == {"status": "ok"}


@pytest.mark.asyncio
async def test_ready_endpoint_checks_db_and_redis():
    app = create_app()
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        r = await c.get("/ready")
    assert r.status_code == 200
    body = r.json()
    assert body["db"] == "ok"
    assert body["redis"] == "ok"
```

- [ ] **Step 2: Run to confirm fail**

```bash
uv run pytest tests/integration/test_health.py -v
```

Expected: ImportError for `sportsbot.app`.

- [ ] **Step 3: Write health module**

Create `src/sportsbot/health.py`:

```python
from fastapi import APIRouter
from redis.asyncio import from_url as redis_from_url
from sqlalchemy import text

from sportsbot.config import get_settings
from sportsbot.db.session import get_sessionmaker

router = APIRouter()


@router.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}


@router.get("/ready")
async def ready() -> dict[str, str]:
    result = {"db": "fail", "redis": "fail"}

    try:
        maker = get_sessionmaker()
        async with maker() as s:
            await s.execute(text("SELECT 1"))
        result["db"] = "ok"
    except Exception:
        pass

    try:
        r = redis_from_url(get_settings().redis_url)
        await r.ping()
        await r.aclose()
        result["redis"] = "ok"
    except Exception:
        pass

    return result
```

- [ ] **Step 4: Write app factory**

Create `src/sportsbot/app.py`:

```python
from fastapi import FastAPI

from sportsbot.health import router as health_router
from sportsbot.logging_ import configure_logging
from sportsbot.sentry_ import configure_sentry


def create_app() -> FastAPI:
    configure_logging()
    configure_sentry()

    app = FastAPI(title="Sports Intelligence Bot", version="0.1.0")
    app.include_router(health_router)
    return app
```

- [ ] **Step 5: Run tests**

```bash
uv run pytest tests/integration/test_health.py -v
```

Expected: both tests PASS.

- [ ] **Step 6: Smoke start the app manually**

```bash
uv run uvicorn sportsbot.app:create_app --factory --port 8000 &
sleep 2
curl http://localhost:8000/health
curl http://localhost:8000/ready
kill %1
```

Expected: `{"status":"ok"}` and `{"db":"ok","redis":"ok"}`.

- [ ] **Step 7: Commit**

```bash
git add src/sportsbot/app.py src/sportsbot/health.py tests/integration/test_health.py
git commit -m "feat(app): FastAPI factory with health and readiness endpoints"
```

---

# Phase 2 — CricAPI client + contract tests

### Task 2.1: Provider package skeleton + response schemas

**Files:**
- Create: `src/sportsbot/providers/__init__.py`
- Create: `src/sportsbot/providers/cricapi/__init__.py`
- Create: `src/sportsbot/providers/cricapi/schemas.py`
- Create: `tests/unit/test_cricapi_schemas.py`
- Create: `tests/fixtures/cricapi/` (directory for recorded JSON)

- [ ] **Step 1: Create package directories**

```bash
mkdir -p src/sportsbot/providers/cricapi tests/fixtures/cricapi tests/contract
touch src/sportsbot/providers/__init__.py
touch src/sportsbot/providers/cricapi/__init__.py
touch tests/contract/__init__.py
```

- [ ] **Step 2: Write failing schema tests**

Create `tests/unit/test_cricapi_schemas.py`:

```python
import json
from pathlib import Path

from sportsbot.providers.cricapi.schemas import (
    CricApiEnvelope,
    Fixture,
    Lineup,
    Scorecard,
)

FIXTURES = Path(__file__).parent.parent / "fixtures" / "cricapi"


def test_fixture_parses():
    raw = json.loads((FIXTURES / "fixture_sample.json").read_text())
    env = CricApiEnvelope[list[Fixture]].model_validate(raw)
    assert env.status == "success"
    assert len(env.data) >= 1
    first = env.data[0]
    assert first.id
    assert first.teams


def test_lineup_parses():
    raw = json.loads((FIXTURES / "lineup_sample.json").read_text())
    env = CricApiEnvelope[Lineup].model_validate(raw)
    assert env.data.match_id
    assert len(env.data.teams) == 2


def test_scorecard_parses():
    raw = json.loads((FIXTURES / "scorecard_sample.json").read_text())
    env = CricApiEnvelope[Scorecard].model_validate(raw)
    assert env.data.match_id
```

- [ ] **Step 3: Write sample fixtures**

Create `tests/fixtures/cricapi/fixture_sample.json`:

```json
{
  "status": "success",
  "info": {"hitsToday": 1},
  "data": [
    {
      "id": "abcd-1234-efgh-5678",
      "name": "Mumbai Indians vs Chennai Super Kings",
      "matchType": "t20",
      "status": "Match not started",
      "venue": "Wankhede Stadium, Mumbai",
      "date": "2026-04-28",
      "dateTimeGMT": "2026-04-28T14:00:00",
      "teams": ["Mumbai Indians", "Chennai Super Kings"],
      "series_id": "ipl2026"
    }
  ]
}
```

Create `tests/fixtures/cricapi/lineup_sample.json`:

```json
{
  "status": "success",
  "info": {"hitsToday": 2},
  "data": {
    "match_id": "abcd-1234-efgh-5678",
    "teams": [
      {"team": "Mumbai Indians", "players": ["Rohit Sharma", "Ishan Kishan"]},
      {"team": "Chennai Super Kings", "players": ["MS Dhoni", "Ruturaj Gaikwad"]}
    ],
    "toss_winner": null,
    "toss_decision": null
  }
}
```

Create `tests/fixtures/cricapi/scorecard_sample.json`:

```json
{
  "status": "success",
  "info": {"hitsToday": 3},
  "data": {
    "match_id": "abcd-1234-efgh-5678",
    "winner": "Mumbai Indians",
    "result_description": "MI won by 22 runs",
    "innings": []
  }
}
```

- [ ] **Step 4: Run test to confirm fail**

```bash
uv run pytest tests/unit/test_cricapi_schemas.py -v
```

Expected: ImportError for schemas.

- [ ] **Step 5: Write schemas**

Create `src/sportsbot/providers/cricapi/schemas.py`:

```python
from datetime import datetime
from typing import Generic, TypeVar

from pydantic import BaseModel, ConfigDict, Field

T = TypeVar("T")


class CricApiEnvelope(BaseModel, Generic[T]):
    model_config = ConfigDict(extra="allow")

    status: str
    info: dict | None = None
    data: T


class Fixture(BaseModel):
    model_config = ConfigDict(extra="allow")

    id: str
    name: str
    match_type: str = Field(alias="matchType")
    status: str
    venue: str | None = None
    date: str | None = None
    date_time_gmt: datetime | None = Field(default=None, alias="dateTimeGMT")
    teams: list[str]
    series_id: str | None = None


class TeamLineup(BaseModel):
    model_config = ConfigDict(extra="allow")

    team: str
    players: list[str]


class Lineup(BaseModel):
    model_config = ConfigDict(extra="allow")

    match_id: str
    teams: list[TeamLineup]
    toss_winner: str | None = None
    toss_decision: str | None = None


class Scorecard(BaseModel):
    model_config = ConfigDict(extra="allow")

    match_id: str
    winner: str | None = None
    result_description: str | None = None
    innings: list[dict] = Field(default_factory=list)
```

- [ ] **Step 6: Run tests**

```bash
uv run pytest tests/unit/test_cricapi_schemas.py -v
```

Expected: 3 PASS.

- [ ] **Step 7: Commit**

```bash
git add src/sportsbot/providers/ tests/fixtures/cricapi/ tests/unit/test_cricapi_schemas.py tests/contract/__init__.py
git commit -m "feat(providers): CricAPI response schemas with sample fixtures"
```

---

### Task 2.2: Retry / rate-limit wrapper

**Files:**
- Create: `src/sportsbot/providers/cricapi/rate_limit.py`
- Create: `tests/unit/test_rate_limit.py`

- [ ] **Step 1: Write failing test**

Create `tests/unit/test_rate_limit.py`:

```python
import httpx
import pytest
from httpx import Response

from sportsbot.providers.cricapi.rate_limit import RateLimitExhaustedError, retrying_request


@pytest.mark.asyncio
async def test_retries_on_429(respx_mock):
    route = respx_mock.get("https://example.test/q").mock(
        side_effect=[
            Response(429, json={"error": "rate limited"}),
            Response(429, json={"error": "rate limited"}),
            Response(200, json={"data": "ok"}),
        ]
    )
    async with httpx.AsyncClient() as c:
        r = await retrying_request(c, "GET", "https://example.test/q", max_attempts=3)
    assert r.status_code == 200
    assert route.call_count == 3


@pytest.mark.asyncio
async def test_raises_after_max_attempts(respx_mock):
    respx_mock.get("https://example.test/q").mock(
        return_value=Response(429, json={"error": "rate limited"})
    )
    async with httpx.AsyncClient() as c:
        with pytest.raises(RateLimitExhaustedError):
            await retrying_request(c, "GET", "https://example.test/q", max_attempts=2)


@pytest.mark.asyncio
async def test_passes_through_non_retryable(respx_mock):
    respx_mock.get("https://example.test/q").mock(return_value=Response(200, json={"x": 1}))
    async with httpx.AsyncClient() as c:
        r = await retrying_request(c, "GET", "https://example.test/q")
    assert r.status_code == 200
```

- [ ] **Step 2: Run to confirm fail**

```bash
uv run pytest tests/unit/test_rate_limit.py -v
```

Expected: ImportError.

- [ ] **Step 3: Implement**

Create `src/sportsbot/providers/cricapi/rate_limit.py`:

```python
import asyncio

import httpx

from sportsbot.logging_ import get_logger

log = get_logger(__name__)


class RateLimitExhaustedError(Exception):
    pass


RETRYABLE_STATUS = {429, 500, 502, 503, 504}


async def retrying_request(
    client: httpx.AsyncClient,
    method: str,
    url: str,
    *,
    max_attempts: int = 4,
    base_delay_s: float = 0.5,
    **kwargs,
) -> httpx.Response:
    for attempt in range(1, max_attempts + 1):
        resp = await client.request(method, url, **kwargs)
        if resp.status_code not in RETRYABLE_STATUS:
            return resp
        if attempt == max_attempts:
            log.warning("rate_limit.exhausted", url=url, attempts=attempt, status=resp.status_code)
            raise RateLimitExhaustedError(
                f"{resp.status_code} after {attempt} attempts for {url}"
            )
        delay = base_delay_s * (2 ** (attempt - 1))
        log.info("rate_limit.retry", url=url, attempt=attempt, delay=delay, status=resp.status_code)
        await asyncio.sleep(delay)
    raise RuntimeError("unreachable")
```

- [ ] **Step 4: Run tests**

```bash
uv run pytest tests/unit/test_rate_limit.py -v
```

Expected: 3 PASS.

- [ ] **Step 5: Commit**

```bash
git add src/sportsbot/providers/cricapi/rate_limit.py tests/unit/test_rate_limit.py
git commit -m "feat(providers): retrying HTTP wrapper for CricAPI"
```

---

### Task 2.3: CricAPI client

**Files:**
- Create: `src/sportsbot/providers/cricapi/client.py`
- Create: `tests/contract/test_cricapi_client.py`

- [ ] **Step 1: Write failing contract test**

Create `tests/contract/test_cricapi_client.py`:

```python
import json
from pathlib import Path

import httpx
import pytest
from httpx import Response

from sportsbot.providers.cricapi.client import CricApiClient

FIXTURES = Path(__file__).parent.parent / "fixtures" / "cricapi"


@pytest.mark.asyncio
async def test_list_fixtures_uses_api_key(respx_mock):
    payload = json.loads((FIXTURES / "fixture_sample.json").read_text())
    route = respx_mock.get("https://api.cricapi.com/v1/matches").mock(
        return_value=Response(200, json=payload)
    )
    client = CricApiClient(api_key="test_key")
    try:
        fixtures = await client.list_matches()
    finally:
        await client.aclose()

    assert len(fixtures) == 1
    assert fixtures[0].teams == ["Mumbai Indians", "Chennai Super Kings"]
    # Verify api_key was sent
    sent_url = str(route.calls[0].request.url)
    assert "apikey=test_key" in sent_url


@pytest.mark.asyncio
async def test_get_lineup(respx_mock):
    payload = json.loads((FIXTURES / "lineup_sample.json").read_text())
    respx_mock.get("https://api.cricapi.com/v1/match_squad").mock(
        return_value=Response(200, json=payload)
    )
    client = CricApiClient(api_key="test_key")
    try:
        lineup = await client.get_lineup(match_id="abcd-1234-efgh-5678")
    finally:
        await client.aclose()

    assert lineup.match_id == "abcd-1234-efgh-5678"
    assert len(lineup.teams) == 2


@pytest.mark.asyncio
async def test_get_scorecard(respx_mock):
    payload = json.loads((FIXTURES / "scorecard_sample.json").read_text())
    respx_mock.get("https://api.cricapi.com/v1/match_scorecard").mock(
        return_value=Response(200, json=payload)
    )
    client = CricApiClient(api_key="test_key")
    try:
        sc = await client.get_scorecard(match_id="abcd-1234-efgh-5678")
    finally:
        await client.aclose()

    assert sc.winner == "Mumbai Indians"
```

- [ ] **Step 2: Run to confirm fail**

```bash
uv run pytest tests/contract/test_cricapi_client.py -v
```

Expected: ImportError.

- [ ] **Step 3: Implement client**

Create `src/sportsbot/providers/cricapi/client.py`:

```python
import httpx

from sportsbot.logging_ import get_logger
from sportsbot.providers.cricapi.rate_limit import retrying_request
from sportsbot.providers.cricapi.schemas import (
    CricApiEnvelope,
    Fixture,
    Lineup,
    Scorecard,
)

log = get_logger(__name__)


class CricApiClient:
    def __init__(
        self,
        api_key: str,
        base_url: str = "https://api.cricapi.com/v1",
        timeout_s: float = 15.0,
    ):
        self._api_key = api_key
        self._base_url = base_url.rstrip("/")
        self._client = httpx.AsyncClient(timeout=timeout_s)

    async def aclose(self) -> None:
        await self._client.aclose()

    async def _get(self, path: str, **params) -> dict:
        url = f"{self._base_url}{path}"
        params = {"apikey": self._api_key, **{k: v for k, v in params.items() if v is not None}}
        resp = await retrying_request(self._client, "GET", url, params=params)
        resp.raise_for_status()
        return resp.json()

    async def list_matches(self, offset: int = 0) -> list[Fixture]:
        raw = await self._get("/matches", offset=offset)
        env = CricApiEnvelope[list[Fixture]].model_validate(raw)
        return env.data

    async def get_lineup(self, match_id: str) -> Lineup:
        raw = await self._get("/match_squad", id=match_id)
        env = CricApiEnvelope[Lineup].model_validate(raw)
        return env.data

    async def get_scorecard(self, match_id: str) -> Scorecard:
        raw = await self._get("/match_scorecard", id=match_id)
        env = CricApiEnvelope[Scorecard].model_validate(raw)
        return env.data
```

- [ ] **Step 4: Run tests**

```bash
uv run pytest tests/contract/test_cricapi_client.py -v
```

Expected: 3 PASS.

- [ ] **Step 5: Commit**

```bash
git add src/sportsbot/providers/cricapi/client.py tests/contract/test_cricapi_client.py
git commit -m "feat(providers): CricAPI async client with typed responses"
```

---

# Phase 3 — Scheduled ingestion

### Task 3.1: Ingest package skeleton + scheduler wiring

**Files:**
- Create: `src/sportsbot/ingest/__init__.py`
- Create: `src/sportsbot/ingest/scheduler.py`

- [ ] **Step 1: Create package**

```bash
mkdir -p src/sportsbot/ingest
touch src/sportsbot/ingest/__init__.py
```

- [ ] **Step 2: Write scheduler module**

Create `src/sportsbot/ingest/scheduler.py`:

```python
from apscheduler.schedulers.asyncio import AsyncIOScheduler
from apscheduler.triggers.interval import IntervalTrigger

from sportsbot.ingest.context import ingest_context
from sportsbot.ingest.fixtures import ingest_fixtures
from sportsbot.ingest.lineup import ingest_lineup_and_toss
from sportsbot.logging_ import get_logger

log = get_logger(__name__)


def build_scheduler() -> AsyncIOScheduler:
    scheduler = AsyncIOScheduler(timezone="UTC")
    # T-24h: pull fixtures for next 24h, every hour
    scheduler.add_job(
        ingest_fixtures,
        IntervalTrigger(hours=1),
        id="ingest_fixtures",
        replace_existing=True,
    )
    # T-6h: pull match context (form, H2H, venue) every 30 min for any match 2–8h out
    scheduler.add_job(
        ingest_context,
        IntervalTrigger(minutes=30),
        id="ingest_context",
        replace_existing=True,
    )
    # T-30m: pull lineup + toss every 5 min for any match 0–60m out
    scheduler.add_job(
        ingest_lineup_and_toss,
        IntervalTrigger(minutes=5),
        id="ingest_lineup",
        replace_existing=True,
    )
    return scheduler
```

- [ ] **Step 3: Commit (will fail to import until jobs exist — next tasks)**

Skip commit here; we bundle with the job implementations next.

---

### Task 3.2: Fixtures ingestion job (T-24h)

**Files:**
- Create: `src/sportsbot/ingest/fixtures.py`
- Create: `tests/integration/test_fixtures_ingest.py`

- [ ] **Step 1: Write failing test**

Create `tests/integration/test_fixtures_ingest.py`:

```python
import json
from datetime import datetime, timedelta, timezone
from pathlib import Path

import pytest
from httpx import Response
from sqlalchemy import select

from sportsbot.db.models import Match, Sport
from sportsbot.ingest.fixtures import ingest_fixtures

FIXTURES = Path(__file__).parent.parent / "fixtures" / "cricapi"


@pytest.mark.asyncio
async def test_ingest_creates_match_rows(session, respx_mock, monkeypatch):
    # Load fixture sample and rewrite dateTimeGMT so it falls inside the 36h window
    payload = json.loads((FIXTURES / "fixture_sample.json").read_text())
    in_window = (datetime.now(timezone.utc) + timedelta(hours=6)).strftime("%Y-%m-%dT%H:%M:%S")
    payload["data"][0]["dateTimeGMT"] = in_window
    respx_mock.get("https://api.cricapi.com/v1/matches").mock(
        return_value=Response(200, json=payload)
    )

    from sportsbot.db import session as session_module
    monkeypatch.setattr(
        session_module,
        "get_sessionmaker",
        lambda: type("M", (), {"__call__": lambda self: _AsyncCtx(session)})(),
    )

    await ingest_fixtures()

    result = await session.execute(select(Match).where(Match.sport == Sport.CRICKET))
    matches = result.scalars().all()
    assert len(matches) == 1
    assert matches[0].home == "Mumbai Indians"
    assert matches[0].away == "Chennai Super Kings"


class _AsyncCtx:
    def __init__(self, s):
        self._s = s

    async def __aenter__(self):
        return self._s

    async def __aexit__(self, *_):
        return False
```

- [ ] **Step 2: Run to confirm fail**

```bash
uv run pytest tests/integration/test_fixtures_ingest.py -v
```

Expected: ImportError for `ingest_fixtures`.

- [ ] **Step 3: Implement**

Create `src/sportsbot/ingest/fixtures.py`:

```python
from datetime import datetime, timedelta, timezone

from sqlalchemy import select
from sqlalchemy.dialects.postgresql import insert as pg_insert

from sportsbot.config import get_settings
from sportsbot.db.models import Match, MatchStatus, Sport
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger
from sportsbot.providers.cricapi.client import CricApiClient

log = get_logger(__name__)


async def ingest_fixtures() -> int:
    """Fetch upcoming fixtures and upsert to `matches`. Returns count of rows written."""
    settings = get_settings()
    client = CricApiClient(api_key=settings.cricapi_api_key, base_url=settings.cricapi_base_url)
    try:
        fixtures = await client.list_matches()
    finally:
        await client.aclose()

    now = datetime.now(timezone.utc)
    window_end = now + timedelta(hours=36)
    written = 0

    async with session_scope() as session:
        for f in fixtures:
            if f.date_time_gmt is None:
                continue
            if f.date_time_gmt < now or f.date_time_gmt > window_end:
                continue
            if len(f.teams) != 2:
                log.warning("ingest.fixture.skip_malformed", match_id=f.id, teams=f.teams)
                continue

            stmt = pg_insert(Match).values(
                provider_id=f.id,
                sport=Sport.CRICKET,
                league=f.series_id or "unknown",
                start_time=f.date_time_gmt,
                home=f.teams[0],
                away=f.teams[1],
                venue=f.venue,
                status=MatchStatus.SCHEDULED,
            )
            stmt = stmt.on_conflict_do_update(
                index_elements=["provider_id", "sport"],
                set_={
                    "start_time": stmt.excluded.start_time,
                    "venue": stmt.excluded.venue,
                },
            )
            await session.execute(stmt)
            written += 1

    log.info("ingest.fixtures.done", fetched=len(fixtures), written=written)
    return written
```

- [ ] **Step 4: Run tests**

```bash
uv run pytest tests/integration/test_fixtures_ingest.py -v
```

Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/sportsbot/ingest/__init__.py src/sportsbot/ingest/fixtures.py tests/integration/test_fixtures_ingest.py
git commit -m "feat(ingest): fixtures job with upsert on (provider_id, sport)"
```

> **Note on the T-24h / T-36h window:** fixtures job runs every hour and ingests any match starting within the next 36h. This buffer ensures a match is known to the system before T-6h context ingestion fires.

---

### Task 3.3: Context ingestion job (T-6h)

**Files:**
- Create: `src/sportsbot/ingest/context.py`
- Create: `tests/integration/test_context_ingest.py`

- [ ] **Step 1: Write failing test**

Create `tests/integration/test_context_ingest.py`:

```python
from datetime import datetime, timedelta, timezone
from uuid import uuid4

import pytest
from sqlalchemy import select

from sportsbot.db.models import Match, MatchStatus, RawData, RawDataKind, Sport
from sportsbot.ingest.context import ingest_context


@pytest.mark.asyncio
async def test_context_writes_raw_data_for_matches_in_window(session, monkeypatch):
    # Match 5h from now = in window (2–8h)
    m_in = Match(
        id=uuid4(),
        provider_id="in_window",
        sport=Sport.CRICKET,
        league="IPL",
        start_time=datetime.now(timezone.utc) + timedelta(hours=5),
        home="A",
        away="B",
        status=MatchStatus.SCHEDULED,
    )
    # Match 12h from now = out of window
    m_out = Match(
        id=uuid4(),
        provider_id="out_of_window",
        sport=Sport.CRICKET,
        league="IPL",
        start_time=datetime.now(timezone.utc) + timedelta(hours=12),
        home="C",
        away="D",
        status=MatchStatus.SCHEDULED,
    )
    session.add_all([m_in, m_out])
    await session.flush()

    from sportsbot.db import session as session_module
    monkeypatch.setattr(
        session_module,
        "get_sessionmaker",
        lambda: type("M", (), {"__call__": lambda self: _Ctx(session)})(),
    )

    await ingest_context()

    rows = (await session.execute(select(RawData))).scalars().all()
    matched_ids = {r.match_id for r in rows}
    assert m_in.id in matched_ids
    assert m_out.id not in matched_ids
    kinds = {r.kind for r in rows if r.match_id == m_in.id}
    assert {RawDataKind.FORM, RawDataKind.H2H, RawDataKind.VENUE}.issubset(kinds)


class _Ctx:
    def __init__(self, s):
        self._s = s

    async def __aenter__(self):
        return self._s

    async def __aexit__(self, *_):
        return False
```

- [ ] **Step 2: Run to confirm fail**

```bash
uv run pytest tests/integration/test_context_ingest.py -v
```

Expected: ImportError.

- [ ] **Step 3: Implement**

Create `src/sportsbot/ingest/context.py`:

```python
from datetime import datetime, timedelta, timezone

from sqlalchemy import select

from sportsbot.db.models import Match, MatchStatus, RawData, RawDataKind, Sport
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger

log = get_logger(__name__)

# Placeholder payloads for Plan 01: we write a stub `raw_data` row per kind so the
# prediction worker in Plan 02 has a schema to read. Plan 02 Task X replaces these
# stubs with real per-team form, H2H, and venue lookups (CricAPI endpoints are
# thin on these; pitch reports are supplemented manually per PRD §14 Open Q #6).
_STUB_KINDS = (RawDataKind.FORM, RawDataKind.H2H, RawDataKind.VENUE)


async def ingest_context() -> int:
    now = datetime.now(timezone.utc)
    window_lo = now + timedelta(hours=2)
    window_hi = now + timedelta(hours=8)
    written = 0

    async with session_scope() as session:
        result = await session.execute(
            select(Match).where(
                Match.sport == Sport.CRICKET,
                Match.status == MatchStatus.SCHEDULED,
                Match.start_time >= window_lo,
                Match.start_time <= window_hi,
            )
        )
        matches = result.scalars().all()

        for m in matches:
            for kind in _STUB_KINDS:
                session.add(
                    RawData(
                        match_id=m.id,
                        kind=kind,
                        payload={"stub": True, "note": "populated in Plan 02"},
                        fetched_at=now,
                    )
                )
                written += 1

    log.info("ingest.context.done", matches=len(matches), written=written)
    return written
```

- [ ] **Step 4: Run tests**

```bash
uv run pytest tests/integration/test_context_ingest.py -v
```

Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/sportsbot/ingest/context.py tests/integration/test_context_ingest.py
git commit -m "feat(ingest): context job (T-6h) with stub payloads wired to matches in window"
```

---

### Task 3.4: Lineup + toss ingestion job (T-30m)

**Files:**
- Create: `src/sportsbot/ingest/lineup.py`
- Create: `tests/integration/test_lineup_ingest.py`

- [ ] **Step 1: Write failing test**

Create `tests/integration/test_lineup_ingest.py`:

```python
import json
from datetime import datetime, timedelta, timezone
from pathlib import Path
from uuid import uuid4

import pytest
from httpx import Response
from sqlalchemy import select

from sportsbot.db.models import Match, MatchStatus, RawData, RawDataKind, Sport
from sportsbot.ingest.lineup import ingest_lineup_and_toss

FIXTURES = Path(__file__).parent.parent / "fixtures" / "cricapi"


@pytest.mark.asyncio
async def test_lineup_writes_raw_for_imminent_matches(session, respx_mock, monkeypatch):
    match = Match(
        id=uuid4(),
        provider_id="abcd-1234-efgh-5678",
        sport=Sport.CRICKET,
        league="IPL",
        start_time=datetime.now(timezone.utc) + timedelta(minutes=20),
        home="Mumbai Indians",
        away="Chennai Super Kings",
        status=MatchStatus.SCHEDULED,
    )
    session.add(match)
    await session.flush()

    payload = json.loads((FIXTURES / "lineup_sample.json").read_text())
    respx_mock.get("https://api.cricapi.com/v1/match_squad").mock(
        return_value=Response(200, json=payload)
    )

    from sportsbot.db import session as session_module
    monkeypatch.setattr(
        session_module,
        "get_sessionmaker",
        lambda: type("M", (), {"__call__": lambda self: _Ctx(session)})(),
    )

    await ingest_lineup_and_toss()

    rows = (await session.execute(select(RawData).where(RawData.match_id == match.id))).scalars().all()
    kinds = {r.kind for r in rows}
    assert RawDataKind.LINEUP in kinds


class _Ctx:
    def __init__(self, s):
        self._s = s

    async def __aenter__(self):
        return self._s

    async def __aexit__(self, *_):
        return False
```

- [ ] **Step 2: Run to confirm fail**

```bash
uv run pytest tests/integration/test_lineup_ingest.py -v
```

Expected: ImportError.

- [ ] **Step 3: Implement**

Create `src/sportsbot/ingest/lineup.py`:

```python
from datetime import datetime, timedelta, timezone

from sqlalchemy import select

from sportsbot.config import get_settings
from sportsbot.db.models import Match, MatchStatus, RawData, RawDataKind, Sport
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger
from sportsbot.providers.cricapi.client import CricApiClient

log = get_logger(__name__)


async def ingest_lineup_and_toss() -> int:
    settings = get_settings()
    now = datetime.now(timezone.utc)
    window_hi = now + timedelta(minutes=60)
    written = 0

    async with session_scope() as session:
        result = await session.execute(
            select(Match).where(
                Match.sport == Sport.CRICKET,
                Match.status == MatchStatus.SCHEDULED,
                Match.start_time >= now,
                Match.start_time <= window_hi,
            )
        )
        matches = result.scalars().all()

        if not matches:
            log.info("ingest.lineup.no_matches")
            return 0

        client = CricApiClient(api_key=settings.cricapi_api_key, base_url=settings.cricapi_base_url)
        try:
            for m in matches:
                try:
                    lineup = await client.get_lineup(match_id=m.provider_id)
                except Exception as exc:
                    log.warning("ingest.lineup.fetch_failed", match_id=m.provider_id, error=str(exc))
                    continue

                session.add(
                    RawData(
                        match_id=m.id,
                        kind=RawDataKind.LINEUP,
                        payload=lineup.model_dump(mode="json"),
                        fetched_at=now,
                    )
                )
                written += 1

                if lineup.toss_winner:
                    session.add(
                        RawData(
                            match_id=m.id,
                            kind=RawDataKind.TOSS,
                            payload={
                                "toss_winner": lineup.toss_winner,
                                "toss_decision": lineup.toss_decision,
                            },
                            fetched_at=now,
                        )
                    )
                    written += 1
        finally:
            await client.aclose()

    log.info("ingest.lineup.done", matches=len(matches), written=written)
    return written
```

- [ ] **Step 4: Run tests**

```bash
uv run pytest tests/integration/test_lineup_ingest.py -v
```

Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/sportsbot/ingest/lineup.py tests/integration/test_lineup_ingest.py
git commit -m "feat(ingest): lineup + toss job (T-30m) for imminent matches"
```

---

### Task 3.5: Wire scheduler into FastAPI app lifespan

**Files:**
- Modify: `src/sportsbot/app.py`

- [ ] **Step 1: Update app factory to start scheduler on startup**

Replace `src/sportsbot/app.py` with:

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI

from sportsbot.health import router as health_router
from sportsbot.ingest.scheduler import build_scheduler
from sportsbot.logging_ import configure_logging, get_logger
from sportsbot.sentry_ import configure_sentry

log = get_logger(__name__)


@asynccontextmanager
async def lifespan(app: FastAPI):
    scheduler = build_scheduler()
    scheduler.start()
    log.info("app.scheduler.started", jobs=[j.id for j in scheduler.get_jobs()])
    try:
        yield
    finally:
        scheduler.shutdown(wait=False)
        log.info("app.scheduler.stopped")


def create_app() -> FastAPI:
    configure_logging()
    configure_sentry()

    app = FastAPI(title="Sports Intelligence Bot", version="0.1.0", lifespan=lifespan)
    app.include_router(health_router)
    return app
```

- [ ] **Step 2: Verify startup logs report scheduled jobs**

```bash
uv run uvicorn sportsbot.app:create_app --factory --port 8000 &
sleep 3
curl http://localhost:8000/health
kill %1
```

Expected: logs show `app.scheduler.started` with `jobs=['ingest_fixtures', 'ingest_context', 'ingest_lineup']`.

- [ ] **Step 3: Commit**

```bash
git add src/sportsbot/app.py
git commit -m "feat(app): start APScheduler in FastAPI lifespan"
```

---

### Task 3.6: CI skeleton (GitHub Actions)

**Files:**
- Create: `.github/workflows/ci.yml`

- [ ] **Step 1: Write CI workflow**

```yaml
name: ci

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: sportsbot
          POSTGRES_PASSWORD: sportsbot
          POSTGRES_DB: sportsbot_test
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        ports: ["6379:6379"]
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 5
    env:
      DATABASE_URL: postgresql+asyncpg://sportsbot:sportsbot@localhost:5432/sportsbot_test
      REDIS_URL: redis://localhost:6379/0
      CRICAPI_API_KEY: ci_fake_key
      CRICAPI_BASE_URL: https://api.cricapi.com/v1
      ENVIRONMENT: test

    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
        with:
          enable-cache: true
      - run: uv sync --all-extras
      - run: uv run ruff check .
      - run: uv run mypy src
      - run: uv run pytest -v
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/ci.yml
git commit -m "ci: github actions — lint, type, test"
```

---

### Task 3.7: Final Plan-01 verification pass

- [ ] **Step 1: Full test suite + linters green**

```bash
uv run ruff check .
uv run mypy src
uv run pytest
```

Expected: 0 lint errors, 0 type errors, all tests pass.

- [ ] **Step 2: End-to-end smoke against live CricAPI (if API key is available)**

Set `CRICAPI_API_KEY` in `.env` to a real key, then:

```bash
docker compose up -d postgres redis
uv run alembic upgrade head
uv run uvicorn sportsbot.app:create_app --factory --port 8000 &
sleep 15
docker compose exec postgres psql -U sportsbot -d sportsbot -c "SELECT count(*) FROM matches;"
docker compose exec postgres psql -U sportsbot -d sportsbot -c "SELECT count(*) FROM raw_data;"
kill %1
```

Expected: matches row count > 0 (assuming any cricket match in the next 36h). raw_data count ≥ 3 per in-window match.

- [ ] **Step 3: Tag Plan 01 complete**

```bash
git tag plan-01-complete
git log --oneline plan-01-complete
```

---

## Exit criteria for Plan 01

All must be green before starting Plan 02:

- [ ] All four pre-flight docs committed and gates signed (Phase 0).
- [ ] `uv run pytest` passes with ≥80% coverage on `src/sportsbot/`.
- [ ] `uv run ruff check .` clean, `uv run mypy src` clean.
- [ ] `docker compose up -d && uv run alembic upgrade head` succeeds on a clean machine.
- [ ] Live smoke against CricAPI writes ≥1 `matches` row and ≥3 `raw_data` rows within 5 minutes of process start.
- [ ] CI green on `main`.
- [ ] Open Question #1 (deploy target) resolved in `docs/preflight/unit-economics.md`.

---

## What Plan 02 inherits

- Working `matches` + `raw_data` tables, populated on schedule.
- `CricApiClient`, retry wrapper, schemas, response fixtures.
- Postgres + Redis + Alembic wired; migrations extend cleanly.
- FastAPI lifespan + scheduler ready to accept more jobs.
- structlog + Sentry + CI scaffolded.
- Test harness (factories, session fixture, respx, contract fixtures).

Plan 02 adds: `predictions`, `reconciliations`, `calibration_factors` tables, LLM Router, Prediction Worker, prompt templates, calibration layer — and replaces the stub payloads in `ingest/context.py` with real per-team form, H2H, and venue fetches (PRD §14 Open Q #6).
