# Plan 06 — Football v1.1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add football coverage on top of the cricket-only v1 MVP. Wire API-Football as a second data provider, generate football pre-match predictions, surface bet-language framing for users in regulated geos with CLV tracking, broadcast scorecards alongside cricket, and add the football SKUs to billing.

**Architecture:** API-Football mirrors the CricAPI provider pattern from Plan 01 (typed schemas, retry wrapper, async client). A new ingestor module reuses the same scheduler, writing to the same `matches` and `raw_data` tables. A `football_prematch_v1` Jinja prompt template feeds into the existing `LlmRouter`. The framing layer from Plan 03 already supports hard-tipster output for football in regulated geos — Plan 06 adds the actual hard-tone reply formatter and a CLV column on `predictions` populated at pick generation and reconciled at match start.

**Tech Stack:** Same as prior plans: Python 3.12, httpx, SQLAlchemy, Jinja2. No new heavy dependencies.

**Source spec:** [`docs/superpowers/specs/2026-04-25-sports-intelligence-bot-prd.md`](../specs/2026-04-25-sports-intelligence-bot-prd.md)
**Prerequisites:** Plans 01–05 complete. Football-specific Stripe Price IDs provisioned per Plan 04 catalog.

---

## File structure added

```
src/sportsbot/
├── providers/
│   └── apifootball/
│       ├── __init__.py
│       ├── client.py
│       ├── schemas.py
│       └── rate_limit.py        # near-identical wrapper to cricapi/rate_limit
├── ingest/
│   ├── football_fixtures.py
│   ├── football_context.py      # form, H2H, injury, odds (closing-line snapshot)
│   └── football_lineup.py
├── prompts/templates/
│   └── football_prematch_v1.jinja
├── prompts/
│   └── builder.py               # MODIFIED — add build_football_context
├── predict/
│   └── worker.py                # MODIFIED — football branch + CLV opening odds capture
├── reconcile/
│   └── job.py                   # MODIFIED — football scorecard fetch via API-Football
├── bot/
│   └── replies.py               # MODIFIED — hard-tipster formatter with units + CLV badge
└── db/
    └── models.py                # MODIFIED — Prediction.opening_odds, closing_odds (nullable)
migrations/versions/0005_football_clv.py
data/leagues_football.yml         # league IDs + display names
tests/
├── unit/
│   ├── test_apifootball_schemas.py
│   ├── test_football_context.py
│   ├── test_football_replies_hard.py
│   └── test_clv_compute.py
└── integration/
    ├── test_apifootball_client.py
    ├── test_football_fixtures_ingest.py
    └── test_football_prediction_worker.py
fixtures/apifootball/             # recorded JSON
```

---

# Phase 1 — API-Football provider

### Task 6.1: API-Football schemas + client

**Files:**
- Create: `src/sportsbot/providers/apifootball/{__init__.py, schemas.py, rate_limit.py, client.py}`
- Create: `tests/fixtures/apifootball/{fixtures_sample.json, lineup_sample.json, scorecard_sample.json, odds_sample.json}`
- Create: `tests/unit/test_apifootball_schemas.py`
- Create: `tests/integration/test_apifootball_client.py`

- [ ] **Step 1: Add config**

Append to `.env.example`:

```
APIFOOTBALL_API_KEY=
APIFOOTBALL_BASE_URL=https://v3.football.api-sports.io
```

Append to `Settings`:

```python
    apifootball_api_key: str | None = None
    apifootball_base_url: str = "https://v3.football.api-sports.io"
```

- [ ] **Step 2: Recorded fixtures**

Create `tests/fixtures/apifootball/fixtures_sample.json`:

```json
{
  "response": [
    {
      "fixture": {
        "id": 5550001,
        "date": "2026-04-30T14:00:00+00:00",
        "venue": {"name": "Emirates Stadium"},
        "status": {"short": "NS"}
      },
      "league": {"id": 39, "name": "Premier League", "season": 2025},
      "teams": {
        "home": {"id": 42, "name": "Arsenal"},
        "away": {"id": 49, "name": "Chelsea"}
      }
    }
  ]
}
```

Create `tests/fixtures/apifootball/lineup_sample.json`:

```json
{
  "response": [
    {"team": {"id": 42, "name": "Arsenal"}, "startXI": [{"player": {"name": "Saka"}}, {"player": {"name": "Saliba"}}]},
    {"team": {"id": 49, "name": "Chelsea"}, "startXI": [{"player": {"name": "Palmer"}}, {"player": {"name": "Caicedo"}}]}
  ]
}
```

Create `tests/fixtures/apifootball/odds_sample.json`:

```json
{
  "response": [
    {
      "fixture": {"id": 5550001},
      "bookmakers": [
        {"name": "Bet365", "bets": [
          {"name": "Match Winner", "values": [
            {"value": "Home", "odd": "2.10"},
            {"value": "Draw", "odd": "3.40"},
            {"value": "Away", "odd": "3.20"}
          ]}
        ]}
      ]
    }
  ]
}
```

Create `tests/fixtures/apifootball/scorecard_sample.json`:

```json
{
  "response": [
    {
      "fixture": {"id": 5550001, "status": {"short": "FT"}},
      "teams": {"home": {"name": "Arsenal", "winner": true},
                "away": {"name": "Chelsea", "winner": false}},
      "goals": {"home": 2, "away": 1}
    }
  ]
}
```

- [ ] **Step 3: Schemas**

Create `src/sportsbot/providers/apifootball/__init__.py` (empty), then `schemas.py`:

```python
from datetime import datetime
from pydantic import BaseModel, ConfigDict, Field


class _Allow(BaseModel):
    model_config = ConfigDict(extra="allow")


class FootballTeam(_Allow):
    id: int
    name: str
    winner: bool | None = None


class FootballFixtureFixture(_Allow):
    id: int
    date: datetime
    venue_name: str | None = Field(default=None, alias="venue.name")  # noqa: not actually nested; we'll handle in builder
    status_short: str | None = None


class FootballFixture(_Allow):
    fixture: dict
    league: dict
    teams: dict


class FootballEnvelope(_Allow):
    response: list


class FootballOddsEnvelope(_Allow):
    response: list[dict]
```

> Note: API-Football's nested response shapes don't map cleanly to Pydantic's alias paths; we accept loose `dict` here and project in the client/builder. This is intentional — the schema validates the envelope, the client extracts into typed primitives.

- [ ] **Step 4: Rate limiter**

Copy `src/sportsbot/providers/cricapi/rate_limit.py` → `src/sportsbot/providers/apifootball/rate_limit.py`. Same retry semantics; just keeps modules separate to allow per-provider tuning later.

- [ ] **Step 5: Client + tests**

Create `src/sportsbot/providers/apifootball/client.py`:

```python
import httpx

from sportsbot.config import get_settings
from sportsbot.providers.apifootball.rate_limit import retrying_request


class ApiFootballClient:
    def __init__(self, api_key: str | None = None, base_url: str | None = None, timeout_s: float = 15.0):
        s = get_settings()
        self._api_key = api_key or s.apifootball_api_key
        if not self._api_key:
            raise RuntimeError("APIFOOTBALL_API_KEY not set")
        self._base_url = (base_url or s.apifootball_base_url).rstrip("/")
        self._client = httpx.AsyncClient(
            timeout=timeout_s,
            headers={"x-apisports-key": self._api_key},
        )

    async def aclose(self) -> None:
        await self._client.aclose()

    async def _get(self, path: str, **params) -> dict:
        url = f"{self._base_url}{path}"
        params = {k: v for k, v in params.items() if v is not None}
        resp = await retrying_request(self._client, "GET", url, params=params)
        resp.raise_for_status()
        return resp.json()

    async def list_fixtures(self, league_id: int, season: int, next_count: int = 20) -> list[dict]:
        data = await self._get("/fixtures", league=league_id, season=season, next=next_count)
        return data.get("response", [])

    async def get_lineup(self, fixture_id: int) -> list[dict]:
        data = await self._get("/fixtures/lineups", fixture=fixture_id)
        return data.get("response", [])

    async def get_odds(self, fixture_id: int) -> list[dict]:
        data = await self._get("/odds", fixture=fixture_id)
        return data.get("response", [])

    async def get_result(self, fixture_id: int) -> dict | None:
        data = await self._get("/fixtures", id=fixture_id)
        rows = data.get("response", [])
        return rows[0] if rows else None
```

Create `tests/unit/test_apifootball_schemas.py` and `tests/integration/test_apifootball_client.py` mirroring the cricapi structure (load fixture JSON, mock with respx, assert decoded shapes).

- [ ] **Step 6: Commit**

```bash
uv run pytest tests/unit/test_apifootball_schemas.py tests/integration/test_apifootball_client.py -v
git add src/sportsbot/providers/apifootball/ tests/fixtures/apifootball/ tests/unit/test_apifootball_schemas.py tests/integration/test_apifootball_client.py .env.example src/sportsbot/config.py
git commit -m "feat(providers): API-Football async client + schemas + rate-limiter"
```

---

# Phase 2 — Football ingestion

### Task 6.2: leagues config

**Files:**
- Create: `data/leagues_football.yml`

```yaml
- id: 39
  name: Premier League
  country: England
  season: 2025
- id: 140
  name: La Liga
  country: Spain
  season: 2025
- id: 78
  name: Bundesliga
  country: Germany
  season: 2025
- id: 135
  name: Serie A
  country: Italy
  season: 2025
- id: 61
  name: Ligue 1
  country: France
  season: 2025
- id: 2
  name: UEFA Champions League
  country: Europe
  season: 2025
```

Commit:

```bash
git add data/leagues_football.yml
git commit -m "feat(football): top-5 league config + UCL"
```

---

### Task 6.3: Football fixtures ingestion

**Files:**
- Create: `src/sportsbot/ingest/football_fixtures.py`
- Create: `tests/integration/test_football_fixtures_ingest.py`
- Modify: `src/sportsbot/ingest/scheduler.py`

- [ ] **Step 1: Implement**

Create `src/sportsbot/ingest/football_fixtures.py`:

```python
from datetime import datetime, timedelta, timezone
from pathlib import Path

import yaml
from sqlalchemy.dialects.postgresql import insert as pg_insert

from sportsbot.db.models import Match, MatchStatus, Sport
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger
from sportsbot.providers.apifootball.client import ApiFootballClient

log = get_logger(__name__)
_LEAGUES_PATH = Path("data/leagues_football.yml")


async def ingest_football_fixtures() -> int:
    if not _LEAGUES_PATH.exists():
        log.warning("football.leagues.missing")
        return 0
    leagues = yaml.safe_load(_LEAGUES_PATH.read_text()) or []
    now = datetime.now(timezone.utc)
    window_end = now + timedelta(hours=72)
    written = 0

    client = ApiFootballClient()
    try:
        async with session_scope() as session:
            for cfg in leagues:
                fixtures = await client.list_fixtures(league_id=cfg["id"], season=cfg["season"], next_count=30)
                for f in fixtures:
                    fx = f.get("fixture", {})
                    teams = f.get("teams", {})
                    league = f.get("league", {})
                    fid = fx.get("id")
                    iso = fx.get("date")
                    if not fid or not iso:
                        continue
                    start = datetime.fromisoformat(iso.replace("Z", "+00:00"))
                    if start < now or start > window_end:
                        continue

                    stmt = pg_insert(Match).values(
                        provider_id=str(fid),
                        sport=Sport.FOOTBALL,
                        league=league.get("name", "unknown"),
                        start_time=start,
                        home=teams.get("home", {}).get("name", "?"),
                        away=teams.get("away", {}).get("name", "?"),
                        venue=fx.get("venue", {}).get("name"),
                        status=MatchStatus.SCHEDULED,
                    )
                    stmt = stmt.on_conflict_do_update(
                        index_elements=["provider_id", "sport"],
                        set_={"start_time": stmt.excluded.start_time, "venue": stmt.excluded.venue},
                    )
                    await session.execute(stmt)
                    written += 1
    finally:
        await client.aclose()

    log.info("football.fixtures.done", written=written)
    return written
```

- [ ] **Step 2: Test (mirror cricket fixtures test, mock httpx)**

- [ ] **Step 3: Schedule**

Append to `src/sportsbot/ingest/scheduler.py`:

```python
from sportsbot.ingest.football_fixtures import ingest_football_fixtures
scheduler.add_job(ingest_football_fixtures, IntervalTrigger(hours=2),
                  id="football_fixtures", replace_existing=True)
```

- [ ] **Step 4: Commit**

```bash
uv run pytest tests/integration/test_football_fixtures_ingest.py -v
git add src/sportsbot/ingest/football_fixtures.py tests/integration/test_football_fixtures_ingest.py src/sportsbot/ingest/scheduler.py
git commit -m "feat(ingest): football fixtures job (T-72h, every 2h, multi-league)"
```

---

### Task 6.4: Football context (form, lineups, odds)

**Files:**
- Create: `src/sportsbot/ingest/football_context.py`
- Create: `src/sportsbot/ingest/football_lineup.py`
- Modify: `src/sportsbot/db/models.py` — add new RawDataKind values

- [ ] **Step 1: Add new enum values**

Append to `RawDataKind` in `models.py`:

```python
    ODDS_OPEN = "odds_open"
    ODDS_CLOSE = "odds_close"
```

(No migration needed — Postgres will accept new enum values via Alembic if defined as Python StrEnum mapping to strings; if you used a true PG enum type, run `ALTER TYPE rawdatakind ADD VALUE 'odds_open'` etc. via a migration. Default the column to text-as-enum to avoid the rebuild.)

- [ ] **Step 2: Implement context fetcher**

Create `src/sportsbot/ingest/football_context.py`:

```python
from datetime import datetime, timedelta, timezone

from sqlalchemy import select

from sportsbot.db.models import Match, MatchStatus, RawData, RawDataKind, Sport
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger
from sportsbot.providers.apifootball.client import ApiFootballClient

log = get_logger(__name__)


async def ingest_football_context() -> int:
    """T-6h to T-2h: capture opening-line odds (CLV baseline) and any pre-match data we can pull."""
    now = datetime.now(timezone.utc)
    window_lo = now + timedelta(hours=2)
    window_hi = now + timedelta(hours=8)
    written = 0

    client = ApiFootballClient()
    try:
        async with session_scope() as session:
            res = await session.execute(
                select(Match).where(
                    Match.sport == Sport.FOOTBALL,
                    Match.status == MatchStatus.SCHEDULED,
                    Match.start_time >= window_lo, Match.start_time <= window_hi,
                )
            )
            matches = res.scalars().all()
            for m in matches:
                # Opening odds: only write once per match (idempotent on (match_id, kind, fetched_at))
                exists_q = await session.execute(
                    select(RawData).where(RawData.match_id == m.id, RawData.kind == RawDataKind.ODDS_OPEN).limit(1)
                )
                if exists_q.scalar_one_or_none() is not None:
                    continue
                try:
                    odds_rows = await client.get_odds(int(m.provider_id))
                except Exception as exc:
                    log.warning("football.odds.fetch_failed", match_id=m.provider_id, error=str(exc))
                    continue
                if odds_rows:
                    session.add(RawData(
                        match_id=m.id, kind=RawDataKind.ODDS_OPEN,
                        payload={"providers": odds_rows[0].get("bookmakers", [])},
                        fetched_at=now,
                    ))
                    written += 1
    finally:
        await client.aclose()
    log.info("football.context.done", written=written)
    return written
```

Create `src/sportsbot/ingest/football_lineup.py`:

```python
from datetime import datetime, timedelta, timezone

from sqlalchemy import select

from sportsbot.db.models import Match, MatchStatus, RawData, RawDataKind, Sport
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger
from sportsbot.providers.apifootball.client import ApiFootballClient

log = get_logger(__name__)


async def ingest_football_lineup() -> int:
    now = datetime.now(timezone.utc)
    window_hi = now + timedelta(minutes=60)
    written = 0

    client = ApiFootballClient()
    try:
        async with session_scope() as session:
            res = await session.execute(
                select(Match).where(
                    Match.sport == Sport.FOOTBALL,
                    Match.status == MatchStatus.SCHEDULED,
                    Match.start_time >= now, Match.start_time <= window_hi,
                )
            )
            matches = res.scalars().all()
            for m in matches:
                try:
                    lineup = await client.get_lineup(int(m.provider_id))
                except Exception as exc:
                    log.warning("football.lineup.fetch_failed", match_id=m.provider_id, error=str(exc))
                    continue
                if lineup:
                    session.add(RawData(
                        match_id=m.id, kind=RawDataKind.LINEUP,
                        payload={"teams": lineup}, fetched_at=now,
                    ))
                    written += 1

                # Closing-line odds at T-30m (write second odds row right before kickoff)
                try:
                    odds = await client.get_odds(int(m.provider_id))
                except Exception:
                    odds = []
                if odds:
                    session.add(RawData(
                        match_id=m.id, kind=RawDataKind.ODDS_CLOSE,
                        payload={"providers": odds[0].get("bookmakers", [])},
                        fetched_at=now,
                    ))
                    written += 1
    finally:
        await client.aclose()

    log.info("football.lineup.done", written=written)
    return written
```

Schedule in `scheduler.py`:

```python
from sportsbot.ingest.football_context import ingest_football_context
from sportsbot.ingest.football_lineup import ingest_football_lineup
scheduler.add_job(ingest_football_context, IntervalTrigger(minutes=30), id="football_context", replace_existing=True)
scheduler.add_job(ingest_football_lineup, IntervalTrigger(minutes=5), id="football_lineup", replace_existing=True)
```

- [ ] **Step 3: Commit**

```bash
git add src/sportsbot/ingest/football_context.py src/sportsbot/ingest/football_lineup.py src/sportsbot/db/models.py src/sportsbot/ingest/scheduler.py
git commit -m "feat(ingest): football context (opening odds) + lineup (closing odds + XI) jobs"
```

---

# Phase 3 — Football prompt + worker branch

### Task 6.5: Football pre-match template

**Files:**
- Create: `src/sportsbot/prompts/templates/football_prematch_v1.jinja`
- Modify: `src/sportsbot/prompts/registry.py`
- Modify: `src/sportsbot/prompts/builder.py`
- Create: `tests/unit/test_football_context.py`

- [ ] **Step 1: Template**

```jinja
You are predicting the outcome of a football (soccer) match. Output strict JSON conforming to the schema.

MATCH
- League: {{ match.league }}
- Venue: {{ match.venue or "unknown" }}
- Kickoff: {{ match.start_time_iso }}
- Home: {{ match.home }}
- Away: {{ match.away }}

LINEUP
{% if lineup %}
- {{ match.home }} XI: {{ lineup.home_xi | join(", ") if lineup.home_xi else "TBD" }}
- {{ match.away }} XI: {{ lineup.away_xi | join(", ") if lineup.away_xi else "TBD" }}
{% else %}
- LINEUPS NOT YET CONFIRMED — flag data_gap "lineup".
{% endif %}

CLOSING-LINE ODDS (Bet365)
{% if odds %}
- Home: {{ odds.home }}
- Draw: {{ odds.draw }}
- Away: {{ odds.away }}
- Implied probabilities (overround removed): home {{ odds.implied_home }}, draw {{ odds.implied_draw }}, away {{ odds.implied_away }}
{% else %}
- Odds not yet available.
{% endif %}

INSTRUCTIONS
1. Pick exactly one outcome from {{ match.home }}, {{ match.away }}, or "Draw".
2. If your confidence in the picked outcome exceeds the bookmaker implied probability by >5pp, mark a positive expected-value pick. Otherwise note "no edge".
3. Confidence between 0.45 and 0.85 (lower than cricket — football has higher variance from draw outcomes).
4. Identify 2–4 key players with one-line rationale each.
5. List risk factors and any data_gaps.
```

- [ ] **Step 2: Register**

Update `_REGISTRY` in `prompts/registry.py`:

```python
    "football_prematch_v1": "football_prematch_v1.jinja",
```

- [ ] **Step 3: Builder**

Append to `src/sportsbot/prompts/builder.py`:

```python
def build_football_context(match, raws: list) -> dict:
    by_kind = _latest_by_kind(raws)

    lineup_dict = None
    if RawDataKind.LINEUP in by_kind:
        teams = by_kind[RawDataKind.LINEUP].payload.get("teams", [])
        names = {t.get("team", {}).get("name"): [p.get("player", {}).get("name") for p in t.get("startXI", [])]
                 for t in teams}
        lineup_dict = {
            "home_xi": names.get(match.home, []),
            "away_xi": names.get(match.away, []),
        }

    odds_dict = None
    odds_kind = RawDataKind.ODDS_CLOSE if RawDataKind.ODDS_CLOSE in by_kind else RawDataKind.ODDS_OPEN
    if odds_kind in by_kind:
        bookmakers = by_kind[odds_kind].payload.get("providers", [])
        if bookmakers:
            # Take first bookmaker's match-winner market
            for bk in bookmakers:
                for bet in bk.get("bets", []):
                    if bet.get("name") == "Match Winner":
                        prices: dict[str, float] = {}
                        for v in bet.get("values", []):
                            try:
                                prices[v["value"]] = float(v["odd"])
                            except (KeyError, ValueError):
                                continue
                        if prices:
                            home, draw, away = prices.get("Home"), prices.get("Draw"), prices.get("Away")
                            if home and draw and away:
                                # Strip overround
                                p = [1 / home, 1 / draw, 1 / away]
                                tot = sum(p)
                                ip = [x / tot for x in p]
                                odds_dict = {
                                    "home": home, "draw": draw, "away": away,
                                    "implied_home": round(ip[0], 3),
                                    "implied_draw": round(ip[1], 3),
                                    "implied_away": round(ip[2], 3),
                                }
                                break
                if odds_dict:
                    break

    return {
        "match": {
            "league": match.league, "venue": match.venue,
            "start_time_iso": match.start_time.isoformat(),
            "home": match.home, "away": match.away,
        },
        "lineup": lineup_dict,
        "odds": odds_dict,
    }
```

- [ ] **Step 4: Test**

Create `tests/unit/test_football_context.py` — feed sample lineup + odds raw data, assert builder produces expected fields and implied probabilities.

- [ ] **Step 5: Commit**

```bash
uv run pytest tests/unit/test_football_context.py -v
git add src/sportsbot/prompts/templates/football_prematch_v1.jinja src/sportsbot/prompts/registry.py src/sportsbot/prompts/builder.py tests/unit/test_football_context.py
git commit -m "feat(prompts): football pre-match template + builder with implied-probability projection"
```

---

### Task 6.6: Prediction worker — football branch + CLV capture

**Files:**
- Modify: `src/sportsbot/predict/worker.py`
- Modify: `src/sportsbot/db/models.py`
- Create: `migrations/versions/0005_football_clv.py`
- Create: `tests/integration/test_football_prediction_worker.py`

- [ ] **Step 1: Add CLV columns**

Append to `Prediction`:

```python
    odds_at_pick: Mapped[float | None] = mapped_column(Float, nullable=True)
    odds_at_close: Mapped[float | None] = mapped_column(Float, nullable=True)
```

Generate migration `0005_football_clv.py` and apply.

- [ ] **Step 2: Branch worker**

Update `generate_predictions_for_window` in `predict/worker.py`:

- After `select(...).where(Match.sport == Sport.CRICKET, ...)`, parameterize on a `sport: Sport = Sport.CRICKET` argument.
- Branch on sport when picking the prompt template and context builder:

```python
if sport == Sport.CRICKET:
    ctx = build_cricket_context(m, list(m.raw_data))
    prompt_id = "cricket_prematch_v1"
else:
    ctx = build_football_context(m, list(m.raw_data))
    prompt_id = "football_prematch_v1"
```

- After persisting the prediction, capture odds_at_pick from `ctx["odds"]` if available. odds_at_close is captured by the T-30m regen run because that run reads `ODDS_CLOSE` raw_data:

```python
odds = ctx.get("odds")
prediction_payload["winner"]  # already in payload
# Pull the price for the predicted outcome
odds_at_pick = None
if odds:
    pick = llm.parsed.winner.lower()
    if pick == match.home.lower():
        odds_at_pick = odds["home"]
    elif pick == match.away.lower():
        odds_at_pick = odds["away"]
    elif pick == "draw":
        odds_at_pick = odds["draw"]
# Pass to upsert_prediction; persistence helper extended to set odds_at_pick on insert,
# odds_at_close on update.
```

(Adjust `upsert_prediction` in `predict/persistence.py` to accept `odds_at_pick` and `odds_at_close` kwargs and route them to insert vs update halves.)

Add a new scheduler entry for football:

```python
scheduler.add_job(lambda: generate_predictions_for_window(sport=Sport.FOOTBALL, ...),
                  IntervalTrigger(minutes=15), id="predict_football_t2h", replace_existing=True)
```

- [ ] **Step 3: Test**

Create `tests/integration/test_football_prediction_worker.py`: seed Football match + LINEUP + ODDS_OPEN, mock router, run `generate_predictions_for_window(sport=Sport.FOOTBALL)`, assert prediction row has `sport=football`, `odds_at_pick` populated.

- [ ] **Step 4: Commit**

```bash
uv run pytest tests/integration/test_football_prediction_worker.py -v
git add src/sportsbot/predict/worker.py src/sportsbot/predict/persistence.py src/sportsbot/db/models.py migrations/versions/0005_football_clv.py src/sportsbot/ingest/scheduler.py tests/integration/test_football_prediction_worker.py
git commit -m "feat(predict): football branch with odds_at_pick / odds_at_close CLV capture"
```

---

### Task 6.7: CLV computation helper

**Files:**
- Create: `src/sportsbot/clv.py`
- Create: `tests/unit/test_clv_compute.py`

- [ ] **Step 1: Test**

Create `tests/unit/test_clv_compute.py`:

```python
from sportsbot.clv import clv_pct


def test_positive_clv_when_odds_drift_in():
    # Took +110 (decimal 2.10), closed at +100 (2.00) → positive CLV
    assert clv_pct(odds_at_pick=2.10, odds_at_close=2.00) > 0


def test_negative_clv_when_odds_drift_out():
    assert clv_pct(odds_at_pick=2.00, odds_at_close=2.10) < 0


def test_zero_clv_when_unchanged():
    assert clv_pct(odds_at_pick=2.00, odds_at_close=2.00) == 0


def test_none_inputs_return_none():
    assert clv_pct(odds_at_pick=None, odds_at_close=2.00) is None
    assert clv_pct(odds_at_pick=2.00, odds_at_close=None) is None
```

- [ ] **Step 2: Implement**

Create `src/sportsbot/clv.py`:

```python
def clv_pct(odds_at_pick: float | None, odds_at_close: float | None) -> float | None:
    """Closing Line Value as percentage. Positive = took price better than market closed at."""
    if odds_at_pick is None or odds_at_close is None:
        return None
    if odds_at_close <= 0:
        return None
    # Implied probability comparison: 1/decimal_odds = implied prob
    p_pick = 1 / odds_at_pick
    p_close = 1 / odds_at_close
    # Positive CLV if our implied prob ≤ closing implied prob means we got higher price
    return (p_close - p_pick) * 100
```

- [ ] **Step 3: Commit**

```bash
uv run pytest tests/unit/test_clv_compute.py -v
git add src/sportsbot/clv.py tests/unit/test_clv_compute.py
git commit -m "feat(clv): closing-line-value helper"
```

---

# Phase 4 — Hard-tipster reply formatter

### Task 6.8: Hard-tipster reply

**Files:**
- Modify: `src/sportsbot/bot/replies.py`
- Modify: `src/sportsbot/bot/handlers/matches.py`
- Create: `tests/unit/test_football_replies_hard.py`

- [ ] **Step 1: Add formatter for hard tone**

Append to `replies.py`:

```python
def format_match_pick_hard(
    *, match_label: str, pick: str, odds: float | None, confidence: float,
    headline: str, reasoning: str, profile: FramingProfile, clv: float | None = None,
) -> str:
    """Hard-tipster reply with bet language for regulated football markets."""
    pct = int(round(confidence * 100))
    odds_str = f" @ {odds:.2f}" if odds else ""
    clv_str = ""
    if clv is not None:
        sign = "+" if clv >= 0 else ""
        clv_str = f"\n_CLV: {sign}{clv:.1f}%_"
    parts = [
        f"*{_esc(match_label)}*",
        f"*Pick:* {_esc(pick)}{_esc(odds_str)}  \\({pct}% conviction\\)",
        f"_{_esc(headline)}_",
        "",
        _esc(reasoning),
        clv_str,
        "",
        _REG_DISCLAIMER,
    ]
    text = "\n".join(p for p in parts if p)
    return text[:4096]
```

- [ ] **Step 2: Update matches handler to dispatch on profile**

In `bot/handlers/matches.py`, where `format_match_prediction` is called for football matches in regulated geos, dispatch to `format_match_pick_hard`. Helper at top:

```python
from sportsbot.bot.replies import format_match_pick_hard, format_match_prediction

def _render_pred(*, match, pred, published, profile, clv=None) -> str:
    if profile.tone == "hard":
        return format_match_pick_hard(
            match_label=f"{match.home} vs {match.away}",
            pick=pred.prediction.get("winner", ""),
            odds=pred.odds_at_pick,
            confidence=pred.raw_confidence,
            headline=pred.prediction.get("headline", ""),
            reasoning=pred.prediction.get("reasoning", ""),
            profile=profile,
            clv=clv,
        )
    return format_match_prediction(
        match_label=f"{match.home} vs {match.away}",
        winner=pred.prediction.get("winner", ""),
        confidence=pred.raw_confidence,
        headline=pred.prediction.get("headline", ""),
        reasoning=pred.prediction.get("reasoning", ""),
        published_confidence=published,
        profile=profile,
    )
```

Replace the inline `format_match_prediction(...)` calls in `today`, `match`, `picks`, `alternatives` with `_render_pred(...)`.

- [ ] **Step 3: Test**

Create `tests/unit/test_football_replies_hard.py`:

```python
from sportsbot.bot.framing.profile import FramingProfile
from sportsbot.bot.replies import format_match_pick_hard


def _hard():
    return FramingProfile(tone="hard", bet_language=True, fantasy_visible=False, disclaimer_kind="regulated")


def test_hard_includes_odds_and_clv():
    text = format_match_pick_hard(
        match_label="ARS vs CHE", pick="Arsenal", odds=2.10, confidence=0.62,
        headline="Arsenal win at home.", reasoning="Strong xG.",
        profile=_hard(), clv=3.5,
    )
    assert "Pick:" in text
    assert "2.10" in text
    assert "CLV" in text
    assert "+3.5%" in text
    assert "Gamble responsibly" in text or "begambleaware" in text
```

- [ ] **Step 4: Commit**

```bash
uv run pytest tests/unit/test_football_replies_hard.py -v
git add src/sportsbot/bot/replies.py src/sportsbot/bot/handlers/matches.py tests/unit/test_football_replies_hard.py
git commit -m "feat(bot): hard-tipster formatter with odds + CLV badge for regulated football"
```

---

# Phase 5 — Reconciliation + scorecard for football

### Task 6.9: Football scorecard fetch in reconciler

**Files:**
- Modify: `src/sportsbot/reconcile/job.py`

- [ ] **Step 1: Branch on sport**

In `reconcile_completed_matches`, after handling cricket:

```python
football_rows = [(p, m) for p, m in rows if m.sport == Sport.FOOTBALL]
if football_rows:
    from sportsbot.providers.apifootball.client import ApiFootballClient
    af = ApiFootballClient()
    try:
        for pred, match in football_rows:
            try:
                result = await af.get_result(int(match.provider_id))
            except Exception as exc:
                log.warning("reconcile.football.fetch_failed", match_id=match.provider_id, error=str(exc))
                continue
            if not result:
                continue
            status = result.get("fixture", {}).get("status", {}).get("short")
            if status != "FT":
                continue
            home = result.get("teams", {}).get("home", {})
            away = result.get("teams", {}).get("away", {})
            winner_name: str | None = None
            if home.get("winner") is True:
                winner_name = home.get("name")
            elif away.get("winner") is True:
                winner_name = away.get("name")
            else:
                winner_name = "Draw"
            hit = is_hit(pred.prediction.get("winner"), winner_name)
            stmt = pg_insert(Reconciliation).values(
                id=uuid4(),
                prediction_id=pred.id,
                actual_result={"winner": winner_name, "score": result.get("goals", {})},
                hit=hit,
                computed_at=now,
            ).on_conflict_do_nothing(index_elements=["prediction_id"])
            await session.execute(stmt)
            match.status = MatchStatus.COMPLETED
            written += 1
    finally:
        await af.aclose()
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/reconcile/job.py
git commit -m "feat(reconcile): football branch using API-Football result endpoint"
```

---

# Phase 6 — Billing for football SKUs

Plan 04 already created `Sku.FOOTBALL_PRO` and `Sku.BUNDLE` with both currencies; the only Plan 06 work is provisioning the Stripe Price IDs and Razorpay Plan IDs and putting them in `.env`. No code changes required.

### Task 6.10: Provision SKUs in payment dashboards

- [ ] **Step 1: Stripe (UK / global)**

In Stripe Dashboard:
1. Create Product "Football Pro Monthly", Price = $14.00 USD recurring monthly. Copy price ID → `STRIPE_PRICE_FOOTBALL_PRO_USD`.
2. Create Product "Sports Bundle Monthly", Price = $19.00 USD recurring monthly. Copy → `STRIPE_PRICE_BUNDLE_USD`.
3. Update `.env.production` and the deploy environment with the price IDs.

- [ ] **Step 2: Razorpay (India)**

In Razorpay Dashboard:
1. Create Plan "football_pro_inr", ₹399 per month. Copy → `RAZORPAY_PLAN_FOOTBALL_PRO_INR`.
2. Create Plan "bundle_inr", ₹499 per month. Copy → `RAZORPAY_PLAN_BUNDLE_INR`.

- [ ] **Step 3: Smoke test**

Use `/subscribe football` in the bot from a UK-flagged account → confirms Stripe link.
Use `/subscribe bundle` from an IN-flagged account → confirms Razorpay link.

- [ ] **Step 4: Commit env changes (the secrets stay outside the repo; only `.env.example` is committed)**

```bash
git status     # confirm only documentation changed
git commit --allow-empty -m "ops(billing): football SKUs provisioned (price IDs in deploy env)"
```

---

### Task 6.11: Final verification + tag

- [ ] **Step 1: Lint, types, tests**

```bash
uv run ruff check . && uv run mypy src && uv run pytest
```

- [ ] **Step 2: Live football smoke**

Set `APIFOOTBALL_API_KEY`, restart app:

```bash
uv run uvicorn sportsbot.app:create_app --factory --port 8000 &
sleep 30
docker compose exec postgres psql -U sportsbot -d sportsbot -c "SELECT count(*) FROM matches WHERE sport='football';"
docker compose exec postgres psql -U sportsbot -d sportsbot -c "SELECT count(*), sport FROM predictions GROUP BY sport;"
kill %1
```

Expected: matches > 0 if any top-5-league fixture is in the next 72h; predictions > 0 once the T-2h window hits.

- [ ] **Step 3: User verification**

From a Telegram account with geo set to GB:
1. `/today` should now show football alongside cricket (if subscribed).
2. `/match <api-football-id>` returns hard-tipster format with odds.
3. `/subscribe football` returns Stripe USD link.
4. `/stats` shows football alongside cricket.

- [ ] **Step 4: Tag**

```bash
git tag plan-06-complete
git tag v1.1
```

---

## Exit criteria for Plan 06

- [ ] Football fixtures from top-5 leagues + UCL ingest on schedule.
- [ ] Football predictions generate at T-2h with odds_at_pick captured; T-30m regen captures odds_at_close.
- [ ] CLV displays correctly on hard-tipster replies for regulated geos.
- [ ] Football scorecard reconciliation closes the loop.
- [ ] Football SKUs (USD via Stripe, INR via Razorpay) provisioned and resolvable via `/subscribe`.
- [ ] Backtest harness extension to football is **deferred** — football historical data isn't on Cricsheet; either source from API-Football historical endpoint or skip the gate for football in v1.1 (acceptable per PRD §11.3 if cricket gate already passed).

## What v1.2 inherits / next-up considerations

- Football backtest dataset sourcing (API-Football historical or kaggle).
- US states roll-out for hard-tipster framing (state-by-state list, deferred to legal review per PRD §3).
- Live in-match (Phase 2 from PRD §13), Web PWA (Phase 2), numeric model promotion (Phase 2.1) — separate plans.
