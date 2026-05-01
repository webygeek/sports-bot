# Plan 03 — Bot Gateway + Commands + Framing Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A working aiogram-based Telegram bot that onboards users (collecting geo + sport prefs), enforces a 7-day Pro trial, serves cached predictions from Plan 02 with geo+sport-aware framing, supports per-request `/analyze` and `/why` against the LLM Router with daily rate limits, and stubs `/subscribe` (real billing wired in Plan 04).

**Architecture:** A single aiogram `Dispatcher` mounted via FastAPI lifespan in long-poll mode for v1 (webhook mode is a Plan 05 deploy concern). Commands are dispatched through middleware: (1) user upsert, (2) entitlement resolution, (3) rate limiting via Redis. Framing is a pure function `(sport, geo) → FramingProfile` that selects copy templates and disclaimer footer. Per-request commands use the LLM Router from Plan 02 with a separate Claude Sonnet primary.

**Tech Stack:** aiogram 3.x, FastAPI lifespan integration, Redis for rate limits + idempotency, Jinja2 for response templates, pytest with `aiogram.dispatcher.dispatcher.Dispatcher` test harness.

**Source spec:** [`docs/superpowers/specs/2026-04-25-sports-intelligence-bot-prd.md`](../specs/2026-04-25-sports-intelligence-bot-prd.md)
**Prerequisites:** [Plan 01](2026-04-25-plan-01-foundations-and-data-ingestor.md) + [Plan 02](2026-04-25-plan-02-prediction-pipeline-and-calibration.md) complete.

---

## File structure added

```
src/sportsbot/
├── bot/
│   ├── __init__.py
│   ├── runtime.py                # Bot + Dispatcher singletons
│   ├── lifespan.py               # FastAPI integration
│   ├── middleware/
│   │   ├── __init__.py
│   │   ├── user.py               # upsert/update User row
│   │   ├── entitlement.py        # resolve tier from trial_ends_at + subscriptions
│   │   └── rate_limit.py         # Redis-backed per-user-per-command counter
│   ├── handlers/
│   │   ├── __init__.py
│   │   ├── onboarding.py         # /start, /settings — geo + sport prefs
│   │   ├── matches.py            # /today, /match, /picks, /alternatives
│   │   ├── analysis.py           # /analyze, /why  (per-request LLM)
│   │   ├── fantasy.py            # /xi  (cricket Pro)
│   │   ├── stats.py              # /stats  (running hit-rate)
│   │   └── subscribe.py          # /subscribe stub
│   ├── framing/
│   │   ├── __init__.py
│   │   ├── profile.py            # FramingProfile + selector
│   │   └── templates.py          # render-functions per profile
│   ├── entitlement.py            # Tier enum + check helpers
│   └── replies.py                # text formatters (markdown, ≤4096 chars)
└── prompts/templates/
    ├── analyze_followup_v1.jinja  # /analyze prompt
    └── why_followup_v1.jinja      # /why prompt
tests/
├── unit/
│   ├── test_framing_profile.py
│   ├── test_replies.py
│   └── test_rate_limit_middleware.py
└── integration/
    ├── test_bot_onboarding.py
    ├── test_bot_today.py
    ├── test_bot_match.py
    ├── test_bot_xi_entitlement.py
    └── test_bot_analyze_ratelimit.py
```

---

# Phase 1 — Bot runtime + lifespan

### Task 3.1: Bot + Dispatcher singletons

**Files:**
- Create: `src/sportsbot/bot/__init__.py`
- Create: `src/sportsbot/bot/runtime.py`

- [ ] **Step 1: Create package**

```bash
mkdir -p src/sportsbot/bot/middleware src/sportsbot/bot/handlers src/sportsbot/bot/framing
touch src/sportsbot/bot/__init__.py src/sportsbot/bot/middleware/__init__.py src/sportsbot/bot/handlers/__init__.py src/sportsbot/bot/framing/__init__.py
```

- [ ] **Step 2: Implement runtime**

Create `src/sportsbot/bot/runtime.py`:

```python
from aiogram import Bot, Dispatcher
from aiogram.client.default import DefaultBotProperties
from aiogram.enums import ParseMode

from sportsbot.config import get_settings

_bot: Bot | None = None
_dispatcher: Dispatcher | None = None


def get_bot() -> Bot:
    global _bot
    if _bot is None:
        token = get_settings().telegram_bot_token
        if not token:
            raise RuntimeError("TELEGRAM_BOT_TOKEN not set")
        _bot = Bot(
            token=token,
            default=DefaultBotProperties(parse_mode=ParseMode.MARKDOWN_V2),
        )
    return _bot


def get_dispatcher() -> Dispatcher:
    global _dispatcher
    if _dispatcher is None:
        _dispatcher = Dispatcher()
        _wire_handlers(_dispatcher)
        _wire_middleware(_dispatcher)
    return _dispatcher


def _wire_handlers(dp: Dispatcher) -> None:
    # Imports are lazy so test code can build dispatchers with selective handlers.
    from sportsbot.bot.handlers import (
        analysis, fantasy, matches, onboarding, stats, subscribe,
    )
    dp.include_router(onboarding.router)
    dp.include_router(matches.router)
    dp.include_router(analysis.router)
    dp.include_router(fantasy.router)
    dp.include_router(stats.router)
    dp.include_router(subscribe.router)


def _wire_middleware(dp: Dispatcher) -> None:
    from sportsbot.bot.middleware.entitlement import EntitlementMiddleware
    from sportsbot.bot.middleware.rate_limit import RateLimitMiddleware
    from sportsbot.bot.middleware.user import UserMiddleware

    dp.message.outer_middleware(UserMiddleware())
    dp.message.outer_middleware(EntitlementMiddleware())
    dp.message.middleware(RateLimitMiddleware())
```

- [ ] **Step 3: Add aiogram dep**

`pyproject.toml` already has `aiogram>=3.13` from Plan 01. Just `uv sync`.

- [ ] **Step 4: Commit**

```bash
git add src/sportsbot/bot/
git commit -m "feat(bot): runtime singletons for Bot + Dispatcher"
```

---

### Task 3.2: Lifespan integration

**Files:**
- Create: `src/sportsbot/bot/lifespan.py`
- Modify: `src/sportsbot/app.py`

- [ ] **Step 1: Implement lifespan**

Create `src/sportsbot/bot/lifespan.py`:

```python
import asyncio

from sportsbot.bot.runtime import get_bot, get_dispatcher
from sportsbot.config import get_settings
from sportsbot.logging_ import get_logger

log = get_logger(__name__)


async def start_polling_in_background() -> asyncio.Task:
    settings = get_settings()
    if not settings.telegram_bot_token:
        log.warning("bot.disabled", reason="TELEGRAM_BOT_TOKEN not set")
        async def _noop():
            return None
        return asyncio.create_task(_noop())

    bot = get_bot()
    dp = get_dispatcher()
    log.info("bot.polling.start")
    return asyncio.create_task(dp.start_polling(bot, handle_signals=False))


async def stop_polling(task: asyncio.Task) -> None:
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        pass
    log.info("bot.polling.stopped")
```

- [ ] **Step 2: Update app.py**

Replace `src/sportsbot/app.py`:

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI

from sportsbot.bot.lifespan import start_polling_in_background, stop_polling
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

    bot_task = await start_polling_in_background()
    try:
        yield
    finally:
        scheduler.shutdown(wait=False)
        await stop_polling(bot_task)
        log.info("app.lifespan.stopped")


def create_app() -> FastAPI:
    configure_logging()
    configure_sentry()
    app = FastAPI(title="Sports Intelligence Bot", version="0.1.0", lifespan=lifespan)
    app.include_router(health_router)
    return app
```

- [ ] **Step 3: Commit**

```bash
git add src/sportsbot/bot/lifespan.py src/sportsbot/app.py
git commit -m "feat(bot): start aiogram polling under FastAPI lifespan"
```

---

# Phase 2 — Entitlement model + middleware

### Task 3.3: Tier enum + entitlement check (in-process; no subscriptions table yet)

**Files:**
- Create: `src/sportsbot/bot/entitlement.py`

- [ ] **Step 1: Implement**

Create `src/sportsbot/bot/entitlement.py`:

```python
from dataclasses import dataclass
from datetime import datetime, timezone
from enum import StrEnum

from sportsbot.db.models import Sport, User


class Tier(StrEnum):
    FREE = "free"
    TRIAL = "trial"
    PRO = "pro"  # set by Plan 04 once subscriptions table exists


@dataclass(frozen=True)
class Entitlement:
    tier: Tier
    sports: frozenset[Sport]   # which sports the user has Pro for; FREE → empty
    can_use_per_request_llm: bool
    daily_per_request_quota: int


# Free-tier sports = ALL sports for headline-only / MotD; per-request LLM disabled.
_FREE_QUOTA = 0
_TRIAL_QUOTA = 10
_PRO_QUOTA = 10


def resolve_entitlement(user: User, now: datetime | None = None) -> Entitlement:
    """v1: trial-only. Plan 04 extends this to read from `subscriptions`."""
    now = now or datetime.now(timezone.utc)
    if user.trial_ends_at and user.trial_ends_at > now:
        return Entitlement(
            tier=Tier.TRIAL,
            sports=frozenset({Sport.CRICKET, Sport.FOOTBALL}),
            can_use_per_request_llm=True,
            daily_per_request_quota=_TRIAL_QUOTA,
        )
    return Entitlement(
        tier=Tier.FREE,
        sports=frozenset(),
        can_use_per_request_llm=False,
        daily_per_request_quota=_FREE_QUOTA,
    )
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/bot/entitlement.py
git commit -m "feat(bot): entitlement model — Tier + resolve_entitlement (trial-aware)"
```

---

### Task 3.4: User middleware (upsert on every message)

**Files:**
- Create: `src/sportsbot/bot/middleware/user.py`

- [ ] **Step 1: Implement**

Create `src/sportsbot/bot/middleware/user.py`:

```python
from datetime import datetime, timedelta, timezone
from typing import Any, Awaitable, Callable

from aiogram import BaseMiddleware
from aiogram.types import TelegramObject, Message
from sqlalchemy import select

from sportsbot.db.models import User
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger

log = get_logger(__name__)
TRIAL_DAYS = 7


class UserMiddleware(BaseMiddleware):
    async def __call__(
        self,
        handler: Callable[[TelegramObject, dict[str, Any]], Awaitable[Any]],
        event: TelegramObject,
        data: dict[str, Any],
    ) -> Any:
        if not isinstance(event, Message) or event.from_user is None:
            return await handler(event, data)

        async with session_scope() as session:
            res = await session.execute(select(User).where(User.telegram_id == event.from_user.id))
            user = res.scalar_one_or_none()
            now = datetime.now(timezone.utc)
            if user is None:
                user = User(
                    telegram_id=event.from_user.id,
                    sport_prefs=[],  # set in onboarding
                    trial_ends_at=now + timedelta(days=TRIAL_DAYS),
                )
                session.add(user)
                await session.flush()
                log.info("user.created", telegram_id=event.from_user.id)

            data["user"] = user
            data["session"] = session
            return await handler(event, data)
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/bot/middleware/user.py
git commit -m "feat(bot): UserMiddleware — upsert on every message, 7-day trial on creation"
```

---

### Task 3.5: Entitlement middleware

**Files:**
- Create: `src/sportsbot/bot/middleware/entitlement.py`

- [ ] **Step 1: Implement**

Create `src/sportsbot/bot/middleware/entitlement.py`:

```python
from typing import Any, Awaitable, Callable

from aiogram import BaseMiddleware
from aiogram.types import TelegramObject

from sportsbot.bot.entitlement import resolve_entitlement


class EntitlementMiddleware(BaseMiddleware):
    async def __call__(
        self,
        handler: Callable[[TelegramObject, dict[str, Any]], Awaitable[Any]],
        event: TelegramObject,
        data: dict[str, Any],
    ) -> Any:
        user = data.get("user")
        if user is None:
            return await handler(event, data)
        data["entitlement"] = resolve_entitlement(user)
        return await handler(event, data)
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/bot/middleware/entitlement.py
git commit -m "feat(bot): EntitlementMiddleware — annotate request data"
```

---

### Task 3.6: Rate-limit middleware (Redis-backed)

**Files:**
- Create: `src/sportsbot/bot/middleware/rate_limit.py`
- Create: `tests/unit/test_rate_limit_middleware.py`

- [ ] **Step 1: Write failing test**

Create `tests/unit/test_rate_limit_middleware.py`:

```python
from unittest.mock import AsyncMock

import pytest

from sportsbot.bot.middleware.rate_limit import RateLimitExceeded, increment_and_check


@pytest.mark.asyncio
async def test_within_quota_passes():
    redis = AsyncMock()
    redis.incr.return_value = 5
    redis.expire.return_value = True
    await increment_and_check(redis, key="rl:user-1:analyze", quota=10, ttl_s=86400)


@pytest.mark.asyncio
async def test_quota_exceeded_raises():
    redis = AsyncMock()
    redis.incr.return_value = 11
    with pytest.raises(RateLimitExceeded) as exc:
        await increment_and_check(redis, key="rl:user-1:analyze", quota=10, ttl_s=86400)
    assert "10" in str(exc.value)
```

- [ ] **Step 2: Run to confirm fail**

```bash
uv run pytest tests/unit/test_rate_limit_middleware.py -v
```

- [ ] **Step 3: Implement**

Create `src/sportsbot/bot/middleware/rate_limit.py`:

```python
from typing import Any, Awaitable, Callable

from aiogram import BaseMiddleware
from aiogram.types import Message, TelegramObject
from redis.asyncio import Redis, from_url

from sportsbot.config import get_settings


_PER_REQUEST_COMMANDS = {"analyze", "why"}


class RateLimitExceeded(Exception):
    pass


async def increment_and_check(redis: Redis, key: str, quota: int, ttl_s: int) -> None:
    n = await redis.incr(key)
    if n == 1:
        await redis.expire(key, ttl_s)
    if n > quota:
        raise RateLimitExceeded(f"quota={quota} exceeded (count={n})")


class RateLimitMiddleware(BaseMiddleware):
    """Counts /analyze + /why combined under a single bucket per user per UTC day."""

    def __init__(self):
        self._redis: Redis | None = None

    async def _get_redis(self) -> Redis:
        if self._redis is None:
            self._redis = from_url(get_settings().redis_url)
        return self._redis

    async def __call__(
        self,
        handler: Callable[[TelegramObject, dict[str, Any]], Awaitable[Any]],
        event: TelegramObject,
        data: dict[str, Any],
    ) -> Any:
        if not isinstance(event, Message) or not event.text:
            return await handler(event, data)
        cmd = event.text.lstrip("/").split(maxsplit=1)[0].split("@", 1)[0].lower()
        if cmd not in _PER_REQUEST_COMMANDS:
            return await handler(event, data)

        user = data.get("user")
        ent = data.get("entitlement")
        if user is None or ent is None:
            return await handler(event, data)

        from datetime import datetime, timezone
        day = datetime.now(timezone.utc).strftime("%Y-%m-%d")
        key = f"rl:{user.id}:per_request:{day}"
        redis = await self._get_redis()

        try:
            await increment_and_check(redis, key=key, quota=ent.daily_per_request_quota, ttl_s=86400)
        except RateLimitExceeded:
            await event.answer(
                "You\\'ve hit today\\'s limit for `/analyze` and `/why` combined "
                f"\\({ent.daily_per_request_quota}/day\\)\\. Resets at 00:00 UTC\\."
            )
            return None
        return await handler(event, data)
```

- [ ] **Step 4: Run, commit**

```bash
uv run pytest tests/unit/test_rate_limit_middleware.py -v
git add src/sportsbot/bot/middleware/rate_limit.py tests/unit/test_rate_limit_middleware.py
git commit -m "feat(bot): RateLimitMiddleware — Redis counter per user per UTC day"
```

---

# Phase 3 — Framing layer

### Task 3.7: FramingProfile selector

**Files:**
- Create: `src/sportsbot/bot/framing/profile.py`
- Create: `tests/unit/test_framing_profile.py`

- [ ] **Step 1: Write failing test**

Create `tests/unit/test_framing_profile.py`:

```python
from sportsbot.bot.framing.profile import FramingProfile, select_profile
from sportsbot.db.models import Sport


def test_cricket_india_is_soft_fantasy():
    p = select_profile(sport=Sport.CRICKET, geo="IN")
    assert p.tone == "soft"
    assert p.fantasy_visible is True
    assert p.bet_language is False


def test_cricket_uk_still_soft():
    # Cricket framing is soft globally per PRD §3.
    p = select_profile(sport=Sport.CRICKET, geo="GB")
    assert p.tone == "soft"
    assert p.bet_language is False


def test_football_uk_is_hard_tipster():
    p = select_profile(sport=Sport.FOOTBALL, geo="GB")
    assert p.tone == "hard"
    assert p.bet_language is True
    assert p.disclaimer_kind == "regulated"


def test_football_india_is_soft():
    p = select_profile(sport=Sport.FOOTBALL, geo="IN")
    assert p.tone == "soft"
    assert p.bet_language is False


def test_unknown_geo_defaults_to_soft():
    p = select_profile(sport=Sport.FOOTBALL, geo=None)
    assert p.tone == "soft"
```

- [ ] **Step 2: Confirm fail**

```bash
uv run pytest tests/unit/test_framing_profile.py -v
```

- [ ] **Step 3: Implement**

Create `src/sportsbot/bot/framing/profile.py`:

```python
from dataclasses import dataclass
from typing import Literal

from sportsbot.db.models import Sport


# Geos where football tipster framing is allowed per PRD §3.
_REGULATED_FOOTBALL_GEOS: frozenset[str] = frozenset({
    "GB", "IE", "DE", "FR", "ES", "IT", "NL", "BE", "PT", "SE", "DK", "FI", "NO",
    "AU", "NZ", "CA",  # CA varies by province; conservative legal review per PRD
    # US is opt-in per state — handled separately in Plan 06; default off for "US"
})


@dataclass(frozen=True)
class FramingProfile:
    tone: Literal["soft", "hard"]
    bet_language: bool
    fantasy_visible: bool
    disclaimer_kind: Literal["informational", "regulated"]


def select_profile(sport: Sport, geo: str | None) -> FramingProfile:
    if sport == Sport.CRICKET:
        return FramingProfile(
            tone="soft",
            bet_language=False,
            fantasy_visible=True,
            disclaimer_kind="informational",
        )
    # football
    if geo and geo.upper() in _REGULATED_FOOTBALL_GEOS:
        return FramingProfile(
            tone="hard",
            bet_language=True,
            fantasy_visible=False,
            disclaimer_kind="regulated",
        )
    return FramingProfile(
        tone="soft",
        bet_language=False,
        fantasy_visible=False,
        disclaimer_kind="informational",
    )
```

- [ ] **Step 4: Run, commit**

```bash
uv run pytest tests/unit/test_framing_profile.py -v
git add src/sportsbot/bot/framing/profile.py tests/unit/test_framing_profile.py
git commit -m "feat(bot): FramingProfile selector for sport+geo"
```

---

### Task 3.8: Reply formatters

**Files:**
- Create: `src/sportsbot/bot/replies.py`
- Create: `tests/unit/test_replies.py`

- [ ] **Step 1: Write test**

Create `tests/unit/test_replies.py`:

```python
from sportsbot.bot.framing.profile import FramingProfile
from sportsbot.bot.replies import format_match_prediction


def _profile_soft():
    return FramingProfile(tone="soft", bet_language=False, fantasy_visible=True, disclaimer_kind="informational")


def _profile_hard():
    return FramingProfile(tone="hard", bet_language=True, fantasy_visible=False, disclaimer_kind="regulated")


def test_soft_uses_analysis_words():
    text = format_match_prediction(
        match_label="MI vs CSK", winner="Mumbai Indians", confidence=0.62,
        headline="MI win at home.", reasoning="Strong batting.",
        published_confidence=0.62, profile=_profile_soft(),
    )
    assert "Prediction" in text or "Pick" in text
    assert "bet" not in text.lower()
    assert "informational" in text.lower() or "Not gambling" in text or "informational" in text


def test_hard_uses_bet_language():
    text = format_match_prediction(
        match_label="ARS vs CHE", winner="Arsenal", confidence=0.62,
        headline="Arsenal win.", reasoning="Form + xG.",
        published_confidence=0.62, profile=_profile_hard(),
    )
    assert "Pick" in text or "Bet" in text
    assert "18+" in text or "Gamble responsibly" in text


def test_message_is_under_telegram_limit():
    text = format_match_prediction(
        match_label="x" * 100, winner="A", confidence=0.7,
        headline="h" * 100, reasoning="r" * 500,
        published_confidence=0.7, profile=_profile_soft(),
    )
    assert len(text) < 4096
```

- [ ] **Step 2: Implement**

Create `src/sportsbot/bot/replies.py`:

```python
from sportsbot.bot.framing.profile import FramingProfile

_INFO_DISCLAIMER = "_For informational purposes only\\. Not gambling advice\\._"
_REG_DISCLAIMER = "_18\\+\\. Gamble responsibly\\. begambleaware\\.org_"


def _esc(s: str) -> str:
    """Escape for Telegram MarkdownV2."""
    out = []
    for c in s:
        if c in r"\_*[]()~`>#+-=|{}.!":
            out.append("\\" + c)
        else:
            out.append(c)
    return "".join(out)


def format_match_prediction(
    *,
    match_label: str,
    winner: str,
    confidence: float,
    headline: str,
    reasoning: str,
    published_confidence: float,
    profile: FramingProfile,
) -> str:
    label = "Pick" if profile.tone == "hard" else "Prediction"
    pct = int(round(published_confidence * 100))
    disclaimer = _REG_DISCLAIMER if profile.disclaimer_kind == "regulated" else _INFO_DISCLAIMER

    parts = [
        f"*{_esc(match_label)}*",
        f"*{label}:* {_esc(winner)}  \\({pct}%\\)",
        f"_{_esc(headline)}_",
        "",
        _esc(reasoning),
        "",
        disclaimer,
    ]
    text = "\n".join(parts)
    if len(text) > 4096:
        text = text[:4090] + "\\.\\.\\."
    return text
```

- [ ] **Step 3: Run, commit**

```bash
uv run pytest tests/unit/test_replies.py -v
git add src/sportsbot/bot/replies.py tests/unit/test_replies.py
git commit -m "feat(bot): MarkdownV2 reply formatter with framing-aware copy"
```

---

# Phase 4 — Onboarding handler

### Task 3.9: /start + /settings (geo + sport prefs)

**Files:**
- Create: `src/sportsbot/bot/handlers/onboarding.py`
- Create: `tests/integration/test_bot_onboarding.py`

- [ ] **Step 1: Implement onboarding handler**

Create `src/sportsbot/bot/handlers/onboarding.py`:

```python
from aiogram import F, Router
from aiogram.filters import Command
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import State, StatesGroup
from aiogram.types import KeyboardButton, Message, ReplyKeyboardMarkup, ReplyKeyboardRemove
from sqlalchemy.ext.asyncio import AsyncSession

from sportsbot.db.models import Sport, User

router = Router()


class Onboarding(StatesGroup):
    awaiting_geo = State()
    awaiting_sports = State()


_GEO_KB = ReplyKeyboardMarkup(
    keyboard=[
        [KeyboardButton(text="🇮🇳 India"), KeyboardButton(text="🇬🇧 UK")],
        [KeyboardButton(text="🇪🇺 EU"), KeyboardButton(text="🇦🇺 Australia / NZ")],
        [KeyboardButton(text="🌍 Other")],
    ],
    resize_keyboard=True, one_time_keyboard=True,
)

_GEO_MAP = {
    "🇮🇳 India": "IN",
    "🇬🇧 UK": "GB",
    "🇪🇺 EU": "DE",
    "🇦🇺 Australia / NZ": "AU",
    "🌍 Other": "ZZ",
}

_SPORTS_KB = ReplyKeyboardMarkup(
    keyboard=[[KeyboardButton(text="🏏 Cricket"), KeyboardButton(text="⚽ Football")],
              [KeyboardButton(text="Both")]],
    resize_keyboard=True, one_time_keyboard=True,
)

_SPORTS_MAP = {
    "🏏 Cricket": [Sport.CRICKET],
    "⚽ Football": [Sport.FOOTBALL],
    "Both": [Sport.CRICKET, Sport.FOOTBALL],
}


@router.message(Command("start"))
async def start(message: Message, state: FSMContext, **_) -> None:
    await message.answer(
        "Welcome to *Sports Intelligence Bot*\\.\n\n"
        "I deliver pre\\-match predictions and analysis for cricket and football, "
        "with a 7\\-day Pro trial on signup\\.\n\n"
        "First — where are you watching from?",
        reply_markup=_GEO_KB,
    )
    await state.set_state(Onboarding.awaiting_geo)


@router.message(Onboarding.awaiting_geo)
async def set_geo(message: Message, state: FSMContext, user: User, session: AsyncSession, **_) -> None:
    code = _GEO_MAP.get((message.text or "").strip(), "ZZ")
    user.geo = code
    await session.flush()
    await message.answer("Which sports?", reply_markup=_SPORTS_KB)
    await state.set_state(Onboarding.awaiting_sports)


@router.message(Onboarding.awaiting_sports)
async def set_sports(message: Message, state: FSMContext, user: User, session: AsyncSession, **_) -> None:
    sports = _SPORTS_MAP.get((message.text or "").strip())
    if sports is None:
        await message.answer("Pick one of the buttons.", reply_markup=_SPORTS_KB)
        return
    user.sport_prefs = [s.value for s in sports]
    await session.flush()
    await message.answer(
        "Set\\. Try `/today` for today\\'s predictions or `/match <id>` for a specific match\\.\n\n"
        "Your 7\\-day Pro trial is active — full access to all matches, fantasy XI, and `/analyze`\\.",
        reply_markup=ReplyKeyboardRemove(),
    )
    await state.clear()


@router.message(Command("settings"))
async def settings(message: Message, state: FSMContext, **_) -> None:
    await message.answer("Update your geo:", reply_markup=_GEO_KB)
    await state.set_state(Onboarding.awaiting_geo)
```

- [ ] **Step 2: Write integration test**

Create `tests/integration/test_bot_onboarding.py`:

```python
import pytest
from aiogram import Dispatcher
from aiogram.fsm.storage.memory import MemoryStorage
from aiogram.types import Chat, Message, Update, User as TgUser
from sqlalchemy import select

from sportsbot.bot.handlers import onboarding
from sportsbot.db.models import User


@pytest.fixture
def dp():
    d = Dispatcher(storage=MemoryStorage())
    d.include_router(onboarding.router)
    return d


def _msg(text: str, *, telegram_id: int = 11) -> Update:
    return Update(
        update_id=1,
        message=Message(
            message_id=1,
            date=0,
            chat=Chat(id=telegram_id, type="private"),
            from_user=TgUser(id=telegram_id, is_bot=False, first_name="Test"),
            text=text,
        ),
    )


@pytest.mark.asyncio
async def test_full_onboarding_flow(session, dp, monkeypatch):
    # Patch session_scope to use the test session
    from sportsbot.db import session as session_module
    monkeypatch.setattr(session_module, "get_sessionmaker",
        lambda: type("M", (), {"__call__": lambda self: _Ctx(session)})())

    # Insert the user directly (bypassing UserMiddleware which is wired in runtime, not test dispatcher)
    from datetime import datetime, timedelta, timezone
    u = User(telegram_id=11, sport_prefs=[], trial_ends_at=datetime.now(timezone.utc) + timedelta(days=7))
    session.add(u); await session.flush()

    bot_stub = _BotStub()

    await dp.feed_update(bot_stub, _msg("/start"))
    assert any("watching from" in m for m in bot_stub.sent)

    # The handler signatures expect `user` and `session` from middleware. The test
    # dispatcher doesn't include UserMiddleware so we feed updates with workflow_data:
    await dp.feed_update(
        bot_stub,
        _msg("🇮🇳 India"),
        user=u, session=session,
    )
    assert u.geo == "IN"

    await dp.feed_update(bot_stub, _msg("Both"), user=u, session=session)
    assert sorted(u.sport_prefs) == ["cricket", "football"]


class _BotStub:
    def __init__(self):
        self.sent: list[str] = []

    async def send_message(self, chat_id, text, **_):
        self.sent.append(text)


class _Ctx:
    def __init__(self, s): self._s = s
    async def __aenter__(self): return self._s
    async def __aexit__(self, *_): return False
```

> Note: aiogram's `feed_update` requires a real `Bot` for replying. For unit-level testing of onboarding business logic, prefer calling the handler functions directly with stub `Message` objects. Restructure if `feed_update` proves too brittle — see Task 3.13.

- [ ] **Step 3: Commit**

```bash
git add src/sportsbot/bot/handlers/onboarding.py tests/integration/test_bot_onboarding.py
git commit -m "feat(bot): /start and /settings onboarding with geo + sport prefs"
```

---

# Phase 5 — Match-serving handlers

### Task 3.10: /today + /match (cached read path)

**Files:**
- Create: `src/sportsbot/bot/handlers/matches.py`
- Create: `tests/integration/test_bot_today.py`
- Create: `tests/integration/test_bot_match.py`

- [ ] **Step 1: Implement handlers**

Create `src/sportsbot/bot/handlers/matches.py`:

```python
from datetime import datetime, timedelta, timezone

from aiogram import Router
from aiogram.filters import Command, CommandObject
from aiogram.types import Message
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from sportsbot.bot.entitlement import Entitlement, Tier
from sportsbot.bot.framing.profile import select_profile
from sportsbot.bot.replies import format_match_prediction
from sportsbot.calibrate.job import published_confidence_for
from sportsbot.db.models import Match, MatchStatus, Prediction, Sport, User

router = Router()


def _user_sports(user: User) -> set[Sport]:
    out: set[Sport] = set()
    for s in user.sport_prefs or []:
        try:
            out.add(Sport(s))
        except ValueError:
            continue
    return out


@router.message(Command("today"))
async def today(message: Message, user: User, entitlement: Entitlement, session: AsyncSession, **_) -> None:
    sports = _user_sports(user) or {Sport.CRICKET}
    now = datetime.now(timezone.utc)
    end = now + timedelta(hours=24)

    res = await session.execute(
        select(Match, Prediction)
        .join(Prediction, Prediction.match_id == Match.id)
        .where(
            Match.sport.in_(sports),
            Match.start_time >= now,
            Match.start_time <= end,
            Match.status == MatchStatus.SCHEDULED,
        )
        .order_by(Match.start_time)
    )
    rows = res.all()

    if not rows:
        await message.answer("No predictions ready in the next 24h\\. Try again later\\.")
        return

    if entitlement.tier == Tier.FREE:
        # Free users see only the Match-of-Day per sport (one per sport, soonest)
        seen: set[Sport] = set()
        filtered = []
        for m, p in rows:
            if m.sport in seen:
                continue
            filtered.append((m, p))
            seen.add(m.sport)
        rows = filtered

    for match, pred in rows:
        profile = select_profile(sport=match.sport, geo=user.geo)
        published = await published_confidence_for(session, match.sport, pred.raw_confidence)
        text = format_match_prediction(
            match_label=f"{match.home} vs {match.away}",
            winner=pred.prediction.get("winner", ""),
            confidence=pred.raw_confidence,
            headline=pred.prediction.get("headline", ""),
            reasoning=pred.prediction.get("reasoning", ""),
            published_confidence=published,
            profile=profile,
        )
        await message.answer(text)


@router.message(Command("match"))
async def match(
    message: Message, command: CommandObject, user: User,
    entitlement: Entitlement, session: AsyncSession, **_,
) -> None:
    if not command.args:
        await message.answer("Usage: `/match <provider_id>`")
        return
    pid = command.args.strip()
    res = await session.execute(
        select(Match, Prediction).join(Prediction, Prediction.match_id == Match.id)
        .where(Match.provider_id == pid)
    )
    row = res.first()
    if row is None:
        await message.answer("Match not found or no prediction yet\\.")
        return
    match, pred = row
    profile = select_profile(sport=match.sport, geo=user.geo)
    published = await published_confidence_for(session, match.sport, pred.raw_confidence)

    if entitlement.tier == Tier.FREE:
        # Headline-only — strip reasoning, replace with paywall tease
        text = format_match_prediction(
            match_label=f"{match.home} vs {match.away}",
            winner=pred.prediction.get("winner", ""),
            confidence=pred.raw_confidence,
            headline=pred.prediction.get("headline", ""),
            reasoning="🔒 Reasoning available with Pro\\. Try /subscribe\\.",
            published_confidence=published,
            profile=profile,
        )
    else:
        text = format_match_prediction(
            match_label=f"{match.home} vs {match.away}",
            winner=pred.prediction.get("winner", ""),
            confidence=pred.raw_confidence,
            headline=pred.prediction.get("headline", ""),
            reasoning=pred.prediction.get("reasoning", ""),
            published_confidence=published,
            profile=profile,
        )
    await message.answer(text)


@router.message(Command("picks"))
async def picks(message: Message, user: User, entitlement: Entitlement, session: AsyncSession, **_) -> None:
    if entitlement.tier == Tier.FREE:
        await message.answer("`/picks` is Pro\\. Try /subscribe \\(or use your 7\\-day trial via /start\\)\\.")
        return
    # Pro: top-5 highest-confidence predictions in next 24h across user's sports
    sports = _user_sports(user) or {Sport.CRICKET, Sport.FOOTBALL}
    now = datetime.now(timezone.utc)
    res = await session.execute(
        select(Match, Prediction).join(Prediction, Prediction.match_id == Match.id)
        .where(Match.sport.in_(sports), Match.start_time >= now, Match.start_time <= now + timedelta(hours=24))
        .order_by(Prediction.raw_confidence.desc()).limit(5)
    )
    rows = res.all()
    if not rows:
        await message.answer("No high\\-conviction picks in the next 24h\\.")
        return
    for match, pred in rows:
        profile = select_profile(sport=match.sport, geo=user.geo)
        published = await published_confidence_for(session, match.sport, pred.raw_confidence)
        text = format_match_prediction(
            match_label=f"{match.home} vs {match.away}",
            winner=pred.prediction.get("winner", ""),
            confidence=pred.raw_confidence,
            headline=pred.prediction.get("headline", ""),
            reasoning=pred.prediction.get("reasoning", ""),
            published_confidence=published,
            profile=profile,
        )
        await message.answer(text)


@router.message(Command("alternatives"))
async def alternatives(message: Message, user: User, entitlement: Entitlement, session: AsyncSession, command: CommandObject, **_) -> None:
    if entitlement.tier == Tier.FREE:
        await message.answer("`/alternatives` is Pro\\. Try /subscribe\\.")
        return
    if not command.args:
        await message.answer("Usage: `/alternatives <provider_id>`")
        return
    res = await session.execute(
        select(Match, Prediction).join(Prediction, Prediction.match_id == Match.id)
        .where(Match.provider_id == command.args.strip())
    )
    row = res.first()
    if row is None:
        await message.answer("Match not found\\.")
        return
    _, pred = row
    risks = pred.prediction.get("risk_flags", [])
    gaps = pred.prediction.get("data_gaps", [])
    keys = pred.prediction.get("key_players", [])
    parts = ["*Contrarian view & risk*"]
    if risks:
        parts.append("Risks: " + ", ".join(risks))
    if gaps:
        parts.append("Data gaps: " + ", ".join(gaps))
    if keys:
        parts.append("Key players to watch:")
        for k in keys[:4]:
            parts.append(f"• {k.get('name', '')} \\({k.get('team', '')}\\) — {k.get('rationale', '')}")
    await message.answer("\n".join(parts))
```

- [ ] **Step 2: Integration test for /today**

Create `tests/integration/test_bot_today.py`:

```python
from datetime import datetime, timedelta, timezone
from uuid import uuid4

import pytest
from aiogram import Dispatcher
from aiogram.types import Chat, Message, Update, User as TgUser

from sportsbot.bot.entitlement import Entitlement, Tier
from sportsbot.bot.handlers import matches as handlers_matches
from sportsbot.db.models import (
    Match, MatchStatus, Prediction, PredictionStatus, Sport, User,
)


@pytest.fixture
def dp():
    d = Dispatcher()
    d.include_router(handlers_matches.router)
    return d


@pytest.mark.asyncio
async def test_today_returns_all_for_trial_user(session, dp):
    user = User(id=uuid4(), telegram_id=42, sport_prefs=["cricket"],
                geo="IN", trial_ends_at=datetime.now(timezone.utc) + timedelta(days=5))
    session.add(user)
    m1 = Match(id=uuid4(), provider_id="m1", sport=Sport.CRICKET, league="IPL",
               start_time=datetime.now(timezone.utc) + timedelta(hours=3),
               home="A", away="B", status=MatchStatus.SCHEDULED)
    m2 = Match(id=uuid4(), provider_id="m2", sport=Sport.CRICKET, league="IPL",
               start_time=datetime.now(timezone.utc) + timedelta(hours=8),
               home="C", away="D", status=MatchStatus.SCHEDULED)
    session.add_all([m1, m2])
    for m, conf in [(m1, 0.62), (m2, 0.71)]:
        session.add(Prediction(
            id=uuid4(), match_id=m.id, sport=Sport.CRICKET, model="x",
            prompt_id="cricket_prematch_v1", prompt_hash="h",
            input_snapshot={}, prediction={"winner": m.home, "headline": "h", "reasoning": "r"},
            raw_confidence=conf, published_confidence=conf,
            status=PredictionStatus.READY, generated_at=datetime.now(timezone.utc),
        ))
    await session.flush()

    ent = Entitlement(tier=Tier.TRIAL, sports=frozenset({Sport.CRICKET}),
                      can_use_per_request_llm=True, daily_per_request_quota=10)
    bot = _BotStub()
    upd = Update(update_id=1, message=Message(
        message_id=1, date=0, chat=Chat(id=42, type="private"),
        from_user=TgUser(id=42, is_bot=False, first_name="t"), text="/today",
    ))
    await dp.feed_update(bot, upd, user=user, entitlement=ent, session=session)
    assert len(bot.sent) == 2  # both matches


@pytest.mark.asyncio
async def test_today_free_user_gets_motd_only(session, dp):
    user = User(id=uuid4(), telegram_id=43, sport_prefs=["cricket"],
                geo="IN", trial_ends_at=datetime.now(timezone.utc) - timedelta(days=1))
    session.add(user)
    m1 = Match(id=uuid4(), provider_id="m1", sport=Sport.CRICKET, league="IPL",
               start_time=datetime.now(timezone.utc) + timedelta(hours=3),
               home="A", away="B", status=MatchStatus.SCHEDULED)
    m2 = Match(id=uuid4(), provider_id="m2", sport=Sport.CRICKET, league="IPL",
               start_time=datetime.now(timezone.utc) + timedelta(hours=8),
               home="C", away="D", status=MatchStatus.SCHEDULED)
    session.add_all([m1, m2])
    for m in [m1, m2]:
        session.add(Prediction(
            id=uuid4(), match_id=m.id, sport=Sport.CRICKET, model="x",
            prompt_id="cricket_prematch_v1", prompt_hash="h",
            input_snapshot={}, prediction={"winner": m.home, "headline": "h", "reasoning": "r"},
            raw_confidence=0.6, published_confidence=0.6,
            status=PredictionStatus.READY, generated_at=datetime.now(timezone.utc),
        ))
    await session.flush()

    ent = Entitlement(tier=Tier.FREE, sports=frozenset(), can_use_per_request_llm=False, daily_per_request_quota=0)
    bot = _BotStub()
    upd = Update(update_id=2, message=Message(
        message_id=2, date=0, chat=Chat(id=43, type="private"),
        from_user=TgUser(id=43, is_bot=False, first_name="t"), text="/today",
    ))
    await dp.feed_update(bot, upd, user=user, entitlement=ent, session=session)
    assert len(bot.sent) == 1  # MotD only


class _BotStub:
    def __init__(self): self.sent = []
    async def send_message(self, chat_id, text, **_):
        self.sent.append(text)
```

- [ ] **Step 3: Match-handler test**

Create `tests/integration/test_bot_match.py` mirroring above with `/match <provider_id>` cases for trial vs free (free should get headline-only with paywall tease).

- [ ] **Step 4: Run + commit**

```bash
uv run pytest tests/integration/test_bot_today.py -v
git add src/sportsbot/bot/handlers/matches.py tests/integration/test_bot_today.py tests/integration/test_bot_match.py
git commit -m "feat(bot): /today /match /picks /alternatives with tier-aware filtering"
```

---

### Task 3.11: /xi (cricket fantasy XI, Pro only)

**Files:**
- Create: `src/sportsbot/bot/handlers/fantasy.py`
- Create: `tests/integration/test_bot_xi_entitlement.py`

- [ ] **Step 1: Implement**

Create `src/sportsbot/bot/handlers/fantasy.py`:

```python
from aiogram import Router
from aiogram.filters import Command, CommandObject
from aiogram.types import Message
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from sportsbot.bot.entitlement import Entitlement, Tier
from sportsbot.db.models import Match, Prediction, Sport, User

router = Router()


@router.message(Command("xi"))
async def xi(
    message: Message, command: CommandObject, user: User,
    entitlement: Entitlement, session: AsyncSession, **_,
) -> None:
    if entitlement.tier == Tier.FREE:
        await message.answer("`/xi` is Pro\\. Try /subscribe\\.")
        return
    if Sport.CRICKET not in entitlement.sports:
        await message.answer("`/xi` requires a Cricket Pro subscription\\.")
        return
    if not command.args:
        await message.answer("Usage: `/xi <provider_id>`")
        return
    res = await session.execute(
        select(Match, Prediction).join(Prediction, Prediction.match_id == Match.id)
        .where(Match.provider_id == command.args.strip(), Match.sport == Sport.CRICKET)
    )
    row = res.first()
    if row is None:
        await message.answer("Cricket match not found\\.")
        return
    _, pred = row
    xi_list = pred.prediction.get("fantasy_xi") or []
    if not xi_list:
        await message.answer("Fantasy XI not available — lineup not yet confirmed\\.")
        return
    lines = ["*Recommended Dream11 XI*"]
    for p in xi_list:
        marker = ""
        if p.get("is_captain"):
            marker = " \\(C\\)"
        elif p.get("is_vice_captain"):
            marker = " \\(VC\\)"
        lines.append(f"• {p.get('name', '')} \\({p.get('team', '')}\\) — {p.get('credits', 0):.1f}{marker}")
    await message.answer("\n".join(lines))
```

- [ ] **Step 2: Test entitlement gating**

Create `tests/integration/test_bot_xi_entitlement.py`:

```python
from datetime import datetime, timedelta, timezone
from uuid import uuid4

import pytest
from aiogram import Dispatcher
from aiogram.types import Chat, Message, Update, User as TgUser

from sportsbot.bot.entitlement import Entitlement, Tier
from sportsbot.bot.handlers import fantasy
from sportsbot.db.models import (
    Match, MatchStatus, Prediction, PredictionStatus, Sport, User,
)


@pytest.fixture
def dp():
    d = Dispatcher()
    d.include_router(fantasy.router)
    return d


@pytest.mark.asyncio
async def test_xi_blocks_free_user(session, dp):
    user = User(id=uuid4(), telegram_id=44, sport_prefs=["cricket"], geo="IN", trial_ends_at=None)
    session.add(user); await session.flush()
    ent = Entitlement(tier=Tier.FREE, sports=frozenset(), can_use_per_request_llm=False, daily_per_request_quota=0)
    bot = _BotStub()
    upd = Update(update_id=1, message=Message(
        message_id=1, date=0, chat=Chat(id=44, type="private"),
        from_user=TgUser(id=44, is_bot=False, first_name="t"), text="/xi m1",
    ))
    await dp.feed_update(bot, upd, user=user, entitlement=ent, session=session)
    assert any("Pro" in s for s in bot.sent)


class _BotStub:
    def __init__(self): self.sent = []
    async def send_message(self, chat_id, text, **_): self.sent.append(text)
```

- [ ] **Step 3: Commit**

```bash
git add src/sportsbot/bot/handlers/fantasy.py tests/integration/test_bot_xi_entitlement.py
git commit -m "feat(bot): /xi handler with cricket-Pro entitlement gating"
```

---

# Phase 6 — Per-request commands

### Task 3.12: /analyze + /why prompts and handler

**Files:**
- Create: `src/sportsbot/prompts/templates/analyze_followup_v1.jinja`
- Create: `src/sportsbot/prompts/templates/why_followup_v1.jinja`
- Modify: `src/sportsbot/prompts/registry.py`
- Create: `src/sportsbot/bot/handlers/analysis.py`
- Create: `tests/integration/test_bot_analyze_ratelimit.py`

- [ ] **Step 1: Add templates**

Create `src/sportsbot/prompts/templates/analyze_followup_v1.jinja`:

```jinja
You are doing a deeper-dive analysis on a sports match where a base prediction already exists. Use the BASE prediction as your prior; identify what could change, who the swing factors are, and risk-rate it. Output strict JSON via the submit_prediction tool / response schema.

MATCH
- {{ match.home }} vs {{ match.away }}, {{ match.start_time_iso }}, {{ match.venue }}

BASE PREDICTION
- Winner: {{ base.winner }} ({{ "%.0f"|format(base.confidence * 100) }}% raw)
- Reasoning: {{ base.reasoning }}

LATEST DATA
{% if lineup %}- Lineup confirmed; toss: {{ lineup.toss_winner or "TBD" }}{% endif %}
{% if data_gaps %}- Open gaps: {{ data_gaps | join(", ") }}{% endif %}

INSTRUCTION
Re-confirm or revise the prediction; expand reasoning to 4-6 sentences; identify 3-5 swing factors as key_players with rationale; surface any risk_flags now visible.
```

Create `src/sportsbot/prompts/templates/why_followup_v1.jinja`:

```jinja
The user is asking why a prediction or pick was made. Topic: "{{ topic }}".

CONTEXT
{% if base %}- Base prediction: {{ base.winner }} ({{ "%.0f"|format(base.confidence * 100) }}%): {{ base.reasoning }}{% endif %}
{% if relevant_inputs %}- Relevant inputs: {{ relevant_inputs }}{% endif %}

INSTRUCTION
Answer the user's "why" in 3-4 sentences, citing specific data points. Output the same PredictionResponse schema; reuse the same winner and confidence — only the reasoning field is the substantive answer; key_players[0] should be the entity the user asked about with a one-line rationale.
```

Update `src/sportsbot/prompts/registry.py`'s `_REGISTRY`:

```python
_REGISTRY: dict[str, str] = {
    "cricket_prematch_v1": "cricket_prematch_v1.jinja",
    "analyze_followup_v1": "analyze_followup_v1.jinja",
    "why_followup_v1": "why_followup_v1.jinja",
}
```

- [ ] **Step 2: Implement handler**

Create `src/sportsbot/bot/handlers/analysis.py`:

```python
from datetime import datetime, timezone

from aiogram import Router
from aiogram.filters import Command, CommandObject
from aiogram.types import Message
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from sportsbot.bot.entitlement import Entitlement, Tier
from sportsbot.db.models import LlmCost, Match, Prediction, Sport, User
from sportsbot.llm.anthropic_client import AnthropicAdapter
from sportsbot.llm.cost import calculate_cost_usd
from sportsbot.llm.openai_client import OpenAIAdapter
from sportsbot.llm.router import LlmRouter, ProviderUnavailable
from sportsbot.prompts.registry import render

router = Router()


def _build_router() -> LlmRouter:
    # /analyze and /why prefer Claude Sonnet for quality; fall back to GPT-4o.
    return LlmRouter(primary=AnthropicAdapter(model="claude-sonnet-4-6"),
                     fallback=OpenAIAdapter(model="gpt-4o"))


@router.message(Command("analyze"))
async def analyze(
    message: Message, command: CommandObject, user: User,
    entitlement: Entitlement, session: AsyncSession, **_,
) -> None:
    if entitlement.tier == Tier.FREE:
        await message.answer("`/analyze` is Pro\\.")
        return
    if not command.args:
        await message.answer("Usage: `/analyze <provider_id>`")
        return
    res = await session.execute(
        select(Match, Prediction).join(Prediction, Prediction.match_id == Match.id)
        .where(Match.provider_id == command.args.strip())
    )
    row = res.first()
    if row is None:
        await message.answer("Match not found or no base prediction yet\\.")
        return
    match, pred = row
    ctx = {
        "match": {
            "home": match.home, "away": match.away,
            "venue": match.venue, "start_time_iso": match.start_time.isoformat(),
        },
        "base": {
            "winner": pred.prediction.get("winner", ""),
            "confidence": pred.raw_confidence,
            "reasoning": pred.prediction.get("reasoning", ""),
        },
        "lineup": pred.input_snapshot.get("lineup"),
        "data_gaps": pred.prediction.get("data_gaps", []),
    }
    prompt = render("analyze_followup_v1", ctx)
    router_ = _build_router()
    try:
        result = await router_.predict(prompt)
    except ProviderUnavailable:
        await message.answer("Analysis unavailable right now — try again in a minute\\.")
        return
    cost = calculate_cost_usd(result.model, result.tokens_in, result.tokens_out)
    session.add(LlmCost(
        user_id=user.id, command="analyze",
        provider="anthropic" if "claude" in result.model else "openai",
        model=result.model, tokens_in=result.tokens_in, tokens_out=result.tokens_out,
        cost_usd=cost, occurred_at=datetime.now(timezone.utc),
    ))
    await message.answer(_format_followup(result.parsed))


@router.message(Command("why"))
async def why(
    message: Message, command: CommandObject, user: User,
    entitlement: Entitlement, session: AsyncSession, **_,
) -> None:
    if entitlement.tier == Tier.FREE:
        await message.answer("`/why` is Pro\\.")
        return
    if not command.args:
        await message.answer("Usage: `/why <topic>`")
        return
    ctx = {
        "topic": command.args.strip(),
        "base": None,
        "relevant_inputs": None,
    }
    prompt = render("why_followup_v1", ctx)
    router_ = _build_router()
    try:
        result = await router_.predict(prompt)
    except ProviderUnavailable:
        await message.answer("Couldn\\'t answer right now\\.")
        return
    cost = calculate_cost_usd(result.model, result.tokens_in, result.tokens_out)
    session.add(LlmCost(
        user_id=user.id, command="why",
        provider="anthropic" if "claude" in result.model else "openai",
        model=result.model, tokens_in=result.tokens_in, tokens_out=result.tokens_out,
        cost_usd=cost, occurred_at=datetime.now(timezone.utc),
    ))
    await message.answer(_format_followup(result.parsed))


def _format_followup(parsed) -> str:
    text = parsed.reasoning
    return text[:4000]  # leave room for telegram overhead
```

- [ ] **Step 3: Rate-limit integration test**

Create `tests/integration/test_bot_analyze_ratelimit.py`:

```python
from unittest.mock import AsyncMock

import pytest
from sportsbot.bot.middleware.rate_limit import RateLimitExceeded, increment_and_check


@pytest.mark.asyncio
async def test_analyze_eleventh_call_raises():
    redis = AsyncMock()
    # Simulate 11 calls
    redis.incr.side_effect = list(range(1, 12))
    redis.expire.return_value = True
    for n in range(1, 11):
        await increment_and_check(redis, key="rl:user-99:per_request:2026-04-25", quota=10, ttl_s=86400)
    with pytest.raises(RateLimitExceeded):
        await increment_and_check(redis, key="rl:user-99:per_request:2026-04-25", quota=10, ttl_s=86400)
```

- [ ] **Step 4: Run, commit**

```bash
uv run pytest tests/integration/test_bot_analyze_ratelimit.py tests/unit/test_rate_limit_middleware.py -v
git add src/sportsbot/prompts/templates/analyze_followup_v1.jinja src/sportsbot/prompts/templates/why_followup_v1.jinja src/sportsbot/prompts/registry.py src/sportsbot/bot/handlers/analysis.py tests/integration/test_bot_analyze_ratelimit.py
git commit -m "feat(bot): /analyze and /why per-request handlers with cost logging"
```

---

# Phase 7 — Stats + subscribe stubs

### Task 3.13: /stats (running hit-rate, free)

**Files:**
- Create: `src/sportsbot/bot/handlers/stats.py`

- [ ] **Step 1: Implement**

Create `src/sportsbot/bot/handlers/stats.py`:

```python
from datetime import datetime, timedelta, timezone

from aiogram import Router
from aiogram.filters import Command
from aiogram.types import Message
from sqlalchemy import func, select
from sqlalchemy.ext.asyncio import AsyncSession

from sportsbot.db.models import Prediction, Reconciliation, Sport, User

router = Router()


@router.message(Command("stats"))
async def stats(message: Message, user: User, session: AsyncSession, **_) -> None:
    cutoff = datetime.now(timezone.utc) - timedelta(days=30)
    lines = ["*30\\-day hit rate*"]
    for sport in (Sport.CRICKET, Sport.FOOTBALL):
        res = await session.execute(
            select(
                func.count().label("n"),
                func.sum(func.cast(Reconciliation.hit, type_=func.cast(0, func.cast(0, Prediction.raw_confidence.type).type).type)).label("h"),
            )
            .join(Prediction, Reconciliation.prediction_id == Prediction.id)
            .where(Prediction.sport == sport, Reconciliation.computed_at >= cutoff)
        )
        n, h = res.one()
        if n is None or n == 0:
            lines.append(f"• {_label(sport)}: not enough data yet")
        else:
            rate = float(h or 0) / float(n)
            lines.append(f"• {_label(sport)}: {int(round(rate * 100))}% across {n} picks")
    await message.answer("\n".join(lines))


def _label(s: Sport) -> str:
    return "🏏 Cricket" if s == Sport.CRICKET else "⚽ Football"
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/bot/handlers/stats.py
git commit -m "feat(bot): /stats — running 30-day hit rate per sport"
```

---

### Task 3.14: /subscribe stub

**Files:**
- Create: `src/sportsbot/bot/handlers/subscribe.py`

- [ ] **Step 1: Implement stub**

Create `src/sportsbot/bot/handlers/subscribe.py`:

```python
from aiogram import Router
from aiogram.filters import Command
from aiogram.types import Message

from sportsbot.db.models import User

router = Router()


@router.message(Command("subscribe"))
async def subscribe(message: Message, user: User, **_) -> None:
    if user.geo == "IN":
        await message.answer(
            "*Cricket Pro:* ₹299/month\n*Football Pro:* ₹399/month\n*Bundle:* ₹499/month\n\n"
            "Payment links coming in the next release \\(Plan 04\\)\\. "
            "Reply `ping` to be notified when live\\.",
        )
    else:
        await message.answer(
            "*Cricket Pro:* \\$9/month\n*Football Pro:* \\$14/month\n*Bundle:* \\$19/month\n\n"
            "Payment links coming in the next release \\(Plan 04\\)\\.",
        )
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/bot/handlers/subscribe.py
git commit -m "feat(bot): /subscribe stub showing geo-aware pricing (real billing in Plan 04)"
```

---

### Task 3.15: Final verification

- [ ] **Step 1: Full pass**

```bash
uv run ruff check . && uv run mypy src && uv run pytest
```

- [ ] **Step 2: Live smoke**

With `TELEGRAM_BOT_TOKEN` set:

```bash
uv run uvicorn sportsbot.app:create_app --factory --port 8000 &
sleep 5
# In Telegram: open the bot, send /start, complete onboarding, send /today
kill %1
```

Expected: bot replies with onboarding flow → /today returns predictions if any are cached.

- [ ] **Step 3: Tag**

```bash
git tag plan-03-complete
```

---

## Exit criteria for Plan 03

- [ ] All 11 commands respond correctly (`/start`, `/settings`, `/today`, `/match`, `/picks`, `/xi`, `/analyze`, `/why`, `/alternatives`, `/stats`, `/subscribe`).
- [ ] Free vs Trial entitlement clearly differs in `/today`, `/match`, `/picks`, `/xi`, `/analyze`, `/why`, `/alternatives` outputs.
- [ ] Rate limit at 10/day combined `/analyze` + `/why` enforced via Redis.
- [ ] Framing differs visibly between `(cricket, IN)` and `(football, GB)` outputs (verified with screenshots in PR).
- [ ] LLM cost rows recorded for every per-request command.
- [ ] Bot polling runs cleanly in lifespan; ctrl-C exits cleanly.

## What Plan 04 inherits

- `Tier.PRO` is defined but `resolve_entitlement` never returns it. Plan 04 adds `subscriptions` table reads.
- `/subscribe` stub returns pricing copy. Plan 04 replaces with Stripe + Razorpay checkout link generation.
- Trial-end downgrade is implicit (no nag). Plan 04 adds Day-6 nudge job + Day-7+1 downgrade.
