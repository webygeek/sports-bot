# Plan 05 — Reconciliation + Observability + Launch Gate Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Close the loop on the prediction pipeline — fetch actual results post-match, write `reconciliations` rows, compute weekly hit rate, expose admin dashboards for cost + accuracy, run a backtest harness against Cricsheet history that gates launch, and publish a runbook for the go/no-go decision.

**Architecture:** Result Reconciler is a scheduled job that scans completed matches without reconciliation rows, fetches the actual scorecard via CricAPI, compares to the prediction's stored winner, and writes a row. A nightly aggregator computes `hit_rate_weekly`. A FastAPI admin router (gated by an `ADMIN_KEY` header) exposes JSON endpoints for cost-per-day, hit-rate-per-bucket, and predictions log. Backtest harness is a CLI that replays Cricsheet matches through the Plan 02 prompt + LLM Router, records hit rate on a holdout, and prints pass/fail against the launch gate.

**Tech Stack:** Python, SQLAlchemy, FastAPI, structlog, optionally Click for the CLI.

**Source spec:** [`docs/superpowers/specs/2026-04-25-sports-intelligence-bot-prd.md`](../specs/2026-04-25-sports-intelligence-bot-prd.md)
**Prerequisites:** Plans 01–04 complete.

---

## File structure added

```
src/sportsbot/
├── reconcile/
│   ├── __init__.py
│   ├── job.py                # post-match scorecard fetch + write reconciliation
│   └── weekly.py             # weekly aggregation
├── jobs/
│   └── publish_scorecard.py  # weekly free-tier hit-rate broadcast
├── admin/
│   ├── __init__.py
│   └── routes.py             # /admin/cost, /admin/hit-rate, /admin/predictions
└── backtest/
    ├── __init__.py
    ├── runner.py             # replay engine
    └── cli.py                # `python -m sportsbot.backtest.cli --sport cricket --since 2025-01-01`
docs/runbooks/
└── launch-gate.md            # go/no-go runbook
tests/
├── unit/
│   ├── test_reconcile_diff.py
│   └── test_backtest_runner.py
└── integration/
    ├── test_reconcile_job.py
    ├── test_weekly_aggregation.py
    └── test_admin_routes.py
```

---

# Phase 1 — Result Reconciler

### Task 5.1: Reconcile diff helper (pure function)

**Files:**
- Create: `src/sportsbot/reconcile/__init__.py`
- Create: `src/sportsbot/reconcile/job.py`
- Create: `tests/unit/test_reconcile_diff.py`

- [ ] **Step 1: Test the pure diff function**

Create `tests/unit/test_reconcile_diff.py`:

```python
from sportsbot.reconcile.job import is_hit


def test_winner_match_is_hit():
    assert is_hit(predicted="Mumbai Indians", actual="Mumbai Indians") is True


def test_winner_mismatch_is_miss():
    assert is_hit(predicted="Mumbai Indians", actual="Chennai Super Kings") is False


def test_no_result_is_miss():
    assert is_hit(predicted="Mumbai Indians", actual=None) is False


def test_case_and_whitespace_normalized():
    assert is_hit(predicted="  Mumbai Indians ", actual="MUMBAI INDIANS") is True
```

- [ ] **Step 2: Implement skeleton + diff**

```bash
mkdir -p src/sportsbot/reconcile
touch src/sportsbot/reconcile/__init__.py
```

Create `src/sportsbot/reconcile/job.py`:

```python
from datetime import datetime, timezone
from uuid import uuid4

from sqlalchemy import select
from sqlalchemy.dialects.postgresql import insert as pg_insert

from sportsbot.config import get_settings
from sportsbot.db.models import (
    Match, MatchStatus, Prediction, PredictionStatus, Reconciliation, Sport,
)
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger
from sportsbot.providers.cricapi.client import CricApiClient

log = get_logger(__name__)


def is_hit(predicted: str | None, actual: str | None) -> bool:
    if not predicted or not actual:
        return False
    return predicted.strip().casefold() == actual.strip().casefold()


async def reconcile_completed_matches() -> int:
    """For matches whose start_time was >4h ago and which lack a Reconciliation row, fetch result and write."""
    settings = get_settings()
    now = datetime.now(timezone.utc)
    cutoff = now.replace(microsecond=0)
    written = 0

    async with session_scope() as session:
        # Find predictions for matches whose start_time was >4h ago and no reconciliation yet
        from sqlalchemy import and_, exists
        recon_exists = (
            select(Reconciliation.id).where(Reconciliation.prediction_id == Prediction.id).exists()
        )
        res = await session.execute(
            select(Prediction, Match)
            .join(Match, Match.id == Prediction.match_id)
            .where(
                and_(
                    Match.start_time < cutoff,
                    Prediction.status.in_([PredictionStatus.READY, PredictionStatus.UPDATED]),
                    ~recon_exists,
                )
            )
        )
        rows = res.all()

        if not rows:
            log.info("reconcile.no_pending")
            return 0

        cricket_rows = [(p, m) for p, m in rows if m.sport == Sport.CRICKET]
        client = CricApiClient(api_key=settings.cricapi_api_key, base_url=settings.cricapi_base_url)
        try:
            for pred, match in cricket_rows:
                try:
                    sc = await client.get_scorecard(match_id=match.provider_id)
                except Exception as exc:
                    log.warning("reconcile.fetch_failed", match_id=match.provider_id, error=str(exc))
                    continue

                if not sc.winner:
                    continue
                hit = is_hit(predicted=pred.prediction.get("winner"), actual=sc.winner)
                stmt = pg_insert(Reconciliation).values(
                    id=uuid4(),
                    prediction_id=pred.id,
                    actual_result={
                        "winner": sc.winner,
                        "result_description": sc.result_description,
                    },
                    hit=hit,
                    computed_at=now,
                ).on_conflict_do_nothing(index_elements=["prediction_id"])
                await session.execute(stmt)
                # Mark the match completed
                match.status = MatchStatus.COMPLETED
                written += 1
        finally:
            await client.aclose()

    log.info("reconcile.done", written=written, scanned=len(rows))
    return written
```

- [ ] **Step 3: Run unit test**

```bash
uv run pytest tests/unit/test_reconcile_diff.py -v
```

- [ ] **Step 4: Commit**

```bash
git add src/sportsbot/reconcile/ tests/unit/test_reconcile_diff.py
git commit -m "feat(reconcile): is_hit pure function + scorecard fetch job"
```

---

### Task 5.2: Reconciliation integration test + scheduler wiring

**Files:**
- Create: `tests/integration/test_reconcile_job.py`
- Modify: `src/sportsbot/ingest/scheduler.py`

- [ ] **Step 1: Integration test**

Create `tests/integration/test_reconcile_job.py`:

```python
import json
from datetime import datetime, timedelta, timezone
from pathlib import Path
from uuid import uuid4

import pytest
from httpx import Response
from sqlalchemy import select

from sportsbot.db.models import (
    Match, MatchStatus, Prediction, PredictionStatus,
    Reconciliation, Sport,
)
from sportsbot.reconcile.job import reconcile_completed_matches

FIXTURES = Path(__file__).parent.parent / "fixtures" / "cricapi"


@pytest.mark.asyncio
async def test_reconcile_writes_hit_when_winner_matches(session, respx_mock, monkeypatch):
    payload = json.loads((FIXTURES / "scorecard_sample.json").read_text())
    respx_mock.get("https://api.cricapi.com/v1/match_scorecard").mock(
        return_value=Response(200, json=payload)
    )

    m = Match(
        id=uuid4(), provider_id="abcd-1234-efgh-5678", sport=Sport.CRICKET, league="IPL",
        start_time=datetime.now(timezone.utc) - timedelta(hours=6),
        home="Mumbai Indians", away="Chennai Super Kings", status=MatchStatus.SCHEDULED,
    )
    p = Prediction(
        id=uuid4(), match_id=m.id, sport=Sport.CRICKET, model="x",
        prompt_id="cricket_prematch_v1", prompt_hash="h",
        input_snapshot={}, prediction={"winner": "Mumbai Indians"},
        raw_confidence=0.62, published_confidence=0.62,
        status=PredictionStatus.READY, generated_at=datetime.now(timezone.utc) - timedelta(hours=8),
    )
    session.add_all([m, p])
    await session.flush()

    from sportsbot.db import session as session_module
    monkeypatch.setattr(session_module, "get_sessionmaker",
        lambda: type("M", (), {"__call__": lambda self: _Ctx(session)})())

    n = await reconcile_completed_matches()
    assert n == 1
    rec = (await session.execute(select(Reconciliation).where(Reconciliation.prediction_id == p.id))).scalar_one()
    assert rec.hit is True
    await session.refresh(m)
    assert m.status == MatchStatus.COMPLETED


class _Ctx:
    def __init__(self, s): self._s = s
    async def __aenter__(self): return self._s
    async def __aexit__(self, *_): return False
```

- [ ] **Step 2: Schedule the job (every 30 min)**

Append to `src/sportsbot/ingest/scheduler.py`:

```python
from sportsbot.reconcile.job import reconcile_completed_matches

scheduler.add_job(reconcile_completed_matches, IntervalTrigger(minutes=30),
                  id="reconcile_completed", replace_existing=True)
```

- [ ] **Step 3: Run, commit**

```bash
uv run pytest tests/integration/test_reconcile_job.py -v
git add tests/integration/test_reconcile_job.py src/sportsbot/ingest/scheduler.py
git commit -m "feat(reconcile): scheduler wiring + integration test"
```

---

### Task 5.3: Weekly aggregation

**Files:**
- Create: `src/sportsbot/reconcile/weekly.py`
- Create: `tests/integration/test_weekly_aggregation.py`

- [ ] **Step 1: Implement**

```python
from datetime import datetime, timedelta, timezone

from sqlalchemy import func, select
from sqlalchemy.dialects.postgresql import insert as pg_insert

from sportsbot.db.models import (
    Prediction, Reconciliation, Sport,
)
from sportsbot.db.models import Base  # for HitRateWeekly added below
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger

log = get_logger(__name__)
```

This needs a new ORM model. Append to `src/sportsbot/db/models.py`:

```python
class HitRateWeekly(Base, TimestampedMixin):
    __tablename__ = "hit_rate_weekly"

    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
    sport: Mapped[Sport] = mapped_column(nullable=False)
    iso_year: Mapped[int] = mapped_column(Integer, nullable=False)
    iso_week: Mapped[int] = mapped_column(Integer, nullable=False)
    predictions_count: Mapped[int] = mapped_column(Integer, nullable=False)
    hit_count: Mapped[int] = mapped_column(Integer, nullable=False)
    rate: Mapped[float] = mapped_column(Float, nullable=False)

    __table_args__ = (
        UniqueConstraint("sport", "iso_year", "iso_week", name="uq_hrw_sport_year_week"),
    )
```

Generate migration:

```bash
uv run alembic revision --autogenerate -m "hit rate weekly"
mv migrations/versions/$(ls -t migrations/versions/ | head -1) migrations/versions/0004_hit_rate_weekly.py
uv run alembic upgrade head
```

Now flesh out `src/sportsbot/reconcile/weekly.py`:

```python
from datetime import datetime, timedelta, timezone

from sqlalchemy import func, select
from sqlalchemy.dialects.postgresql import insert as pg_insert

from sportsbot.db.models import (
    HitRateWeekly, Prediction, Reconciliation, Sport,
)
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger

log = get_logger(__name__)


async def recompute_weekly_aggregates(weeks_back: int = 8) -> int:
    now = datetime.now(timezone.utc)
    cutoff = now - timedelta(weeks=weeks_back)
    written = 0

    async with session_scope() as session:
        for sport in (Sport.CRICKET, Sport.FOOTBALL):
            res = await session.execute(
                select(
                    func.extract("isoyear", Reconciliation.computed_at).label("y"),
                    func.extract("week", Reconciliation.computed_at).label("w"),
                    func.count().label("n"),
                    func.sum(func.cast(Reconciliation.hit, type_=func.cast(0, Prediction.raw_confidence.type).type)).label("h"),
                )
                .join(Prediction, Reconciliation.prediction_id == Prediction.id)
                .where(Prediction.sport == sport, Reconciliation.computed_at >= cutoff)
                .group_by("y", "w")
            )
            for y, w, n, h in res:
                if not n:
                    continue
                rate = float(h or 0) / float(n)
                stmt = pg_insert(HitRateWeekly).values(
                    sport=sport, iso_year=int(y), iso_week=int(w),
                    predictions_count=int(n), hit_count=int(h or 0), rate=rate,
                ).on_conflict_do_update(
                    index_elements=["sport", "iso_year", "iso_week"],
                    set_={"predictions_count": int(n), "hit_count": int(h or 0), "rate": rate},
                )
                await session.execute(stmt)
                written += 1

    log.info("hit_rate.weekly.done", weeks_written=written)
    return written
```

Schedule it (Mondays 03:00 UTC). Append to `scheduler.py`:

```python
from sportsbot.reconcile.weekly import recompute_weekly_aggregates
scheduler.add_job(recompute_weekly_aggregates, CronTrigger(day_of_week="mon", hour=3, minute=0),
                  id="hit_rate_weekly", replace_existing=True)
```

- [ ] **Step 2: Test, commit**

Create `tests/integration/test_weekly_aggregation.py` — seed reconciliations for two ISO weeks, run, verify two rows in `hit_rate_weekly`.

```bash
uv run pytest tests/integration/test_weekly_aggregation.py -v
git add src/sportsbot/db/models.py migrations/versions/0004_hit_rate_weekly.py src/sportsbot/reconcile/weekly.py src/sportsbot/ingest/scheduler.py tests/integration/test_weekly_aggregation.py
git commit -m "feat(reconcile): weekly hit-rate aggregator + table"
```

---

# Phase 2 — Weekly scorecard publish

### Task 5.4: Free-tier weekly scorecard broadcast

**Files:**
- Create: `src/sportsbot/jobs/publish_scorecard.py`

- [ ] **Step 1: Implement**

```python
from datetime import datetime, timezone

from sqlalchemy import desc, select

from sportsbot.bot.runtime import get_bot
from sportsbot.config import get_settings
from sportsbot.db.models import HitRateWeekly, Sport, User
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger

log = get_logger(__name__)


async def publish_weekly_scorecard() -> int:
    s = get_settings()
    if not s.telegram_bot_token:
        log.warning("scorecard.skip", reason="no telegram token")
        return 0
    bot = get_bot()
    now = datetime.now(timezone.utc)
    sent = 0

    async with session_scope() as session:
        # Latest week per sport
        cricket = (await session.execute(
            select(HitRateWeekly).where(HitRateWeekly.sport == Sport.CRICKET)
            .order_by(desc(HitRateWeekly.iso_year), desc(HitRateWeekly.iso_week)).limit(1)
        )).scalar_one_or_none()
        football = (await session.execute(
            select(HitRateWeekly).where(HitRateWeekly.sport == Sport.FOOTBALL)
            .order_by(desc(HitRateWeekly.iso_year), desc(HitRateWeekly.iso_week)).limit(1)
        )).scalar_one_or_none()

        lines = ["*Weekly hit\\-rate scorecard*"]
        if cricket:
            lines.append(f"🏏 Cricket: {int(round(cricket.rate*100))}% across {cricket.predictions_count} picks")
        if football:
            lines.append(f"⚽ Football: {int(round(football.rate*100))}% across {football.predictions_count} picks")
        if len(lines) == 1:
            log.info("scorecard.empty"); return 0

        body = "\n".join(lines)
        users = (await session.execute(select(User))).scalars().all()
        for u in users:
            try:
                await bot.send_message(u.telegram_id, body)
                sent += 1
            except Exception as exc:
                log.warning("scorecard.send_failed", telegram_id=u.telegram_id, error=str(exc))

    log.info("scorecard.done", sent=sent)
    return sent
```

Schedule (Mondays 12:00 UTC, after aggregation). Append to scheduler:

```python
from sportsbot.jobs.publish_scorecard import publish_weekly_scorecard
scheduler.add_job(publish_weekly_scorecard, CronTrigger(day_of_week="mon", hour=12, minute=0),
                  id="weekly_scorecard", replace_existing=True)
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/jobs/publish_scorecard.py src/sportsbot/ingest/scheduler.py
git commit -m "feat(jobs): weekly scorecard broadcast to all users (Mon 12:00 UTC)"
```

---

# Phase 3 — Admin observability

### Task 5.5: Admin routes (cost, hit-rate, predictions)

**Files:**
- Create: `src/sportsbot/admin/__init__.py`
- Create: `src/sportsbot/admin/routes.py`
- Modify: `src/sportsbot/app.py` (include router)
- Create: `tests/integration/test_admin_routes.py`

- [ ] **Step 1: Add ADMIN_KEY to config**

Add to `.env.example`:

```
ADMIN_KEY=
```

Add field to `Settings`:

```python
    admin_key: str | None = None
```

- [ ] **Step 2: Implement routes**

```bash
mkdir -p src/sportsbot/admin
touch src/sportsbot/admin/__init__.py
```

Create `src/sportsbot/admin/routes.py`:

```python
from datetime import datetime, timedelta, timezone

from fastapi import APIRouter, Depends, Header, HTTPException
from sqlalchemy import desc, func, select

from sportsbot.config import get_settings
from sportsbot.db.models import HitRateWeekly, LlmCost, Prediction, Sport
from sportsbot.db.session import get_sessionmaker

router = APIRouter(prefix="/admin")


def require_admin(x_admin_key: str = Header(default="")) -> None:
    s = get_settings()
    if not s.admin_key or x_admin_key != s.admin_key:
        raise HTTPException(401, "unauthorized")


@router.get("/cost", dependencies=[Depends(require_admin)])
async def cost_dashboard(days: int = 30):
    cutoff = datetime.now(timezone.utc) - timedelta(days=days)
    maker = get_sessionmaker()
    async with maker() as session:
        res = await session.execute(
            select(
                func.date_trunc("day", LlmCost.occurred_at).label("day"),
                LlmCost.command,
                func.sum(LlmCost.cost_usd).label("usd"),
                func.count().label("calls"),
            )
            .where(LlmCost.occurred_at >= cutoff)
            .group_by("day", LlmCost.command)
            .order_by(desc("day"))
        )
        return [
            {"day": d.isoformat(), "command": cmd, "usd": float(usd or 0), "calls": int(calls)}
            for d, cmd, usd, calls in res
        ]


@router.get("/hit-rate", dependencies=[Depends(require_admin)])
async def hit_rate_recent():
    maker = get_sessionmaker()
    async with maker() as session:
        res = await session.execute(
            select(HitRateWeekly).order_by(
                desc(HitRateWeekly.iso_year), desc(HitRateWeekly.iso_week)
            ).limit(20)
        )
        return [
            {"sport": r.sport.value, "iso_year": r.iso_year, "iso_week": r.iso_week,
             "rate": r.rate, "predictions_count": r.predictions_count, "hit_count": r.hit_count}
            for r in res.scalars()
        ]


@router.get("/predictions", dependencies=[Depends(require_admin)])
async def recent_predictions(limit: int = 50, sport: str | None = None):
    maker = get_sessionmaker()
    async with maker() as session:
        stmt = select(Prediction).order_by(desc(Prediction.generated_at)).limit(limit)
        if sport:
            stmt = stmt.where(Prediction.sport == Sport(sport))
        res = await session.execute(stmt)
        return [
            {
                "id": str(p.id),
                "match_id": str(p.match_id),
                "sport": p.sport.value,
                "model": p.model,
                "raw_confidence": p.raw_confidence,
                "published_confidence": p.published_confidence,
                "winner": p.prediction.get("winner"),
                "status": p.status.value,
                "generated_at": p.generated_at.isoformat(),
            }
            for p in res.scalars()
        ]
```

- [ ] **Step 3: Wire router**

In `src/sportsbot/app.py`, after webhook router:

```python
from sportsbot.admin.routes import router as admin_router
app.include_router(admin_router)
```

- [ ] **Step 4: Test**

Create `tests/integration/test_admin_routes.py`:

```python
import pytest
from httpx import ASGITransport, AsyncClient

from sportsbot.app import create_app


@pytest.mark.asyncio
async def test_admin_requires_key(monkeypatch):
    monkeypatch.setenv("ADMIN_KEY", "letmein")
    app = create_app()
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        r = await c.get("/admin/cost")
    assert r.status_code == 401


@pytest.mark.asyncio
async def test_admin_with_correct_key_passes(monkeypatch):
    monkeypatch.setenv("ADMIN_KEY", "letmein")
    app = create_app()
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        r = await c.get("/admin/cost", headers={"X-Admin-Key": "letmein"})
    assert r.status_code == 200
```

- [ ] **Step 5: Commit**

```bash
uv run pytest tests/integration/test_admin_routes.py -v
git add src/sportsbot/admin/ src/sportsbot/app.py src/sportsbot/config.py .env.example tests/integration/test_admin_routes.py
git commit -m "feat(admin): /admin/cost, /admin/hit-rate, /admin/predictions with ADMIN_KEY auth"
```

---

# Phase 4 — Backtest harness

### Task 5.6: Backtest runner

**Files:**
- Create: `src/sportsbot/backtest/__init__.py`
- Create: `src/sportsbot/backtest/runner.py`
- Create: `src/sportsbot/backtest/cli.py`
- Create: `tests/unit/test_backtest_runner.py`

- [ ] **Step 1: Implement runner**

```bash
mkdir -p src/sportsbot/backtest
touch src/sportsbot/backtest/__init__.py
```

Create `src/sportsbot/backtest/runner.py`:

```python
import json
from dataclasses import dataclass
from datetime import date, datetime
from pathlib import Path
from typing import Iterable

from sportsbot.llm.openai_client import OpenAIAdapter
from sportsbot.llm.router import LlmRouter
from sportsbot.llm.anthropic_client import AnthropicAdapter
from sportsbot.logging_ import get_logger
from sportsbot.prompts.registry import render
from sportsbot.providers.cricsheet.loader import compute_team_form

log = get_logger(__name__)


@dataclass
class BacktestResult:
    sport: str
    n: int
    hits: int
    rate: float
    sample: list[dict]


def _iter_cricsheet_matches(archive_dir: Path, since: date | None) -> Iterable[dict]:
    for path in archive_dir.glob("*.json"):
        try:
            data = json.loads(path.read_text())
        except (OSError, json.JSONDecodeError):
            continue
        info = data.get("info", {})
        dates = info.get("dates", [])
        if not dates:
            continue
        try:
            d = date.fromisoformat(dates[0])
        except ValueError:
            continue
        if since and d < since:
            continue
        if not info.get("teams") or not info.get("outcome", {}).get("winner"):
            continue
        yield {"date": d, "info": info}


async def run_cricket_backtest(
    archive_dir: Path,
    since: date,
    limit: int = 100,
    router: LlmRouter | None = None,
) -> BacktestResult:
    router = router or LlmRouter(primary=OpenAIAdapter(), fallback=AnthropicAdapter())
    n = hits = 0
    sample: list[dict] = []

    matches = list(_iter_cricsheet_matches(archive_dir, since))[:limit]
    for m in matches:
        info = m["info"]
        teams = info["teams"]
        winner = info["outcome"]["winner"]
        home, away = teams[0], teams[1]

        ctx = {
            "match": {
                "format": "T20", "league": "backtest",
                "venue": info.get("venue"),
                "start_time_iso": datetime.combine(m["date"], datetime.min.time()).isoformat(),
                "home": home, "away": away,
            },
            "lineup": None,
            "form": {
                "home_last5": compute_team_form(archive_dir, home, as_of=m["date"]),
                "away_last5": compute_team_form(archive_dir, away, as_of=m["date"]),
            },
            "h2h": None,
            "venue": None,
        }
        prompt = render("cricket_prematch_v1", ctx)
        result = await router.predict(prompt)
        n += 1
        if result.parsed.winner.strip().casefold() == winner.strip().casefold():
            hits += 1
        if len(sample) < 5:
            sample.append({"home": home, "away": away, "predicted": result.parsed.winner, "actual": winner})

    rate = hits / n if n else 0.0
    return BacktestResult(sport="cricket", n=n, hits=hits, rate=rate, sample=sample)
```

- [ ] **Step 2: Unit test (mocked router)**

Create `tests/unit/test_backtest_runner.py`:

```python
import json
from datetime import date
from pathlib import Path
from unittest.mock import AsyncMock

import pytest

from sportsbot.backtest.runner import run_cricket_backtest
from sportsbot.llm.openai_client import LlmResult
from sportsbot.llm.schemas import KeyPlayer, PredictionResponse


@pytest.mark.asyncio
async def test_runner_counts_hits_and_misses(tmp_path: Path):
    samples = [
        {"info": {"dates": ["2025-04-15"], "teams": ["A", "B"], "outcome": {"winner": "A"}}},
        {"info": {"dates": ["2025-04-16"], "teams": ["C", "D"], "outcome": {"winner": "C"}}},
    ]
    for i, s in enumerate(samples):
        (tmp_path / f"{i}.json").write_text(json.dumps(s))

    router = AsyncMock()
    router.predict.side_effect = [
        LlmResult(parsed=PredictionResponse(
            winner="A", confidence=0.6, headline="x", reasoning="y",
            key_players=[KeyPlayer(name="a", team="A", role="bat", rationale="r")],
        ), model="gpt-4o-mini", tokens_in=100, tokens_out=20),
        LlmResult(parsed=PredictionResponse(
            winner="D", confidence=0.6, headline="x", reasoning="y",
            key_players=[KeyPlayer(name="d", team="D", role="bat", rationale="r")],
        ), model="gpt-4o-mini", tokens_in=100, tokens_out=20),
    ]
    res = await run_cricket_backtest(tmp_path, since=date(2025, 1, 1), limit=10, router=router)
    assert res.n == 2
    assert res.hits == 1
    assert res.rate == 0.5
```

- [ ] **Step 3: CLI**

Create `src/sportsbot/backtest/cli.py`:

```python
import argparse
import asyncio
from datetime import date
from pathlib import Path

from sportsbot.backtest.runner import run_cricket_backtest
from sportsbot.logging_ import configure_logging, get_logger


def main() -> int:
    configure_logging()
    log = get_logger(__name__)

    parser = argparse.ArgumentParser()
    parser.add_argument("--archive", default="data/cricsheet")
    parser.add_argument("--since", default="2025-01-01")
    parser.add_argument("--limit", type=int, default=100)
    parser.add_argument("--gate", type=float, default=0.55, help="Pass threshold for hit rate")
    args = parser.parse_args()

    res = asyncio.run(run_cricket_backtest(
        Path(args.archive), since=date.fromisoformat(args.since), limit=args.limit,
    ))
    log.info("backtest.complete", n=res.n, hits=res.hits, rate=res.rate, sample=res.sample)
    if res.rate >= args.gate:
        log.info("backtest.gate.pass", gate=args.gate)
        return 0
    log.error("backtest.gate.fail", gate=args.gate, rate=res.rate)
    return 2


if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 4: Run**

```bash
uv run pytest tests/unit/test_backtest_runner.py -v
git add src/sportsbot/backtest/ tests/unit/test_backtest_runner.py
git commit -m "feat(backtest): cricket replay runner + CLI with gate threshold"
```

---

# Phase 5 — Launch gate runbook

### Task 5.7: Launch gate document

**Files:**
- Create: `docs/runbooks/launch-gate.md`

```bash
mkdir -p docs/runbooks
```

Write `docs/runbooks/launch-gate.md`:

```markdown
# Launch Gate Runbook (v1 MVP — Cricket India)

This is the go/no-go checklist run before flipping the bot to public availability.

## Pre-flight (must be 100%)

1. [ ] All four pre-flight docs signed in `docs/preflight/` (Plan 01 Phase 0).
2. [ ] All 5 prior plans complete (`plan-01-complete` through `plan-05-complete` tags exist).
3. [ ] CI green on `main` for the last 3 commits.

## Quality gate

Run:

```bash
uv run python -m sportsbot.backtest.cli --archive data/cricsheet --since 2024-01-01 --limit 200 --gate 0.55
```

Expected: exit 0, hit rate ≥0.55 across ≥100 backtested matches. Log the actual rate and sample.

## Live smoke

With production env vars in `.env.production` and bot pointed at production Telegram token + production CricAPI key:

1. [ ] `docker compose --env-file .env.production up -d`
2. [ ] `uv run alembic upgrade head`
3. [ ] Wait one full T-2h cycle. Confirm at least one `predictions` row.
4. [ ] Send `/start`, complete onboarding, send `/today`. Confirm response.
5. [ ] Subscribe via Stripe test mode using a test card. Confirm webhook fires and `subscriptions` row appears.
6. [ ] Trigger trial-end on a test user with `trial_ends_at = now + 12h`; verify nudge sent.

## Distribution gate

7. [ ] At least 2 of 4 distribution channels in `docs/preflight/distribution.md` are committed or live.
8. [ ] Launch announcement scheduled for first-mentioned channel.

## Legal gate

9. [ ] India counsel review of `docs/preflight/positioning.md` complete.
10. [ ] Copy on `/start` reviewed: no betting language for cricket; ToS link present.

## Observability gate

11. [ ] Sentry DSN populated and a deliberate test exception verified.
12. [ ] Daily cost alert configured (manual cron over `/admin/cost` initially) with threshold = 1.5× modeled cost from `unit-economics.md`.
13. [ ] At least one full `/admin/hit-rate` snapshot has been recorded post-`reconcile_completed_matches` run.

## Sign-off

Owner: ______________
Date:  ______________
Decision: GO / NO-GO

If NO-GO, list blockers and target date for next gate run.
```

Commit:

```bash
git add docs/runbooks/launch-gate.md
git commit -m "docs(runbooks): launch gate go/no-go checklist"
```

---

### Task 5.8: Final verification + tag

```bash
uv run ruff check . && uv run mypy src && uv run pytest
git tag plan-05-complete
```

---

## Exit criteria for Plan 05

- [ ] `reconcile_completed_matches` populates `reconciliations` for every completed match within 30 min of match end.
- [ ] `hit_rate_weekly` table populated; `recompute_weekly_aggregates` idempotent.
- [ ] Weekly scorecard broadcast send-tested without rate-limit issues (Telegram allows ~30 msg/sec; throttle if user count >2K).
- [ ] `/admin/cost`, `/admin/hit-rate`, `/admin/predictions` all return data and require ADMIN_KEY.
- [ ] Backtest CLI runs against ≥100 cricket matches and reports a number, with exit code matching the gate.
- [ ] `docs/runbooks/launch-gate.md` reviewed and ownable by a named operator.

## What Plan 06 inherits

- Reconciler ready to extend to football (just add API-Football scorecard fetch branch).
- Scorecard broadcast already covers both sports.
- Admin dashboards already aggregate by `sport`.
- Backtest runner abstracts cricket-specific logic; football replay needs an API-Football historical adapter or a separate dataset.
