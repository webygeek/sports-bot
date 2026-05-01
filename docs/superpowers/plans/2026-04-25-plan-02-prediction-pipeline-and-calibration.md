# Plan 02 — Prediction Pipeline + Calibration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Generate cached cricket predictions on schedule (T-2h) with regeneration at T-30m for toss/lineup changes, capture every prediction with input snapshot for the future numeric model, and run a nightly calibration job that aligns published confidence with actual hit rate per bucket.

**Architecture:** New `predictions`, `reconciliations`, `calibration_factors`, and `llm_costs` tables. An `LlmRouter` abstraction routes to GPT-4o-mini (cached path, structured outputs) with Anthropic Claude Sonnet as a fallback and as the primary for Plan 03 per-request commands. Prompt assembly is a separate module that consumes `raw_data` rows and emits a versioned, hashable prompt. Prediction Worker runs as APScheduler jobs; calibration is a once-nightly job. Reconciler tables are created here but populated in Plan 05.

**Tech Stack:** Python 3.12, OpenAI SDK, Anthropic SDK, Jinja2 (prompt templates), SQLAlchemy 2.x, Alembic, structlog, pytest + respx + Anthropic/OpenAI mocking.

**Source spec:** [`docs/superpowers/specs/2026-04-25-sports-intelligence-bot-prd.md`](../specs/2026-04-25-sports-intelligence-bot-prd.md)
**Prerequisite:** [Plan 01](2026-04-25-plan-01-foundations-and-data-ingestor.md) complete (matches + raw_data populated on schedule).

---

## File structure added by this plan

```
src/sportsbot/
├── llm/
│   ├── __init__.py
│   ├── router.py                # provider routing + fallback
│   ├── openai_client.py
│   ├── anthropic_client.py
│   ├── cost.py                  # token → USD conversion
│   └── schemas.py               # PredictionResponse pydantic schema for structured outputs
├── prompts/
│   ├── __init__.py
│   ├── registry.py              # prompt_id → template lookup, version pinning
│   ├── templates/
│   │   └── cricket_prematch_v1.jinja
│   └── builder.py               # raw_data → prompt context
├── predict/
│   ├── __init__.py
│   ├── worker.py                # T-2h + T-30m generation
│   └── persistence.py           # write/read predictions
├── calibrate/
│   ├── __init__.py
│   └── job.py                   # nightly calibration recompute
├── ingest/
│   └── context.py               # MODIFIED — replace stub form/H2H/venue with real fetches
└── db/
    └── models.py                # MODIFIED — add Prediction, Reconciliation, CalibrationFactor, LlmCost
migrations/versions/
└── 0002_prediction_tables.py
tests/
├── unit/
│   ├── test_llm_router.py
│   ├── test_llm_cost.py
│   ├── test_prompt_builder.py
│   └── test_calibration_math.py
└── integration/
    ├── test_prediction_worker.py
    ├── test_prediction_regen.py
    └── test_calibration_job.py
```

---

# Phase 1 — Schema + cost + router primitives

### Task 2.1: Extend ORM models (Prediction, Reconciliation, CalibrationFactor, LlmCost)

**Files:**
- Modify: `src/sportsbot/db/models.py`

- [ ] **Step 1: Add new enums + classes**

Append to `src/sportsbot/db/models.py`:

```python
from sqlalchemy import Boolean, Float, Integer, String


class PredictionStatus(StrEnum):
    READY = "ready"
    UPDATED = "updated"
    FAILED = "failed"


class Prediction(Base, TimestampedMixin):
    __tablename__ = "predictions"

    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
    match_id: Mapped[UUID] = mapped_column(ForeignKey("matches.id", ondelete="CASCADE"), nullable=False, index=True)
    sport: Mapped[Sport] = mapped_column(nullable=False)
    model: Mapped[str] = mapped_column(String(64), nullable=False)
    prompt_id: Mapped[str] = mapped_column(String(64), nullable=False)
    prompt_hash: Mapped[str] = mapped_column(String(64), nullable=False)
    input_snapshot: Mapped[dict] = mapped_column(JSONB, nullable=False)
    prediction: Mapped[dict] = mapped_column(JSONB, nullable=False)
    raw_confidence: Mapped[float] = mapped_column(Float, nullable=False)
    published_confidence: Mapped[float] = mapped_column(Float, nullable=False)
    status: Mapped[PredictionStatus] = mapped_column(default=PredictionStatus.READY, nullable=False)
    generated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False)

    __table_args__ = (
        UniqueConstraint("match_id", "prompt_id", name="uq_prediction_match_prompt"),
    )


class Reconciliation(Base, TimestampedMixin):
    __tablename__ = "reconciliations"

    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
    prediction_id: Mapped[UUID] = mapped_column(
        ForeignKey("predictions.id", ondelete="CASCADE"), unique=True, nullable=False
    )
    actual_result: Mapped[dict] = mapped_column(JSONB, nullable=False)
    hit: Mapped[bool] = mapped_column(Boolean, nullable=False)
    computed_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False)


class CalibrationFactor(Base, TimestampedMixin):
    __tablename__ = "calibration_factors"

    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
    sport: Mapped[Sport] = mapped_column(nullable=False)
    bucket: Mapped[int] = mapped_column(Integer, nullable=False)  # quoted confidence bucket: 50, 55, 60, ...
    factor: Mapped[float] = mapped_column(Float, nullable=False)  # multiplicative adjustment
    sample_size: Mapped[int] = mapped_column(Integer, nullable=False)
    updated_at_utc: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False)

    __table_args__ = (
        UniqueConstraint("sport", "bucket", name="uq_calibration_sport_bucket"),
    )


class LlmCost(Base, TimestampedMixin):
    __tablename__ = "llm_costs"

    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
    user_id: Mapped[UUID | None] = mapped_column(PG_UUID(as_uuid=True), nullable=True, index=True)
    command: Mapped[str] = mapped_column(String(32), nullable=False, index=True)
    provider: Mapped[str] = mapped_column(String(16), nullable=False)
    model: Mapped[str] = mapped_column(String(64), nullable=False)
    tokens_in: Mapped[int] = mapped_column(Integer, nullable=False)
    tokens_out: Mapped[int] = mapped_column(Integer, nullable=False)
    cost_usd: Mapped[float] = mapped_column(Float, nullable=False)
    occurred_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False, index=True)
```

- [ ] **Step 2: Generate alembic migration**

```bash
uv run alembic revision --autogenerate -m "prediction tables"
mv migrations/versions/$(ls -t migrations/versions/ | head -1) migrations/versions/0002_prediction_tables.py
```

- [ ] **Step 3: Apply and verify**

```bash
uv run alembic upgrade head
docker compose exec postgres psql -U sportsbot -d sportsbot -c "\dt"
```

Expected: tables list includes `predictions`, `reconciliations`, `calibration_factors`, `llm_costs`.

- [ ] **Step 4: Commit**

```bash
git add src/sportsbot/db/models.py migrations/versions/0002_prediction_tables.py
git commit -m "feat(db): add prediction, reconciliation, calibration, llm_costs tables"
```

---

### Task 2.2: LLM cost calculator

**Files:**
- Create: `src/sportsbot/llm/__init__.py`
- Create: `src/sportsbot/llm/cost.py`
- Create: `tests/unit/test_llm_cost.py`

- [ ] **Step 1: Write failing test**

Create `tests/unit/test_llm_cost.py`:

```python
import pytest

from sportsbot.llm.cost import calculate_cost_usd, UnknownModelError


def test_gpt_4o_mini_cost():
    # 1M tokens in @ $0.150/M, 1M tokens out @ $0.600/M (illustrative)
    cost = calculate_cost_usd("gpt-4o-mini", tokens_in=1_000_000, tokens_out=1_000_000)
    assert cost == pytest.approx(0.150 + 0.600, abs=1e-6)


def test_claude_sonnet_cost():
    cost = calculate_cost_usd("claude-sonnet-4-6", tokens_in=1_000_000, tokens_out=1_000_000)
    assert cost > 0


def test_unknown_model_raises():
    with pytest.raises(UnknownModelError):
        calculate_cost_usd("nonexistent-model", tokens_in=10, tokens_out=10)


def test_partial_tokens_scale():
    full = calculate_cost_usd("gpt-4o-mini", tokens_in=1_000_000, tokens_out=0)
    half = calculate_cost_usd("gpt-4o-mini", tokens_in=500_000, tokens_out=0)
    assert half == pytest.approx(full / 2, abs=1e-6)
```

- [ ] **Step 2: Run to confirm fail**

```bash
mkdir -p src/sportsbot/llm
touch src/sportsbot/llm/__init__.py
uv run pytest tests/unit/test_llm_cost.py -v
```

Expected: ImportError.

- [ ] **Step 3: Implement**

Create `src/sportsbot/llm/cost.py`:

```python
"""Token-based cost calculator. Update price table as provider pricing evolves."""

from dataclasses import dataclass


class UnknownModelError(ValueError):
    pass


@dataclass(frozen=True)
class _Price:
    in_per_million: float
    out_per_million: float


# Prices as of 2026-04. Verify before launch via provider pricing pages.
_PRICES: dict[str, _Price] = {
    "gpt-4o-mini": _Price(0.150, 0.600),
    "gpt-4o": _Price(2.500, 10.000),
    "claude-haiku-4-5-20251001": _Price(0.800, 4.000),
    "claude-sonnet-4-6": _Price(3.000, 15.000),
}


def calculate_cost_usd(model: str, tokens_in: int, tokens_out: int) -> float:
    if model not in _PRICES:
        raise UnknownModelError(f"price unknown for model={model}")
    p = _PRICES[model]
    return (tokens_in * p.in_per_million + tokens_out * p.out_per_million) / 1_000_000
```

- [ ] **Step 4: Run and commit**

```bash
uv run pytest tests/unit/test_llm_cost.py -v
git add src/sportsbot/llm/__init__.py src/sportsbot/llm/cost.py tests/unit/test_llm_cost.py
git commit -m "feat(llm): cost calculator with provider price table"
```

---

### Task 2.3: PredictionResponse schema (structured output)

**Files:**
- Create: `src/sportsbot/llm/schemas.py`

- [ ] **Step 1: Write schema**

Create `src/sportsbot/llm/schemas.py`:

```python
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field


class KeyPlayer(BaseModel):
    model_config = ConfigDict(extra="forbid")

    name: str
    team: str
    role: str
    rationale: str


class FantasyXIPlayer(BaseModel):
    model_config = ConfigDict(extra="forbid")

    name: str
    team: str
    credits: float
    is_captain: bool = False
    is_vice_captain: bool = False


class PredictionResponse(BaseModel):
    """Strict schema returned by the LLM. Used as the JSON Schema for structured outputs."""

    model_config = ConfigDict(extra="forbid")

    winner: str = Field(description="Predicted winning team name, exactly matching home or away from the input.")
    confidence: float = Field(ge=0.5, le=0.95, description="Win probability for the predicted winner.")
    headline: str = Field(max_length=120, description="One-sentence outcome statement.")
    reasoning: str = Field(max_length=600, description="2-3 sentence justification, citing inputs.")
    key_players: list[KeyPlayer] = Field(min_length=1, max_length=4)
    data_gaps: list[str] = Field(default_factory=list)
    fantasy_xi: list[FantasyXIPlayer] | None = Field(
        default=None, description="Cricket only: 11 players with captain + vice-captain set."
    )
    risk_flags: list[Literal["low_data", "high_variance_format", "weather_risk", "key_injury"]] = Field(
        default_factory=list
    )
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/llm/schemas.py
git commit -m "feat(llm): PredictionResponse pydantic schema for structured outputs"
```

---

### Task 2.4: OpenAI client adapter

**Files:**
- Create: `src/sportsbot/llm/openai_client.py`

- [ ] **Step 1: Add `openai` to dependencies**

Edit `pyproject.toml` `dependencies` array, append `"openai>=1.54"`. Then:

```bash
uv sync --all-extras
```

- [ ] **Step 2: Write adapter**

Create `src/sportsbot/llm/openai_client.py`:

```python
from dataclasses import dataclass

from openai import AsyncOpenAI

from sportsbot.config import get_settings
from sportsbot.llm.schemas import PredictionResponse


@dataclass
class LlmResult:
    parsed: PredictionResponse
    model: str
    tokens_in: int
    tokens_out: int


class OpenAIAdapter:
    def __init__(self, model: str = "gpt-4o-mini"):
        settings = get_settings()
        if not settings.openai_api_key:
            raise RuntimeError("OPENAI_API_KEY not set")
        self._client = AsyncOpenAI(api_key=settings.openai_api_key)
        self._model = model

    async def complete_prediction(self, prompt: str) -> LlmResult:
        response = await self._client.beta.chat.completions.parse(
            model=self._model,
            messages=[
                {"role": "system", "content": "You are a sports analysis engine. Output strict JSON only."},
                {"role": "user", "content": prompt},
            ],
            response_format=PredictionResponse,
            temperature=0.2,
        )
        choice = response.choices[0]
        if choice.message.refusal:
            raise RuntimeError(f"openai refusal: {choice.message.refusal}")
        if choice.message.parsed is None:
            raise RuntimeError("openai returned no parsed payload")
        usage = response.usage
        return LlmResult(
            parsed=choice.message.parsed,
            model=self._model,
            tokens_in=usage.prompt_tokens if usage else 0,
            tokens_out=usage.completion_tokens if usage else 0,
        )
```

- [ ] **Step 3: Commit**

```bash
git add pyproject.toml uv.lock src/sportsbot/llm/openai_client.py
git commit -m "feat(llm): openai adapter with structured-output parsing"
```

---

### Task 2.5: Anthropic client adapter

**Files:**
- Create: `src/sportsbot/llm/anthropic_client.py`

- [ ] **Step 1: Add `anthropic` dependency**

Edit `pyproject.toml`, append `"anthropic>=0.39"`. Then `uv sync --all-extras`.

- [ ] **Step 2: Write adapter**

Create `src/sportsbot/llm/anthropic_client.py`:

```python
import json
from dataclasses import dataclass

from anthropic import AsyncAnthropic

from sportsbot.config import get_settings
from sportsbot.llm.schemas import PredictionResponse


@dataclass
class LlmResult:
    parsed: PredictionResponse
    model: str
    tokens_in: int
    tokens_out: int


class AnthropicAdapter:
    def __init__(self, model: str = "claude-sonnet-4-6"):
        settings = get_settings()
        if not settings.anthropic_api_key:
            raise RuntimeError("ANTHROPIC_API_KEY not set")
        self._client = AsyncAnthropic(api_key=settings.anthropic_api_key)
        self._model = model

    async def complete_prediction(self, prompt: str) -> LlmResult:
        # Claude doesn't have native pydantic structured output, so we use a tool-use shim:
        # we expose a single tool that matches PredictionResponse's schema and force the model to call it.
        schema = PredictionResponse.model_json_schema()
        tool = {
            "name": "submit_prediction",
            "description": "Submit the structured prediction.",
            "input_schema": schema,
        }
        msg = await self._client.messages.create(
            model=self._model,
            max_tokens=2048,
            tools=[tool],
            tool_choice={"type": "tool", "name": "submit_prediction"},
            system="You are a sports analysis engine. Use the submit_prediction tool.",
            messages=[{"role": "user", "content": prompt}],
            temperature=0.2,
        )
        tool_use = next((b for b in msg.content if b.type == "tool_use"), None)
        if tool_use is None:
            raise RuntimeError("anthropic returned no tool_use block")
        parsed = PredictionResponse.model_validate(tool_use.input)
        return LlmResult(
            parsed=parsed,
            model=self._model,
            tokens_in=msg.usage.input_tokens,
            tokens_out=msg.usage.output_tokens,
        )
```

- [ ] **Step 3: Commit**

```bash
git add pyproject.toml uv.lock src/sportsbot/llm/anthropic_client.py
git commit -m "feat(llm): anthropic adapter via tool-use shim for structured output"
```

---

### Task 2.6: LLM Router with fallback

**Files:**
- Create: `src/sportsbot/llm/router.py`
- Create: `tests/unit/test_llm_router.py`

- [ ] **Step 1: Write failing test**

Create `tests/unit/test_llm_router.py`:

```python
from unittest.mock import AsyncMock

import pytest

from sportsbot.llm.router import LlmRouter, ProviderUnavailable
from sportsbot.llm.schemas import PredictionResponse, KeyPlayer


def _stub_response() -> PredictionResponse:
    return PredictionResponse(
        winner="Mumbai Indians",
        confidence=0.62,
        headline="MI win at home.",
        reasoning="Strong batting at Wankhede.",
        key_players=[KeyPlayer(name="Rohit Sharma", team="Mumbai Indians", role="opener", rationale="form")],
    )


@pytest.mark.asyncio
async def test_uses_primary_when_healthy():
    primary = AsyncMock()
    primary.complete_prediction.return_value = type("R", (), {
        "parsed": _stub_response(), "model": "gpt-4o-mini", "tokens_in": 100, "tokens_out": 50
    })()
    fallback = AsyncMock()
    router = LlmRouter(primary=primary, fallback=fallback)

    result = await router.predict("prompt")
    assert result.model == "gpt-4o-mini"
    fallback.complete_prediction.assert_not_called()


@pytest.mark.asyncio
async def test_falls_back_on_primary_failure():
    primary = AsyncMock()
    primary.complete_prediction.side_effect = RuntimeError("openai down")
    fallback = AsyncMock()
    fallback.complete_prediction.return_value = type("R", (), {
        "parsed": _stub_response(), "model": "claude-sonnet-4-6", "tokens_in": 110, "tokens_out": 60
    })()
    router = LlmRouter(primary=primary, fallback=fallback)

    result = await router.predict("prompt")
    assert result.model == "claude-sonnet-4-6"


@pytest.mark.asyncio
async def test_raises_when_both_fail():
    primary = AsyncMock()
    primary.complete_prediction.side_effect = RuntimeError("primary down")
    fallback = AsyncMock()
    fallback.complete_prediction.side_effect = RuntimeError("fallback down")
    router = LlmRouter(primary=primary, fallback=fallback)

    with pytest.raises(ProviderUnavailable):
        await router.predict("prompt")
```

- [ ] **Step 2: Run to confirm fail**

```bash
uv run pytest tests/unit/test_llm_router.py -v
```

Expected: ImportError.

- [ ] **Step 3: Implement**

Create `src/sportsbot/llm/router.py`:

```python
from typing import Protocol

from sportsbot.llm.openai_client import LlmResult
from sportsbot.logging_ import get_logger

log = get_logger(__name__)


class ProviderUnavailable(RuntimeError):
    pass


class _Adapter(Protocol):
    async def complete_prediction(self, prompt: str) -> LlmResult: ...


class LlmRouter:
    """Routes prediction calls; fails over from primary to fallback on exception."""

    def __init__(self, primary: _Adapter, fallback: _Adapter):
        self._primary = primary
        self._fallback = fallback

    async def predict(self, prompt: str) -> LlmResult:
        try:
            return await self._primary.complete_prediction(prompt)
        except Exception as exc:
            log.warning("llm.primary_failed", error=str(exc))

        try:
            return await self._fallback.complete_prediction(prompt)
        except Exception as exc:
            log.error("llm.fallback_failed", error=str(exc))
            raise ProviderUnavailable("both LLM providers failed") from exc
```

- [ ] **Step 4: Run and commit**

```bash
uv run pytest tests/unit/test_llm_router.py -v
git add src/sportsbot/llm/router.py tests/unit/test_llm_router.py
git commit -m "feat(llm): router with primary/fallback failover"
```

---

# Phase 2 — Prompt assembly

### Task 2.7: Prompt registry + cricket pre-match template

**Files:**
- Create: `src/sportsbot/prompts/__init__.py`
- Create: `src/sportsbot/prompts/registry.py`
- Create: `src/sportsbot/prompts/templates/cricket_prematch_v1.jinja`

- [ ] **Step 1: Add jinja2 dependency**

Edit `pyproject.toml`, append `"jinja2>=3.1"`. `uv sync --all-extras`.

- [ ] **Step 2: Create package + template**

```bash
mkdir -p src/sportsbot/prompts/templates
touch src/sportsbot/prompts/__init__.py
```

Create `src/sportsbot/prompts/templates/cricket_prematch_v1.jinja`:

```jinja
You are predicting the outcome of a cricket match. Output strict JSON conforming to the schema.

MATCH
- Format: {{ match.format }}
- League: {{ match.league }}
- Venue: {{ match.venue or "unknown" }}
- Start: {{ match.start_time_iso }}
- Home: {{ match.home }}
- Away: {{ match.away }}

LINEUP & TOSS (latest available)
{% if lineup %}
- Toss winner: {{ lineup.toss_winner or "TBD" }}
- Toss decision: {{ lineup.toss_decision or "TBD" }}
- {{ match.home }} XI: {{ lineup.home_xi | join(", ") if lineup.home_xi else "TBD" }}
- {{ match.away }} XI: {{ lineup.away_xi | join(", ") if lineup.away_xi else "TBD" }}
{% else %}
- LINEUP NOT YET AVAILABLE — flag data_gap "lineup".
{% endif %}

RECENT FORM
{% if form %}
- {{ match.home }} last 5: {{ form.home_last5 | join(", ") }}
- {{ match.away }} last 5: {{ form.away_last5 | join(", ") }}
{% else %}
- FORM NOT AVAILABLE — flag data_gap "form" and reduce confidence.
{% endif %}

HEAD-TO-HEAD
{% if h2h %}
- Last {{ h2h.window }} meetings: {{ h2h.summary }}
{% else %}
- H2H NOT AVAILABLE — flag data_gap "h2h".
{% endif %}

VENUE STATS
{% if venue %}
- {{ venue.summary }}
{% else %}
- VENUE STATS NOT AVAILABLE — flag data_gap "venue".
{% endif %}

INSTRUCTIONS
1. Pick exactly one winner from {{ match.home }} or {{ match.away }}.
2. Confidence between 0.50 and 0.95. Drop below 0.60 when data_gaps present.
3. Identify 2–4 key players with one-line rationale each.
4. Provide an 11-player Dream11 XI with credits totalling ≤100 and one captain + one vice-captain.
5. Risk-flag the prediction when applicable.
```

- [ ] **Step 3: Write registry**

Create `src/sportsbot/prompts/registry.py`:

```python
from importlib.resources import files
from typing import Final

from jinja2 import Environment, StrictUndefined

_TEMPLATES_PKG: Final = "sportsbot.prompts.templates"


class PromptNotFound(KeyError):
    pass


_REGISTRY: dict[str, str] = {
    "cricket_prematch_v1": "cricket_prematch_v1.jinja",
}


def get_template_source(prompt_id: str) -> str:
    if prompt_id not in _REGISTRY:
        raise PromptNotFound(prompt_id)
    return (files(_TEMPLATES_PKG) / _REGISTRY[prompt_id]).read_text(encoding="utf-8")


def render(prompt_id: str, context: dict) -> str:
    src = get_template_source(prompt_id)
    env = Environment(undefined=StrictUndefined, autoescape=False)
    return env.from_string(src).render(**context)
```

- [ ] **Step 4: Commit**

```bash
git add pyproject.toml uv.lock src/sportsbot/prompts/
git commit -m "feat(prompts): jinja registry + cricket prematch v1 template"
```

---

### Task 2.8: Prompt builder (raw_data → context dict)

**Files:**
- Create: `src/sportsbot/prompts/builder.py`
- Create: `tests/unit/test_prompt_builder.py`

- [ ] **Step 1: Write failing test**

Create `tests/unit/test_prompt_builder.py`:

```python
from datetime import datetime, timezone
from uuid import uuid4

import pytest

from sportsbot.db.models import Match, MatchStatus, RawData, RawDataKind, Sport
from sportsbot.prompts.builder import build_cricket_context


def _match() -> Match:
    return Match(
        id=uuid4(),
        provider_id="x",
        sport=Sport.CRICKET,
        league="IPL",
        start_time=datetime(2026, 4, 28, 14, 0, tzinfo=timezone.utc),
        home="Mumbai Indians",
        away="Chennai Super Kings",
        venue="Wankhede Stadium",
        status=MatchStatus.SCHEDULED,
    )


def _raw(match, kind, payload):
    return RawData(
        match_id=match.id,
        kind=kind,
        payload=payload,
        fetched_at=datetime.now(timezone.utc),
    )


def test_context_with_full_data():
    m = _match()
    raws = [
        _raw(m, RawDataKind.LINEUP, {
            "match_id": "x",
            "teams": [
                {"team": "Mumbai Indians", "players": ["Rohit", "Ishan"]},
                {"team": "Chennai Super Kings", "players": ["Dhoni", "Gaikwad"]},
            ],
            "toss_winner": "Mumbai Indians",
            "toss_decision": "bat",
        }),
        _raw(m, RawDataKind.FORM, {"home_last5": ["W", "W", "L", "W", "W"], "away_last5": ["L", "W", "L", "L", "W"]}),
        _raw(m, RawDataKind.H2H, {"window": 10, "summary": "MI 6, CSK 4"}),
        _raw(m, RawDataKind.VENUE, {"summary": "Batting-friendly, avg first innings 175"}),
    ]
    ctx = build_cricket_context(m, raws)
    assert ctx["match"]["home"] == "Mumbai Indians"
    assert ctx["lineup"]["toss_winner"] == "Mumbai Indians"
    assert ctx["lineup"]["home_xi"] == ["Rohit", "Ishan"]
    assert ctx["form"]["home_last5"] == ["W", "W", "L", "W", "W"]
    assert ctx["h2h"]["summary"].startswith("MI 6")
    assert ctx["venue"]["summary"].startswith("Batting")


def test_context_with_missing_kinds_returns_none():
    m = _match()
    raws = [_raw(m, RawDataKind.LINEUP, {"match_id": "x", "teams": [
        {"team": "Mumbai Indians", "players": []},
        {"team": "Chennai Super Kings", "players": []},
    ], "toss_winner": None, "toss_decision": None})]
    ctx = build_cricket_context(m, raws)
    assert ctx["form"] is None
    assert ctx["h2h"] is None
    assert ctx["venue"] is None
    assert ctx["lineup"] is not None
```

- [ ] **Step 2: Confirm fail**

```bash
uv run pytest tests/unit/test_prompt_builder.py -v
```

- [ ] **Step 3: Implement**

Create `src/sportsbot/prompts/builder.py`:

```python
from sportsbot.db.models import Match, RawData, RawDataKind


def _latest_by_kind(raws: list[RawData]) -> dict[RawDataKind, RawData]:
    out: dict[RawDataKind, RawData] = {}
    for r in raws:
        prev = out.get(r.kind)
        if prev is None or r.fetched_at > prev.fetched_at:
            out[r.kind] = r
    return out


def build_cricket_context(match: Match, raws: list[RawData]) -> dict:
    by_kind = _latest_by_kind(raws)

    lineup_dict = None
    if RawDataKind.LINEUP in by_kind:
        p = by_kind[RawDataKind.LINEUP].payload
        teams = {t["team"]: t["players"] for t in p.get("teams", [])}
        lineup_dict = {
            "toss_winner": p.get("toss_winner"),
            "toss_decision": p.get("toss_decision"),
            "home_xi": teams.get(match.home, []),
            "away_xi": teams.get(match.away, []),
        }

    form_dict = by_kind[RawDataKind.FORM].payload if RawDataKind.FORM in by_kind else None
    h2h_dict = by_kind[RawDataKind.H2H].payload if RawDataKind.H2H in by_kind else None
    venue_dict = by_kind[RawDataKind.VENUE].payload if RawDataKind.VENUE in by_kind else None

    return {
        "match": {
            "format": "T20" if match.league.lower().startswith("ipl") else match.league,
            "league": match.league,
            "venue": match.venue,
            "start_time_iso": match.start_time.isoformat(),
            "home": match.home,
            "away": match.away,
        },
        "lineup": lineup_dict,
        "form": form_dict,
        "h2h": h2h_dict,
        "venue": venue_dict,
    }
```

- [ ] **Step 4: Run and commit**

```bash
uv run pytest tests/unit/test_prompt_builder.py -v
git add src/sportsbot/prompts/builder.py tests/unit/test_prompt_builder.py
git commit -m "feat(prompts): cricket context builder from raw_data rows"
```

---

# Phase 3 — Replace stub raw_data with real fetches

The PRD §14 Open Question #6 asks how to source pitch reports / form / H2H / venue stats given CricAPI's thin coverage. Decision for v1: **scrape Cricsheet.org JSON archives weekly** for historical-form computation, and **maintain a manual `venues.yml`** for venue summaries. Both are filesystem-cheap and avoid scraping ESPN.

### Task 2.9: Form computation from Cricsheet snapshots

**Files:**
- Create: `data/cricsheet/.gitkeep`
- Create: `src/sportsbot/providers/cricsheet/__init__.py`
- Create: `src/sportsbot/providers/cricsheet/loader.py`
- Create: `tests/unit/test_cricsheet_loader.py`
- Create: `tests/fixtures/cricsheet/sample_match.json`

- [ ] **Step 1: Sample fixture**

Create `tests/fixtures/cricsheet/sample_match.json`:

```json
{
  "info": {
    "dates": ["2026-04-15"],
    "teams": ["Mumbai Indians", "Chennai Super Kings"],
    "outcome": {"winner": "Mumbai Indians", "by": {"runs": 22}}
  }
}
```

- [ ] **Step 2: Write test**

Create `tests/unit/test_cricsheet_loader.py`:

```python
from datetime import date
from pathlib import Path

from sportsbot.providers.cricsheet.loader import compute_team_form

FIXTURES = Path(__file__).parent.parent / "fixtures" / "cricsheet"


def test_compute_team_form_from_directory(tmp_path):
    # Drop the sample match into a temp dir and compute form for MI
    src = (FIXTURES / "sample_match.json").read_text()
    (tmp_path / "001.json").write_text(src)
    form = compute_team_form(tmp_path, team="Mumbai Indians", as_of=date(2026, 4, 16), window=5)
    assert form == ["W"]


def test_form_returns_empty_for_unknown_team(tmp_path):
    src = (FIXTURES / "sample_match.json").read_text()
    (tmp_path / "001.json").write_text(src)
    assert compute_team_form(tmp_path, team="Royal Challengers", as_of=date(2026, 4, 16), window=5) == []
```

- [ ] **Step 3: Implement**

```bash
mkdir -p src/sportsbot/providers/cricsheet data/cricsheet
touch src/sportsbot/providers/cricsheet/__init__.py data/cricsheet/.gitkeep
```

Create `src/sportsbot/providers/cricsheet/loader.py`:

```python
import json
from datetime import date
from pathlib import Path


def compute_team_form(archive_dir: Path, team: str, as_of: date, window: int = 5) -> list[str]:
    """Walk Cricsheet JSON files, collect last `window` results for `team` before `as_of`, returning W/L list."""
    results: list[tuple[date, str]] = []
    for path in archive_dir.glob("*.json"):
        try:
            data = json.loads(path.read_text())
        except (json.JSONDecodeError, OSError):
            continue
        info = data.get("info", {})
        teams = info.get("teams", [])
        if team not in teams:
            continue
        match_dates = info.get("dates", [])
        if not match_dates:
            continue
        try:
            d = date.fromisoformat(match_dates[0])
        except ValueError:
            continue
        if d >= as_of:
            continue
        outcome = info.get("outcome", {})
        winner = outcome.get("winner")
        if winner is None:
            results.append((d, "D"))
        elif winner == team:
            results.append((d, "W"))
        else:
            results.append((d, "L"))

    results.sort(key=lambda r: r[0], reverse=True)
    return [r[1] for r in results[:window]]
```

- [ ] **Step 4: Run and commit**

```bash
uv run pytest tests/unit/test_cricsheet_loader.py -v
git add data/cricsheet/.gitkeep src/sportsbot/providers/cricsheet/ tests/unit/test_cricsheet_loader.py tests/fixtures/cricsheet/
git commit -m "feat(providers): cricsheet form loader for historical match results"
```

---

### Task 2.10: Replace stubs in `ingest/context.py` with real form/H2H/venue

**Files:**
- Create: `data/venues.yml`
- Modify: `src/sportsbot/ingest/context.py`

- [ ] **Step 1: Add PyYAML dep**

Edit `pyproject.toml`, append `"PyYAML>=6.0"`. `uv sync --all-extras`.

- [ ] **Step 2: Seed venues.yml**

Create `data/venues.yml`:

```yaml
# venue_name: human-readable summary used in prompt
"Wankhede Stadium":
  summary: "Coastal, batting-friendly. Avg 1st-innings T20 score ~175. Dew aids chasing in evenings."
"M. A. Chidambaram Stadium":
  summary: "Slow turner, spinners dominant. Avg 1st-innings T20 ~155. Day games favour bat-first."
"Eden Gardens":
  summary: "Balanced surface, slight pace and bounce early. Avg 1st-innings T20 ~165."
# extend over time; entries fall back to None if missing
```

- [ ] **Step 3: Update context ingestion**

Replace the body of `src/sportsbot/ingest/context.py`:

```python
from datetime import datetime, timedelta, timezone
from pathlib import Path

import yaml
from sqlalchemy import select

from sportsbot.db.models import Match, MatchStatus, RawData, RawDataKind, Sport
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger
from sportsbot.providers.cricsheet.loader import compute_team_form

log = get_logger(__name__)

_VENUES_PATH = Path("data/venues.yml")
_CRICSHEET_DIR = Path("data/cricsheet")


def _load_venues() -> dict[str, dict]:
    if not _VENUES_PATH.exists():
        return {}
    return yaml.safe_load(_VENUES_PATH.read_text()) or {}


def _h2h_summary(team_a: str, team_b: str, as_of, window: int = 10) -> dict | None:
    """Compute H2H from cricsheet archive."""
    if not _CRICSHEET_DIR.exists():
        return None
    a_wins = b_wins = 0
    counted = 0
    import json
    for path in sorted(_CRICSHEET_DIR.glob("*.json"), key=lambda p: p.stat().st_mtime, reverse=True):
        try:
            data = json.loads(path.read_text())
        except (OSError, json.JSONDecodeError):
            continue
        info = data.get("info", {})
        teams = set(info.get("teams", []))
        if {team_a, team_b} != teams:
            continue
        winner = info.get("outcome", {}).get("winner")
        if winner == team_a:
            a_wins += 1
        elif winner == team_b:
            b_wins += 1
        counted += 1
        if counted >= window:
            break
    if counted == 0:
        return None
    return {"window": counted, "summary": f"{team_a} {a_wins}, {team_b} {b_wins}"}


async def ingest_context() -> int:
    now = datetime.now(timezone.utc)
    window_lo = now + timedelta(hours=2)
    window_hi = now + timedelta(hours=8)
    venues = _load_venues()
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
            today = m.start_time.date()
            home_form = compute_team_form(_CRICSHEET_DIR, m.home, as_of=today)
            away_form = compute_team_form(_CRICSHEET_DIR, m.away, as_of=today)
            if home_form or away_form:
                session.add(RawData(
                    match_id=m.id,
                    kind=RawDataKind.FORM,
                    payload={"home_last5": home_form, "away_last5": away_form},
                    fetched_at=now,
                ))
                written += 1

            h2h = _h2h_summary(m.home, m.away, as_of=today)
            if h2h:
                session.add(RawData(match_id=m.id, kind=RawDataKind.H2H, payload=h2h, fetched_at=now))
                written += 1

            v = venues.get(m.venue or "")
            if v:
                session.add(RawData(match_id=m.id, kind=RawDataKind.VENUE, payload=v, fetched_at=now))
                written += 1

    log.info("ingest.context.done", matches=len(matches), written=written)
    return written
```

- [ ] **Step 4: Update the existing context test (Plan 01 Task 3.3)**

Edit `tests/integration/test_context_ingest.py` — the prior version asserted stub kinds were written. Now those are conditional on data presence. Replace assertions to test the new behavior with no Cricsheet data + no venues:

Replace the assertion block in `test_context_writes_raw_data_for_matches_in_window` with:

```python
    rows = (await session.execute(select(RawData))).scalars().all()
    matched_ids = {r.match_id for r in rows}
    # Without cricsheet archive or venues, no rows are written for either match.
    assert m_in.id not in matched_ids
    assert m_out.id not in matched_ids
```

Add a new test that verifies form is written when archive present:

```python
@pytest.mark.asyncio
async def test_context_writes_form_when_cricsheet_present(session, monkeypatch, tmp_path):
    from datetime import date
    cricsheet = tmp_path / "cricsheet"
    cricsheet.mkdir()
    sample = {
        "info": {
            "dates": [(date.today().replace(year=date.today().year - 1)).isoformat()],
            "teams": ["A", "B"],
            "outcome": {"winner": "A"},
        }
    }
    import json as _j
    (cricsheet / "001.json").write_text(_j.dumps(sample))

    from sportsbot.ingest import context as ctx_mod
    monkeypatch.setattr(ctx_mod, "_CRICSHEET_DIR", cricsheet)
    monkeypatch.setattr(ctx_mod, "_VENUES_PATH", tmp_path / "venues.yml")

    m = Match(
        id=uuid4(), provider_id="p", sport=Sport.CRICKET, league="IPL",
        start_time=datetime.now(timezone.utc) + timedelta(hours=4),
        home="A", away="B", status=MatchStatus.SCHEDULED,
    )
    session.add(m)
    await session.flush()

    from sportsbot.db import session as session_module
    monkeypatch.setattr(session_module, "get_sessionmaker",
        lambda: type("M", (), {"__call__": lambda self: _Ctx(session)})())

    await ingest_context()
    rows = (await session.execute(select(RawData).where(RawData.match_id == m.id))).scalars().all()
    kinds = {r.kind for r in rows}
    assert RawDataKind.FORM in kinds
```

- [ ] **Step 5: Run all tests**

```bash
uv run pytest tests/ -v
```

Expected: green.

- [ ] **Step 6: Commit**

```bash
git add pyproject.toml uv.lock data/venues.yml src/sportsbot/ingest/context.py tests/integration/test_context_ingest.py
git commit -m "feat(ingest): replace stub form/H2H/venue with cricsheet + venues.yml"
```

---

# Phase 4 — Prediction Worker

### Task 2.11: Persistence helpers (write_prediction, read_for_match)

**Files:**
- Create: `src/sportsbot/predict/__init__.py`
- Create: `src/sportsbot/predict/persistence.py`

- [ ] **Step 1: Create package**

```bash
mkdir -p src/sportsbot/predict
touch src/sportsbot/predict/__init__.py
```

- [ ] **Step 2: Implement**

Create `src/sportsbot/predict/persistence.py`:

```python
import hashlib
from datetime import datetime, timezone
from uuid import UUID

from sqlalchemy import select
from sqlalchemy.dialects.postgresql import insert as pg_insert
from sqlalchemy.ext.asyncio import AsyncSession

from sportsbot.db.models import Prediction, PredictionStatus, Sport


def stable_prompt_hash(prompt_id: str, prompt_text: str) -> str:
    h = hashlib.sha256()
    h.update(prompt_id.encode())
    h.update(b"\x00")
    h.update(prompt_text.encode())
    return h.hexdigest()[:32]


async def upsert_prediction(
    session: AsyncSession,
    *,
    match_id: UUID,
    sport: Sport,
    model: str,
    prompt_id: str,
    prompt_hash: str,
    input_snapshot: dict,
    prediction_payload: dict,
    raw_confidence: float,
    published_confidence: float,
    status: PredictionStatus,
    generated_at: datetime,
) -> None:
    stmt = pg_insert(Prediction).values(
        match_id=match_id,
        sport=sport,
        model=model,
        prompt_id=prompt_id,
        prompt_hash=prompt_hash,
        input_snapshot=input_snapshot,
        prediction=prediction_payload,
        raw_confidence=raw_confidence,
        published_confidence=published_confidence,
        status=status,
        generated_at=generated_at,
    )
    stmt = stmt.on_conflict_do_update(
        index_elements=["match_id", "prompt_id"],
        set_={
            "model": stmt.excluded.model,
            "prompt_hash": stmt.excluded.prompt_hash,
            "input_snapshot": stmt.excluded.input_snapshot,
            "prediction": stmt.excluded.prediction,
            "raw_confidence": stmt.excluded.raw_confidence,
            "published_confidence": stmt.excluded.published_confidence,
            "status": PredictionStatus.UPDATED,
            "generated_at": stmt.excluded.generated_at,
        },
    )
    await session.execute(stmt)


async def read_prediction(session: AsyncSession, match_id: UUID, prompt_id: str) -> Prediction | None:
    res = await session.execute(
        select(Prediction).where(Prediction.match_id == match_id, Prediction.prompt_id == prompt_id)
    )
    return res.scalar_one_or_none()
```

- [ ] **Step 3: Commit**

```bash
git add src/sportsbot/predict/__init__.py src/sportsbot/predict/persistence.py
git commit -m "feat(predict): persistence helpers — upsert + read prediction"
```

---

### Task 2.12: Prediction Worker (T-2h + T-30m regen)

**Files:**
- Create: `src/sportsbot/predict/worker.py`
- Create: `tests/integration/test_prediction_worker.py`
- Modify: `src/sportsbot/ingest/scheduler.py`

- [ ] **Step 1: Write failing test**

Create `tests/integration/test_prediction_worker.py`:

```python
from datetime import datetime, timedelta, timezone
from unittest.mock import AsyncMock
from uuid import uuid4

import pytest
from sqlalchemy import select

from sportsbot.db.models import (
    Match, MatchStatus, Prediction, PredictionStatus,
    RawData, RawDataKind, Sport,
)
from sportsbot.llm.openai_client import LlmResult
from sportsbot.llm.schemas import KeyPlayer, PredictionResponse
from sportsbot.predict.worker import generate_predictions_for_window


def _stub_llm_result(winner: str = "Mumbai Indians", confidence: float = 0.62) -> LlmResult:
    return LlmResult(
        parsed=PredictionResponse(
            winner=winner,
            confidence=confidence,
            headline=f"{winner} win.",
            reasoning="Strong form.",
            key_players=[KeyPlayer(name="Player A", team=winner, role="bat", rationale="form")],
        ),
        model="gpt-4o-mini",
        tokens_in=2000,
        tokens_out=400,
    )


@pytest.mark.asyncio
async def test_generates_prediction_at_T_minus_2h(session, monkeypatch):
    m = Match(
        id=uuid4(), provider_id="m1", sport=Sport.CRICKET, league="IPL",
        start_time=datetime.now(timezone.utc) + timedelta(hours=2, minutes=10),
        home="Mumbai Indians", away="Chennai Super Kings", venue="Wankhede Stadium",
        status=MatchStatus.SCHEDULED,
    )
    session.add(m)
    session.add(RawData(
        match_id=m.id, kind=RawDataKind.LINEUP,
        payload={"match_id": "m1", "teams": [
            {"team": "Mumbai Indians", "players": ["A", "B"]},
            {"team": "Chennai Super Kings", "players": ["C", "D"]},
        ], "toss_winner": None, "toss_decision": None},
        fetched_at=datetime.now(timezone.utc),
    ))
    await session.flush()

    router = AsyncMock()
    router.predict.return_value = _stub_llm_result()

    from sportsbot.db import session as session_module
    monkeypatch.setattr(session_module, "get_sessionmaker",
        lambda: type("M", (), {"__call__": lambda self: _Ctx(session)})())

    await generate_predictions_for_window(
        router=router, lower_offset=timedelta(hours=1, minutes=45),
        upper_offset=timedelta(hours=2, minutes=15), prompt_id="cricket_prematch_v1",
    )

    pred = (await session.execute(select(Prediction))).scalar_one()
    assert pred.match_id == m.id
    assert pred.status == PredictionStatus.READY
    assert pred.raw_confidence == 0.62
    assert "winner" in pred.prediction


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
uv run pytest tests/integration/test_prediction_worker.py -v
```

- [ ] **Step 3: Implement**

Create `src/sportsbot/predict/worker.py`:

```python
import json
from datetime import datetime, timedelta, timezone
from typing import Protocol

from sqlalchemy import select
from sqlalchemy.orm import selectinload

from sportsbot.db.models import (
    LlmCost, Match, MatchStatus, Prediction, PredictionStatus, RawData, Sport,
)
from sportsbot.db.session import session_scope
from sportsbot.llm.cost import calculate_cost_usd
from sportsbot.llm.openai_client import LlmResult
from sportsbot.llm.router import LlmRouter, ProviderUnavailable
from sportsbot.logging_ import get_logger
from sportsbot.predict.persistence import stable_prompt_hash, upsert_prediction
from sportsbot.prompts.builder import build_cricket_context
from sportsbot.prompts.registry import render

log = get_logger(__name__)


class _Router(Protocol):
    async def predict(self, prompt: str) -> LlmResult: ...


def _build_router_default() -> LlmRouter:
    from sportsbot.llm.anthropic_client import AnthropicAdapter
    from sportsbot.llm.openai_client import OpenAIAdapter
    return LlmRouter(primary=OpenAIAdapter(), fallback=AnthropicAdapter())


async def generate_predictions_for_window(
    *,
    router: _Router | None = None,
    lower_offset: timedelta = timedelta(hours=1, minutes=45),
    upper_offset: timedelta = timedelta(hours=2, minutes=15),
    prompt_id: str = "cricket_prematch_v1",
) -> int:
    if router is None:
        router = _build_router_default()

    now = datetime.now(timezone.utc)
    lo = now + lower_offset
    hi = now + upper_offset
    written = 0

    async with session_scope() as session:
        result = await session.execute(
            select(Match)
            .options(selectinload(Match.raw_data))
            .where(
                Match.sport == Sport.CRICKET,
                Match.status == MatchStatus.SCHEDULED,
                Match.start_time >= lo,
                Match.start_time <= hi,
            )
        )
        matches = result.scalars().all()

        for m in matches:
            ctx = build_cricket_context(m, list(m.raw_data))
            try:
                prompt = render(prompt_id, ctx)
            except Exception as exc:
                log.error("predict.render_failed", match_id=str(m.id), error=str(exc))
                continue

            phash = stable_prompt_hash(prompt_id, prompt)

            try:
                llm = await router.predict(prompt)
            except ProviderUnavailable as exc:
                log.error("predict.llm_unavailable", match_id=str(m.id), error=str(exc))
                await upsert_prediction(
                    session,
                    match_id=m.id, sport=Sport.CRICKET, model="none",
                    prompt_id=prompt_id, prompt_hash=phash,
                    input_snapshot=ctx, prediction_payload={},
                    raw_confidence=0.0, published_confidence=0.0,
                    status=PredictionStatus.FAILED, generated_at=now,
                )
                continue

            payload_json = json.loads(llm.parsed.model_dump_json())
            await upsert_prediction(
                session,
                match_id=m.id, sport=Sport.CRICKET, model=llm.model,
                prompt_id=prompt_id, prompt_hash=phash,
                input_snapshot=ctx, prediction_payload=payload_json,
                raw_confidence=llm.parsed.confidence,
                published_confidence=llm.parsed.confidence,  # calibration applied at read time
                status=PredictionStatus.READY, generated_at=now,
            )

            cost = calculate_cost_usd(llm.model, llm.tokens_in, llm.tokens_out)
            session.add(LlmCost(
                user_id=None, command="predict_prematch",
                provider="openai" if llm.model.startswith("gpt") else "anthropic",
                model=llm.model, tokens_in=llm.tokens_in, tokens_out=llm.tokens_out,
                cost_usd=cost, occurred_at=now,
            ))
            written += 1

    log.info("predict.window.done", matches=len(matches), written=written)
    return written


async def generate_t_minus_2h() -> int:
    return await generate_predictions_for_window(
        lower_offset=timedelta(hours=1, minutes=45),
        upper_offset=timedelta(hours=2, minutes=15),
    )


async def regenerate_t_minus_30m() -> int:
    """T-30m regeneration: catch toss + confirmed XI updates. Uses upsert; status flips to UPDATED."""
    return await generate_predictions_for_window(
        lower_offset=timedelta(minutes=15),
        upper_offset=timedelta(minutes=45),
    )
```

- [ ] **Step 4: Run test**

```bash
uv run pytest tests/integration/test_prediction_worker.py -v
```

Expected: PASS.

- [ ] **Step 5: Add regen test**

Create `tests/integration/test_prediction_regen.py`:

```python
from datetime import datetime, timedelta, timezone
from unittest.mock import AsyncMock
from uuid import uuid4

import pytest
from sqlalchemy import select

from sportsbot.db.models import (
    Match, MatchStatus, Prediction, PredictionStatus, RawData, RawDataKind, Sport,
)
from sportsbot.llm.openai_client import LlmResult
from sportsbot.llm.schemas import KeyPlayer, PredictionResponse
from sportsbot.predict.worker import generate_predictions_for_window


@pytest.mark.asyncio
async def test_regen_flips_status_to_updated(session, monkeypatch):
    m = Match(
        id=uuid4(), provider_id="m1", sport=Sport.CRICKET, league="IPL",
        start_time=datetime.now(timezone.utc) + timedelta(minutes=25),
        home="Mumbai Indians", away="Chennai Super Kings", venue="Wankhede Stadium",
        status=MatchStatus.SCHEDULED,
    )
    session.add(m)
    session.add(RawData(
        match_id=m.id, kind=RawDataKind.LINEUP,
        payload={"match_id": "m1", "teams": [
            {"team": "Mumbai Indians", "players": []}, {"team": "Chennai Super Kings", "players": []},
        ], "toss_winner": None, "toss_decision": None},
        fetched_at=datetime.now(timezone.utc),
    ))
    await session.flush()

    router = AsyncMock()
    base = PredictionResponse(
        winner="Mumbai Indians", confidence=0.61, headline="x", reasoning="y",
        key_players=[KeyPlayer(name="A", team="Mumbai Indians", role="bat", rationale="form")],
    )
    router.predict.side_effect = [
        LlmResult(parsed=base, model="gpt-4o-mini", tokens_in=1000, tokens_out=200),
        LlmResult(parsed=base.model_copy(update={"confidence": 0.68}),
                  model="gpt-4o-mini", tokens_in=1100, tokens_out=210),
    ]

    from sportsbot.db import session as session_module
    monkeypatch.setattr(session_module, "get_sessionmaker",
        lambda: type("M", (), {"__call__": lambda self: _Ctx(session)})())

    await generate_predictions_for_window(
        router=router, lower_offset=timedelta(minutes=15),
        upper_offset=timedelta(minutes=45), prompt_id="cricket_prematch_v1",
    )
    await generate_predictions_for_window(
        router=router, lower_offset=timedelta(minutes=15),
        upper_offset=timedelta(minutes=45), prompt_id="cricket_prematch_v1",
    )

    preds = (await session.execute(select(Prediction))).scalars().all()
    assert len(preds) == 1
    assert preds[0].status == PredictionStatus.UPDATED
    assert preds[0].raw_confidence == 0.68


class _Ctx:
    def __init__(self, s): self._s = s
    async def __aenter__(self): return self._s
    async def __aexit__(self, *_): return False
```

- [ ] **Step 6: Wire scheduler**

Modify `src/sportsbot/ingest/scheduler.py` — add prediction jobs:

```python
from apscheduler.schedulers.asyncio import AsyncIOScheduler
from apscheduler.triggers.interval import IntervalTrigger

from sportsbot.ingest.context import ingest_context
from sportsbot.ingest.fixtures import ingest_fixtures
from sportsbot.ingest.lineup import ingest_lineup_and_toss
from sportsbot.predict.worker import generate_t_minus_2h, regenerate_t_minus_30m
from sportsbot.calibrate.job import recompute_calibration  # added in next task


def build_scheduler() -> AsyncIOScheduler:
    scheduler = AsyncIOScheduler(timezone="UTC")
    scheduler.add_job(ingest_fixtures, IntervalTrigger(hours=1), id="ingest_fixtures", replace_existing=True)
    scheduler.add_job(ingest_context, IntervalTrigger(minutes=30), id="ingest_context", replace_existing=True)
    scheduler.add_job(ingest_lineup_and_toss, IntervalTrigger(minutes=5), id="ingest_lineup", replace_existing=True)
    scheduler.add_job(generate_t_minus_2h, IntervalTrigger(minutes=15), id="predict_t2h", replace_existing=True)
    scheduler.add_job(regenerate_t_minus_30m, IntervalTrigger(minutes=5), id="predict_regen_t30m", replace_existing=True)
    # Nightly calibration at 02:00 UTC
    from apscheduler.triggers.cron import CronTrigger
    scheduler.add_job(recompute_calibration, CronTrigger(hour=2, minute=0), id="calibrate_nightly", replace_existing=True)
    return scheduler
```

- [ ] **Step 7: Run, commit**

```bash
uv run pytest tests/integration/test_prediction_regen.py tests/integration/test_prediction_worker.py -v
git add src/sportsbot/predict/worker.py src/sportsbot/ingest/scheduler.py tests/integration/test_prediction_regen.py tests/integration/test_prediction_worker.py
git commit -m "feat(predict): T-2h generation + T-30m regen wired to scheduler"
```

---

# Phase 5 — Calibration

### Task 2.13: Calibration math (per-bucket factor)

**Files:**
- Create: `src/sportsbot/calibrate/__init__.py`
- Create: `src/sportsbot/calibrate/job.py`
- Create: `tests/unit/test_calibration_math.py`
- Create: `tests/integration/test_calibration_job.py`

- [ ] **Step 1: Write unit test**

Create `tests/unit/test_calibration_math.py`:

```python
from sportsbot.calibrate.job import bucket_of, compute_factor


def test_bucket_rounds_to_nearest_5_pct():
    assert bucket_of(0.50) == 50
    assert bucket_of(0.524) == 50
    assert bucket_of(0.525) == 55
    assert bucket_of(0.62) == 60
    assert bucket_of(0.78) == 80
    assert bucket_of(0.95) == 95


def test_factor_aligns_quoted_to_observed():
    # Quoted 70% but actually hit 56% → factor should pull published down
    factor = compute_factor(quoted_pct=70, observed_hit_rate=0.56)
    # Multiplicative: published = quoted * factor, target ≈ 0.56 → factor ≈ 0.8
    assert 0.79 < factor < 0.81


def test_factor_floors_above_50():
    # If observed is very low, don't crush published below 0.5 floor
    factor = compute_factor(quoted_pct=70, observed_hit_rate=0.20)
    assert factor >= 0.5 / 0.7
```

- [ ] **Step 2: Implement math first**

```bash
mkdir -p src/sportsbot/calibrate
touch src/sportsbot/calibrate/__init__.py
```

Create `src/sportsbot/calibrate/job.py` (math + job in one file):

```python
from datetime import datetime, timezone

from sqlalchemy import func, select
from sqlalchemy.dialects.postgresql import insert as pg_insert

from sportsbot.db.models import (
    CalibrationFactor, Prediction, Reconciliation, Sport,
)
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger

log = get_logger(__name__)

_BUCKET_STEP = 5
_MIN_SAMPLE = 20  # don't calibrate a bucket until ≥20 reconciled predictions
_FLOOR_PUBLISHED = 0.50


def bucket_of(confidence: float) -> int:
    """Round to nearest 5-pct bucket: 0.62 → 60, 0.625 → 65."""
    return int(round(confidence * 100 / _BUCKET_STEP) * _BUCKET_STEP)


def compute_factor(quoted_pct: int, observed_hit_rate: float) -> float:
    """Multiplicative factor so that quoted * factor ≈ max(observed, floor / quoted)."""
    quoted = quoted_pct / 100
    target = max(observed_hit_rate, _FLOOR_PUBLISHED)
    return target / quoted if quoted > 0 else 1.0


async def recompute_calibration() -> int:
    """Walk reconciled predictions, compute hit rate per (sport, bucket), upsert factor rows."""
    now = datetime.now(timezone.utc)
    written = 0

    async with session_scope() as session:
        # Aggregate hit rate per (sport, bucket)
        bucket_expr = func.cast(
            func.round(Prediction.raw_confidence * 100 / _BUCKET_STEP) * _BUCKET_STEP, Prediction.raw_confidence.type,
        )
        # Use raw SQL for clarity
        rows = await session.execute(
            select(
                Prediction.sport,
                (func.round(Prediction.raw_confidence * 20) * 5).label("bucket"),
                func.count().label("n"),
                func.sum(func.cast(Reconciliation.hit, type_=func.cast(0, Prediction.raw_confidence.type).type)).label("hits"),
            )
            .join(Reconciliation, Reconciliation.prediction_id == Prediction.id)
            .group_by(Prediction.sport, "bucket")
        )

        for sport, bucket, n, hits in rows:
            if n is None or n < _MIN_SAMPLE:
                continue
            observed = float(hits or 0) / float(n)
            factor = compute_factor(int(bucket), observed)
            stmt = pg_insert(CalibrationFactor).values(
                sport=Sport(sport),
                bucket=int(bucket),
                factor=factor,
                sample_size=int(n),
                updated_at_utc=now,
            )
            stmt = stmt.on_conflict_do_update(
                index_elements=["sport", "bucket"],
                set_={
                    "factor": stmt.excluded.factor,
                    "sample_size": stmt.excluded.sample_size,
                    "updated_at_utc": stmt.excluded.updated_at_utc,
                },
            )
            await session.execute(stmt)
            written += 1

    log.info("calibrate.recompute.done", buckets_written=written)
    return written


async def published_confidence_for(session, sport: Sport, raw_confidence: float) -> float:
    """Read-time application of calibration. Returns adjusted publishable confidence."""
    bucket = bucket_of(raw_confidence)
    res = await session.execute(
        select(CalibrationFactor).where(
            CalibrationFactor.sport == sport, CalibrationFactor.bucket == bucket
        )
    )
    cf = res.scalar_one_or_none()
    if cf is None:
        return raw_confidence
    adjusted = raw_confidence * cf.factor
    return max(_FLOOR_PUBLISHED, min(0.95, adjusted))
```

- [ ] **Step 3: Run unit test**

```bash
uv run pytest tests/unit/test_calibration_math.py -v
```

Expected: 3 PASS.

- [ ] **Step 4: Integration test**

Create `tests/integration/test_calibration_job.py`:

```python
from datetime import datetime, timedelta, timezone
from uuid import uuid4

import pytest
from sqlalchemy import select

from sportsbot.calibrate.job import published_confidence_for, recompute_calibration
from sportsbot.db.models import (
    CalibrationFactor, Match, MatchStatus, Prediction, PredictionStatus,
    Reconciliation, Sport,
)


@pytest.mark.asyncio
async def test_recompute_creates_factor_when_sample_sufficient(session, monkeypatch):
    # Seed 25 predictions with confidence 0.70, 14 hits → observed 0.56, expected factor 0.8
    m = Match(id=uuid4(), provider_id="m", sport=Sport.CRICKET, league="IPL",
              start_time=datetime.now(timezone.utc) - timedelta(days=1),
              home="A", away="B", status=MatchStatus.COMPLETED)
    session.add(m)
    await session.flush()

    for i in range(25):
        p = Prediction(
            id=uuid4(), match_id=m.id, sport=Sport.CRICKET, model="gpt-4o-mini",
            prompt_id="cricket_prematch_v1", prompt_hash="x", input_snapshot={}, prediction={},
            raw_confidence=0.70, published_confidence=0.70,
            status=PredictionStatus.READY, generated_at=datetime.now(timezone.utc),
        )
        session.add(p)
        session.add(Reconciliation(
            id=uuid4(), prediction_id=p.id,
            actual_result={}, hit=(i < 14),  # 14/25 = 0.56
            computed_at=datetime.now(timezone.utc),
        ))
    await session.flush()

    from sportsbot.db import session as session_module
    monkeypatch.setattr(session_module, "get_sessionmaker",
        lambda: type("M", (), {"__call__": lambda self: _Ctx(session)})())

    await recompute_calibration()

    res = await session.execute(
        select(CalibrationFactor).where(
            CalibrationFactor.sport == Sport.CRICKET, CalibrationFactor.bucket == 70,
        )
    )
    cf = res.scalar_one()
    assert cf.sample_size == 25
    assert 0.79 < cf.factor < 0.81

    # And the read-time helper should pull a 0.70 raw down accordingly
    pubs = await published_confidence_for(session, Sport.CRICKET, 0.70)
    assert 0.55 < pubs < 0.57


class _Ctx:
    def __init__(self, s): self._s = s
    async def __aenter__(self): return self._s
    async def __aexit__(self, *_): return False
```

- [ ] **Step 5: Run, commit**

```bash
uv run pytest tests/integration/test_calibration_job.py -v
git add src/sportsbot/calibrate/ tests/unit/test_calibration_math.py tests/integration/test_calibration_job.py
git commit -m "feat(calibrate): nightly calibration job with read-time adjustment"
```

---

### Task 2.14: Final verification

- [ ] **Step 1: Full suite + linters**

```bash
uv run ruff check . && uv run mypy src && uv run pytest
```

Expected: green.

- [ ] **Step 2: End-to-end smoke (requires real API keys)**

With `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, and a real `CRICAPI_API_KEY` populated:

```bash
uv run uvicorn sportsbot.app:create_app --factory --port 8000 &
sleep 60  # let scheduler tick once
docker compose exec postgres psql -U sportsbot -d sportsbot -c "SELECT count(*), status FROM predictions GROUP BY status;"
kill %1
```

Expected: at least one row in `predictions` with `status='ready'` if any cricket match is in the T-2h window.

- [ ] **Step 3: Tag**

```bash
git tag plan-02-complete
```

---

## Exit criteria for Plan 02

- [ ] All tests green; coverage ≥80% for `src/sportsbot/llm/`, `src/sportsbot/predict/`, `src/sportsbot/calibrate/`.
- [ ] Cricsheet archive populated under `data/cricsheet/` (one-off bulk download from cricsheet.org).
- [ ] `data/venues.yml` covers IPL home venues at minimum.
- [ ] OpenAI + Anthropic API keys provisioned and in `.env`.
- [ ] One real prediction has been generated end-to-end against a live cricket match.
- [ ] Cost per prediction logged in `llm_costs` and confirmed against the unit-economics estimate (PRD §14 Open Q #2).

## What Plan 03 inherits

- Working pipeline producing cached `predictions` rows.
- LLM Router available for per-request commands (`/analyze`, `/why`).
- Calibration helper `published_confidence_for(session, sport, raw)` for read-side publishing.
- `LlmCost` table for billable-event accounting in Plan 04.
