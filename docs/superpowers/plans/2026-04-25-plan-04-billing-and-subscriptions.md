# Plan 04 — Billing + Subscriptions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Wire Razorpay (INR, India users) and Stripe (USD, all other users) checkout flows behind `/subscribe`, persist subscription state via webhook handlers (idempotent), upgrade `resolve_entitlement` to read from `subscriptions`, and run a daily lifecycle job that nudges trials at Day 6 and downgrades at Day 7+1.

**Architecture:** Webhook receivers under FastAPI (`POST /webhooks/stripe`, `POST /webhooks/razorpay`) verify signatures, idempotency-guard via Redis `SET NX`, and upsert `subscriptions` rows. `/subscribe` generates a Checkout Session via the geo-appropriate rail and returns a payment link in the bot reply. Subscriptions are sport-keyed SKUs so bundle is tracked as two SKU rows under the same user with a shared `bundle_group_id`. Daily job at 09:00 UTC scans for trial nudges and downgrades.

**Tech Stack:** Stripe SDK, razorpay SDK, FastAPI, SQLAlchemy, structlog. Redis for webhook idempotency and nudge dedup.

**Source spec:** [`docs/superpowers/specs/2026-04-25-sports-intelligence-bot-prd.md`](../specs/2026-04-25-sports-intelligence-bot-prd.md)
**Prerequisites:** Plans 01–03 complete.

---

## File structure added

```
src/sportsbot/
├── billing/
│   ├── __init__.py
│   ├── catalog.py              # SKU definitions: cricket_pro, football_pro, bundle × INR/USD
│   ├── rail.py                 # geo → rail (razorpay vs stripe)
│   ├── stripe_client.py
│   ├── razorpay_client.py
│   ├── subscriptions.py        # CRUD on subscriptions table
│   └── webhooks.py             # signature verify + idempotency + upsert
├── bot/
│   ├── handlers/subscribe.py   # MODIFIED — real link generation
│   └── entitlement.py          # MODIFIED — read subscriptions
├── jobs/
│   ├── __init__.py
│   └── trial_lifecycle.py      # daily Day-6 nudge + Day-7+1 downgrade
└── webhooks_routes.py          # FastAPI router for /webhooks/*
migrations/versions/0003_subscriptions.py
tests/
├── unit/
│   ├── test_billing_catalog.py
│   ├── test_billing_rail.py
│   ├── test_webhook_idempotency.py
│   └── test_trial_lifecycle.py
└── integration/
    ├── test_stripe_webhook.py
    ├── test_razorpay_webhook.py
    └── test_subscribe_command.py
```

---

# Phase 1 — Schema + catalog + rail

### Task 4.1: Add `Subscription` and `WebhookEvent` ORM models

**Files:**
- Modify: `src/sportsbot/db/models.py`

- [ ] **Step 1: Append models**

```python
class SubscriptionStatus(StrEnum):
    ACTIVE = "active"
    PAST_DUE = "past_due"
    CANCELED = "canceled"
    INCOMPLETE = "incomplete"


class Sku(StrEnum):
    CRICKET_PRO = "cricket_pro"
    FOOTBALL_PRO = "football_pro"
    BUNDLE = "bundle"


class Rail(StrEnum):
    STRIPE = "stripe"
    RAZORPAY = "razorpay"


class Subscription(Base, TimestampedMixin):
    __tablename__ = "subscriptions"

    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
    user_id: Mapped[UUID] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), nullable=False, index=True)
    sku: Mapped[Sku] = mapped_column(nullable=False)
    rail: Mapped[Rail] = mapped_column(nullable=False)
    rail_subscription_id: Mapped[str] = mapped_column(String(128), nullable=False, unique=True)
    bundle_group_id: Mapped[UUID | None] = mapped_column(PG_UUID(as_uuid=True), nullable=True, index=True)
    status: Mapped[SubscriptionStatus] = mapped_column(nullable=False, default=SubscriptionStatus.INCOMPLETE)
    current_period_start: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False)
    current_period_end: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False, index=True)
    canceled_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True), nullable=True)


class WebhookEvent(Base, TimestampedMixin):
    __tablename__ = "webhook_events"

    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
    provider: Mapped[str] = mapped_column(String(16), nullable=False)
    event_id: Mapped[str] = mapped_column(String(128), nullable=False, unique=True)
    payload: Mapped[dict] = mapped_column(JSONB, nullable=False)
    processed_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False)
```

- [ ] **Step 2: Migration**

```bash
uv run alembic revision --autogenerate -m "subscriptions and webhook events"
mv migrations/versions/$(ls -t migrations/versions/ | head -1) migrations/versions/0003_subscriptions.py
uv run alembic upgrade head
git add src/sportsbot/db/models.py migrations/versions/0003_subscriptions.py
git commit -m "feat(db): subscriptions + webhook_events tables"
```

---

### Task 4.2: SKU catalog

**Files:**
- Create: `src/sportsbot/billing/__init__.py`
- Create: `src/sportsbot/billing/catalog.py`
- Create: `tests/unit/test_billing_catalog.py`

- [ ] **Step 1: Failing test**

Create `tests/unit/test_billing_catalog.py`:

```python
from sportsbot.billing.catalog import CATALOG, get_offering, Currency
from sportsbot.db.models import Sku


def test_cricket_pro_inr():
    o = get_offering(Sku.CRICKET_PRO, Currency.INR)
    assert o.price_minor == 29900
    assert o.currency == "INR"


def test_bundle_usd():
    o = get_offering(Sku.BUNDLE, Currency.USD)
    assert o.price_minor == 1900
    assert o.currency == "USD"


def test_catalog_has_six_offerings():
    assert len(CATALOG) == 6  # 3 SKUs × 2 currencies
```

- [ ] **Step 2: Implement**

```bash
mkdir -p src/sportsbot/billing
touch src/sportsbot/billing/__init__.py
```

Create `src/sportsbot/billing/catalog.py`:

```python
from dataclasses import dataclass
from enum import StrEnum

from sportsbot.db.models import Sku


class Currency(StrEnum):
    INR = "INR"
    USD = "USD"


@dataclass(frozen=True)
class Offering:
    sku: Sku
    currency: Currency
    price_minor: int  # paise / cents
    interval: str = "monthly"


CATALOG: list[Offering] = [
    Offering(Sku.CRICKET_PRO, Currency.INR, 29900),
    Offering(Sku.CRICKET_PRO, Currency.USD, 900),
    Offering(Sku.FOOTBALL_PRO, Currency.INR, 39900),
    Offering(Sku.FOOTBALL_PRO, Currency.USD, 1400),
    Offering(Sku.BUNDLE, Currency.INR, 49900),
    Offering(Sku.BUNDLE, Currency.USD, 1900),
]


def get_offering(sku: Sku, currency: Currency) -> Offering:
    for o in CATALOG:
        if o.sku == sku and o.currency == currency:
            return o
    raise KeyError(f"no offering for {sku}/{currency}")
```

- [ ] **Step 3: Commit**

```bash
uv run pytest tests/unit/test_billing_catalog.py -v
git add src/sportsbot/billing/catalog.py tests/unit/test_billing_catalog.py
git commit -m "feat(billing): SKU catalog with 6 offerings (3 SKUs × 2 currencies)"
```

---

### Task 4.3: Rail selector

**Files:**
- Create: `src/sportsbot/billing/rail.py`
- Create: `tests/unit/test_billing_rail.py`

- [ ] **Step 1: Test**

Create `tests/unit/test_billing_rail.py`:

```python
from sportsbot.billing.rail import select_rail
from sportsbot.db.models import Rail


def test_india_uses_razorpay():
    assert select_rail("IN") == Rail.RAZORPAY


def test_uk_uses_stripe():
    assert select_rail("GB") == Rail.STRIPE


def test_unknown_geo_uses_stripe():
    assert select_rail(None) == Rail.STRIPE
    assert select_rail("ZZ") == Rail.STRIPE
```

- [ ] **Step 2: Implement**

Create `src/sportsbot/billing/rail.py`:

```python
from sportsbot.billing.catalog import Currency
from sportsbot.db.models import Rail


def select_rail(geo: str | None) -> Rail:
    if (geo or "").upper() == "IN":
        return Rail.RAZORPAY
    return Rail.STRIPE


def select_currency(rail: Rail) -> Currency:
    return Currency.INR if rail == Rail.RAZORPAY else Currency.USD
```

- [ ] **Step 3: Commit**

```bash
uv run pytest tests/unit/test_billing_rail.py -v
git add src/sportsbot/billing/rail.py tests/unit/test_billing_rail.py
git commit -m "feat(billing): geo→rail and rail→currency selectors"
```

---

# Phase 2 — Stripe + Razorpay clients

### Task 4.4: Add SDK deps + config keys

- [ ] **Step 1: Edit pyproject + .env.example**

Add to `pyproject.toml` `dependencies`: `"stripe>=11.4"`, `"razorpay>=1.4"`.

Add to `.env.example`:

```
STRIPE_API_KEY=
STRIPE_WEBHOOK_SECRET=
STRIPE_PRICE_CRICKET_PRO_USD=
STRIPE_PRICE_FOOTBALL_PRO_USD=
STRIPE_PRICE_BUNDLE_USD=

RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=
RAZORPAY_PLAN_CRICKET_PRO_INR=
RAZORPAY_PLAN_FOOTBALL_PRO_INR=
RAZORPAY_PLAN_BUNDLE_INR=

PUBLIC_BASE_URL=http://localhost:8000
```

Add corresponding fields to `src/sportsbot/config.py`:

```python
    # Billing
    stripe_api_key: str | None = None
    stripe_webhook_secret: str | None = None
    stripe_price_cricket_pro_usd: str | None = None
    stripe_price_football_pro_usd: str | None = None
    stripe_price_bundle_usd: str | None = None

    razorpay_key_id: str | None = None
    razorpay_key_secret: str | None = None
    razorpay_webhook_secret: str | None = None
    razorpay_plan_cricket_pro_inr: str | None = None
    razorpay_plan_football_pro_inr: str | None = None
    razorpay_plan_bundle_inr: str | None = None

    public_base_url: str = "http://localhost:8000"
```

- [ ] **Step 2: Sync + commit**

```bash
uv sync --all-extras
git add pyproject.toml uv.lock .env.example src/sportsbot/config.py
git commit -m "feat(billing): config + SDK dependencies for Stripe and Razorpay"
```

---

### Task 4.5: Stripe Checkout link generator

**Files:**
- Create: `src/sportsbot/billing/stripe_client.py`

- [ ] **Step 1: Implement**

```python
import stripe

from sportsbot.config import get_settings
from sportsbot.db.models import Sku


def _stripe_client():
    s = get_settings()
    if not s.stripe_api_key:
        raise RuntimeError("STRIPE_API_KEY not set")
    stripe.api_key = s.stripe_api_key
    return stripe


def _price_for(sku: Sku) -> str:
    s = get_settings()
    mapping = {
        Sku.CRICKET_PRO: s.stripe_price_cricket_pro_usd,
        Sku.FOOTBALL_PRO: s.stripe_price_football_pro_usd,
        Sku.BUNDLE: s.stripe_price_bundle_usd,
    }
    price = mapping.get(sku)
    if not price:
        raise RuntimeError(f"stripe price id for {sku} not configured")
    return price


async def create_checkout_url(*, user_id: str, telegram_id: int, sku: Sku) -> str:
    cl = _stripe_client()
    s = get_settings()
    session = cl.checkout.Session.create(
        mode="subscription",
        line_items=[{"price": _price_for(sku), "quantity": 1}],
        client_reference_id=str(user_id),
        metadata={"user_id": str(user_id), "telegram_id": str(telegram_id), "sku": sku.value},
        success_url=f"{s.public_base_url}/billing/success",
        cancel_url=f"{s.public_base_url}/billing/cancel",
    )
    return session.url
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/billing/stripe_client.py
git commit -m "feat(billing): Stripe Checkout Session URL generator"
```

---

### Task 4.6: Razorpay subscription URL

**Files:**
- Create: `src/sportsbot/billing/razorpay_client.py`

- [ ] **Step 1: Implement**

```python
import razorpay

from sportsbot.config import get_settings
from sportsbot.db.models import Sku


def _razorpay_client():
    s = get_settings()
    if not s.razorpay_key_id or not s.razorpay_key_secret:
        raise RuntimeError("RAZORPAY_KEY_ID/SECRET not set")
    return razorpay.Client(auth=(s.razorpay_key_id, s.razorpay_key_secret))


def _plan_for(sku: Sku) -> str:
    s = get_settings()
    mapping = {
        Sku.CRICKET_PRO: s.razorpay_plan_cricket_pro_inr,
        Sku.FOOTBALL_PRO: s.razorpay_plan_football_pro_inr,
        Sku.BUNDLE: s.razorpay_plan_bundle_inr,
    }
    plan = mapping.get(sku)
    if not plan:
        raise RuntimeError(f"razorpay plan id for {sku} not configured")
    return plan


async def create_subscription_url(*, user_id: str, telegram_id: int, sku: Sku) -> str:
    cl = _razorpay_client()
    sub = cl.subscription.create({
        "plan_id": _plan_for(sku),
        "total_count": 12,
        "notes": {"user_id": str(user_id), "telegram_id": str(telegram_id), "sku": sku.value},
    })
    return sub["short_url"]
```

- [ ] **Step 2: Commit**

```bash
git add src/sportsbot/billing/razorpay_client.py
git commit -m "feat(billing): Razorpay subscription URL generator"
```

---

# Phase 3 — Webhooks

### Task 4.7: Webhook idempotency helper

**Files:**
- Create: `src/sportsbot/billing/webhooks.py`
- Create: `tests/unit/test_webhook_idempotency.py`

- [ ] **Step 1: Test**

Create `tests/unit/test_webhook_idempotency.py`:

```python
from unittest.mock import AsyncMock

import pytest

from sportsbot.billing.webhooks import already_processed


@pytest.mark.asyncio
async def test_first_event_returns_false():
    redis = AsyncMock()
    redis.set.return_value = True  # SET NX succeeded
    assert await already_processed(redis, provider="stripe", event_id="evt_1") is False


@pytest.mark.asyncio
async def test_duplicate_event_returns_true():
    redis = AsyncMock()
    redis.set.return_value = False  # SET NX failed → already exists
    assert await already_processed(redis, provider="stripe", event_id="evt_1") is True
```

- [ ] **Step 2: Implement**

Create `src/sportsbot/billing/webhooks.py`:

```python
from datetime import datetime, timezone

from redis.asyncio import Redis
from sqlalchemy.dialects.postgresql import insert as pg_insert
from sqlalchemy.ext.asyncio import AsyncSession

from sportsbot.db.models import WebhookEvent
from sportsbot.logging_ import get_logger

log = get_logger(__name__)
_TTL_S = 24 * 60 * 60


async def already_processed(redis: Redis, *, provider: str, event_id: str) -> bool:
    """Returns True if this (provider, event_id) was already seen in the last 24h."""
    key = f"webhook:{provider}:{event_id}"
    set_ok = await redis.set(key, "1", nx=True, ex=_TTL_S)
    return not bool(set_ok)


async def record_event(session: AsyncSession, *, provider: str, event_id: str, payload: dict) -> None:
    stmt = pg_insert(WebhookEvent).values(
        provider=provider, event_id=event_id, payload=payload,
        processed_at=datetime.now(timezone.utc),
    ).on_conflict_do_nothing(index_elements=["event_id"])
    await session.execute(stmt)
```

- [ ] **Step 3: Commit**

```bash
uv run pytest tests/unit/test_webhook_idempotency.py -v
git add src/sportsbot/billing/webhooks.py tests/unit/test_webhook_idempotency.py
git commit -m "feat(billing): webhook idempotency helper (Redis SET NX + table record)"
```

---

### Task 4.8: Subscriptions CRUD + entitlement upgrade

**Files:**
- Create: `src/sportsbot/billing/subscriptions.py`
- Modify: `src/sportsbot/bot/entitlement.py`

- [ ] **Step 1: Implement CRUD**

Create `src/sportsbot/billing/subscriptions.py`:

```python
from datetime import datetime
from uuid import UUID, uuid4

from sqlalchemy import select
from sqlalchemy.dialects.postgresql import insert as pg_insert
from sqlalchemy.ext.asyncio import AsyncSession

from sportsbot.db.models import Rail, Sku, Subscription, SubscriptionStatus, User


async def upsert_subscription(
    session: AsyncSession,
    *,
    user_id: UUID,
    sku: Sku,
    rail: Rail,
    rail_subscription_id: str,
    status: SubscriptionStatus,
    period_start: datetime,
    period_end: datetime,
    bundle_group_id: UUID | None = None,
) -> None:
    stmt = pg_insert(Subscription).values(
        user_id=user_id, sku=sku, rail=rail,
        rail_subscription_id=rail_subscription_id, status=status,
        current_period_start=period_start, current_period_end=period_end,
        bundle_group_id=bundle_group_id,
    )
    stmt = stmt.on_conflict_do_update(
        index_elements=["rail_subscription_id"],
        set_={
            "status": stmt.excluded.status,
            "current_period_start": stmt.excluded.current_period_start,
            "current_period_end": stmt.excluded.current_period_end,
        },
    )
    await session.execute(stmt)


async def active_skus_for_user(session: AsyncSession, user_id: UUID, now: datetime) -> set[Sku]:
    res = await session.execute(
        select(Subscription.sku).where(
            Subscription.user_id == user_id,
            Subscription.status == SubscriptionStatus.ACTIVE,
            Subscription.current_period_end > now,
        )
    )
    skus = {row[0] for row in res}
    if Sku.BUNDLE in skus:
        skus.update({Sku.CRICKET_PRO, Sku.FOOTBALL_PRO})
    return skus
```

- [ ] **Step 2: Upgrade entitlement**

Replace `src/sportsbot/bot/entitlement.py`:

```python
from dataclasses import dataclass
from datetime import datetime, timezone
from enum import StrEnum

from sqlalchemy.ext.asyncio import AsyncSession

from sportsbot.billing.subscriptions import active_skus_for_user
from sportsbot.db.models import Sku, Sport, User


class Tier(StrEnum):
    FREE = "free"
    TRIAL = "trial"
    PRO = "pro"


@dataclass(frozen=True)
class Entitlement:
    tier: Tier
    sports: frozenset[Sport]
    can_use_per_request_llm: bool
    daily_per_request_quota: int


_TRIAL_QUOTA = 10
_PRO_QUOTA = 10


_SKU_TO_SPORT: dict[Sku, Sport] = {
    Sku.CRICKET_PRO: Sport.CRICKET,
    Sku.FOOTBALL_PRO: Sport.FOOTBALL,
}


async def resolve_entitlement_async(
    session: AsyncSession, user: User, now: datetime | None = None
) -> Entitlement:
    now = now or datetime.now(timezone.utc)
    skus = await active_skus_for_user(session, user.id, now)
    pro_sports = frozenset(_SKU_TO_SPORT[s] for s in skus if s in _SKU_TO_SPORT)
    if pro_sports:
        return Entitlement(
            tier=Tier.PRO, sports=pro_sports,
            can_use_per_request_llm=True, daily_per_request_quota=_PRO_QUOTA,
        )
    if user.trial_ends_at and user.trial_ends_at > now:
        return Entitlement(
            tier=Tier.TRIAL, sports=frozenset({Sport.CRICKET, Sport.FOOTBALL}),
            can_use_per_request_llm=True, daily_per_request_quota=_TRIAL_QUOTA,
        )
    return Entitlement(
        tier=Tier.FREE, sports=frozenset(),
        can_use_per_request_llm=False, daily_per_request_quota=0,
    )
```

Update `EntitlementMiddleware` (`src/sportsbot/bot/middleware/entitlement.py`) to use the async resolver — the `session` is available on `data`:

```python
from typing import Any, Awaitable, Callable

from aiogram import BaseMiddleware
from aiogram.types import TelegramObject

from sportsbot.bot.entitlement import resolve_entitlement_async


class EntitlementMiddleware(BaseMiddleware):
    async def __call__(self, handler, event, data):
        user = data.get("user")
        session = data.get("session")
        if user is None or session is None:
            return await handler(event, data)
        data["entitlement"] = await resolve_entitlement_async(session, user)
        return await handler(event, data)
```

- [ ] **Step 3: Commit**

```bash
git add src/sportsbot/billing/subscriptions.py src/sportsbot/bot/entitlement.py src/sportsbot/bot/middleware/entitlement.py
git commit -m "feat(billing): subscriptions CRUD; entitlement now reads active SKUs"
```

---

### Task 4.9: Stripe webhook handler

**Files:**
- Create: `src/sportsbot/webhooks_routes.py`
- Modify: `src/sportsbot/app.py`
- Create: `tests/integration/test_stripe_webhook.py`

- [ ] **Step 1: Implement webhook router**

Create `src/sportsbot/webhooks_routes.py`:

```python
from datetime import datetime, timezone
from uuid import UUID

import stripe
from fastapi import APIRouter, Header, HTTPException, Request
from redis.asyncio import from_url

from sportsbot.billing.subscriptions import upsert_subscription
from sportsbot.billing.webhooks import already_processed, record_event
from sportsbot.config import get_settings
from sportsbot.db.models import Rail, Sku, SubscriptionStatus
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger

log = get_logger(__name__)

router = APIRouter(prefix="/webhooks")


@router.post("/stripe")
async def stripe_webhook(request: Request, stripe_signature: str = Header(default="")):
    s = get_settings()
    if not s.stripe_webhook_secret:
        raise HTTPException(503, "stripe webhook secret not configured")

    body = await request.body()
    try:
        event = stripe.Webhook.construct_event(body, stripe_signature, s.stripe_webhook_secret)
    except Exception as exc:
        raise HTTPException(400, f"signature verification failed: {exc}")

    redis = from_url(s.redis_url)
    if await already_processed(redis, provider="stripe", event_id=event["id"]):
        log.info("webhook.stripe.duplicate", event_id=event["id"])
        return {"status": "duplicate"}

    if event["type"] in ("customer.subscription.created", "customer.subscription.updated"):
        obj = event["data"]["object"]
        meta = obj.get("metadata") or {}
        user_id_raw = meta.get("user_id")
        sku_raw = meta.get("sku")
        if not user_id_raw or not sku_raw:
            log.warning("webhook.stripe.missing_metadata", event_id=event["id"])
            return {"status": "ignored"}

        async with session_scope() as session:
            await upsert_subscription(
                session,
                user_id=UUID(user_id_raw),
                sku=Sku(sku_raw),
                rail=Rail.STRIPE,
                rail_subscription_id=obj["id"],
                status=SubscriptionStatus(obj["status"]) if obj["status"] in [s.value for s in SubscriptionStatus]
                else SubscriptionStatus.ACTIVE,
                period_start=datetime.fromtimestamp(obj["current_period_start"], tz=timezone.utc),
                period_end=datetime.fromtimestamp(obj["current_period_end"], tz=timezone.utc),
            )
            await record_event(session, provider="stripe", event_id=event["id"], payload=event)

    elif event["type"] == "customer.subscription.deleted":
        obj = event["data"]["object"]
        async with session_scope() as session:
            from sqlalchemy import update
            from sportsbot.db.models import Subscription
            await session.execute(
                update(Subscription)
                .where(Subscription.rail_subscription_id == obj["id"])
                .values(status=SubscriptionStatus.CANCELED, canceled_at=datetime.now(timezone.utc))
            )
            await record_event(session, provider="stripe", event_id=event["id"], payload=event)

    return {"status": "ok"}
```

- [ ] **Step 2: Wire route + integration test**

Modify `src/sportsbot/app.py` to include the router:

```python
from sportsbot.webhooks_routes import router as webhooks_router
# inside create_app, after health_router include:
app.include_router(webhooks_router)
```

Create `tests/integration/test_stripe_webhook.py`:

```python
import json
from datetime import datetime, timedelta, timezone
from unittest.mock import patch
from uuid import uuid4

import pytest
from httpx import ASGITransport, AsyncClient
from sqlalchemy import select

from sportsbot.app import create_app
from sportsbot.db.models import Subscription, SubscriptionStatus, Rail, Sku


@pytest.mark.asyncio
async def test_stripe_subscription_created_inserts_row(session, monkeypatch):
    user_id = uuid4()
    event = {
        "id": "evt_test_1",
        "type": "customer.subscription.created",
        "data": {"object": {
            "id": "sub_test_1",
            "status": "active",
            "current_period_start": int(datetime.now(timezone.utc).timestamp()),
            "current_period_end": int((datetime.now(timezone.utc) + timedelta(days=30)).timestamp()),
            "metadata": {"user_id": str(user_id), "sku": "cricket_pro"},
        }},
    }
    monkeypatch.setattr("stripe.Webhook.construct_event", lambda *a, **k: event)

    from sportsbot.db import session as session_module
    monkeypatch.setattr(session_module, "get_sessionmaker",
        lambda: type("M", (), {"__call__": lambda self: _Ctx(session)})())

    monkeypatch.setenv("STRIPE_WEBHOOK_SECRET", "whsec_test")

    app = create_app()
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        r = await c.post("/webhooks/stripe", content=json.dumps(event), headers={"Stripe-Signature": "x"})
    assert r.status_code == 200

    sub = (await session.execute(select(Subscription).where(Subscription.rail_subscription_id == "sub_test_1"))).scalar_one()
    assert sub.sku == Sku.CRICKET_PRO
    assert sub.rail == Rail.STRIPE
    assert sub.status == SubscriptionStatus.ACTIVE


class _Ctx:
    def __init__(self, s): self._s = s
    async def __aenter__(self): return self._s
    async def __aexit__(self, *_): return False
```

- [ ] **Step 3: Commit**

```bash
uv run pytest tests/integration/test_stripe_webhook.py -v
git add src/sportsbot/webhooks_routes.py src/sportsbot/app.py tests/integration/test_stripe_webhook.py
git commit -m "feat(billing): Stripe webhook with signature verify, idempotency, upsert"
```

---

### Task 4.10: Razorpay webhook handler

**Files:**
- Modify: `src/sportsbot/webhooks_routes.py`
- Create: `tests/integration/test_razorpay_webhook.py`

- [ ] **Step 1: Append handler to webhooks_routes.py**

```python
import hashlib
import hmac

@router.post("/razorpay")
async def razorpay_webhook(request: Request, x_razorpay_signature: str = Header(default="")):
    s = get_settings()
    if not s.razorpay_webhook_secret:
        raise HTTPException(503, "razorpay webhook secret not configured")
    body = await request.body()
    expected = hmac.new(s.razorpay_webhook_secret.encode(), body, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, x_razorpay_signature):
        raise HTTPException(400, "signature mismatch")

    import json as _j
    event = _j.loads(body)
    event_id = event.get("payload", {}).get("subscription", {}).get("entity", {}).get("id", "") + ":" + event.get("event", "")
    if not event_id:
        raise HTTPException(400, "no event id")

    redis = from_url(s.redis_url)
    if await already_processed(redis, provider="razorpay", event_id=event_id):
        return {"status": "duplicate"}

    e = event.get("event", "")
    sub_obj = event.get("payload", {}).get("subscription", {}).get("entity", {})
    if e in ("subscription.activated", "subscription.charged", "subscription.updated"):
        notes = sub_obj.get("notes") or {}
        user_id_raw = notes.get("user_id")
        sku_raw = notes.get("sku")
        if not user_id_raw or not sku_raw:
            return {"status": "ignored"}
        async with session_scope() as session:
            await upsert_subscription(
                session,
                user_id=UUID(user_id_raw),
                sku=Sku(sku_raw),
                rail=Rail.RAZORPAY,
                rail_subscription_id=sub_obj["id"],
                status=SubscriptionStatus.ACTIVE,
                period_start=datetime.fromtimestamp(sub_obj.get("current_start", 0), tz=timezone.utc),
                period_end=datetime.fromtimestamp(sub_obj.get("current_end", 0), tz=timezone.utc),
            )
            await record_event(session, provider="razorpay", event_id=event_id, payload=event)
    elif e == "subscription.cancelled":
        async with session_scope() as session:
            from sqlalchemy import update
            from sportsbot.db.models import Subscription
            await session.execute(
                update(Subscription)
                .where(Subscription.rail_subscription_id == sub_obj["id"])
                .values(status=SubscriptionStatus.CANCELED, canceled_at=datetime.now(timezone.utc))
            )
            await record_event(session, provider="razorpay", event_id=event_id, payload=event)

    return {"status": "ok"}
```

- [ ] **Step 2: Test (mirror Stripe test with razorpay payload shape and signature)**

Create `tests/integration/test_razorpay_webhook.py` analogous to the Stripe test, computing the HMAC manually with `RAZORPAY_WEBHOOK_SECRET=whsec_test_razor` and posting the body.

- [ ] **Step 3: Commit**

```bash
uv run pytest tests/integration/test_razorpay_webhook.py -v
git add src/sportsbot/webhooks_routes.py tests/integration/test_razorpay_webhook.py
git commit -m "feat(billing): Razorpay webhook with HMAC verify"
```

---

# Phase 4 — /subscribe + trial lifecycle

### Task 4.11: Replace /subscribe stub

**Files:**
- Modify: `src/sportsbot/bot/handlers/subscribe.py`

```python
from aiogram import Router
from aiogram.filters import Command, CommandObject
from aiogram.types import Message
from sqlalchemy.ext.asyncio import AsyncSession

from sportsbot.billing.rail import select_rail
from sportsbot.billing.razorpay_client import create_subscription_url
from sportsbot.billing.stripe_client import create_checkout_url
from sportsbot.db.models import Rail, Sku, User

router = Router()


_VALID_SKUS = {"cricket": Sku.CRICKET_PRO, "football": Sku.FOOTBALL_PRO, "bundle": Sku.BUNDLE}


@router.message(Command("subscribe"))
async def subscribe(
    message: Message, command: CommandObject, user: User, session: AsyncSession, **_,
) -> None:
    arg = (command.args or "").strip().lower()
    if arg not in _VALID_SKUS:
        if user.geo == "IN":
            await message.answer(
                "*Pricing*\n• Cricket Pro — ₹299/mo\n• Football Pro — ₹399/mo\n• Bundle — ₹499/mo\n\n"
                "Reply: `/subscribe cricket`, `/subscribe football`, or `/subscribe bundle`"
            )
        else:
            await message.answer(
                "*Pricing*\n• Cricket Pro — \\$9/mo\n• Football Pro — \\$14/mo\n• Bundle — \\$19/mo\n\n"
                "Reply: `/subscribe cricket`, `/subscribe football`, or `/subscribe bundle`"
            )
        return

    sku = _VALID_SKUS[arg]
    rail = select_rail(user.geo)
    try:
        if rail == Rail.RAZORPAY:
            url = await create_subscription_url(user_id=str(user.id), telegram_id=user.telegram_id, sku=sku)
        else:
            url = await create_checkout_url(user_id=str(user.id), telegram_id=user.telegram_id, sku=sku)
    except RuntimeError as exc:
        await message.answer(f"Payment temporarily unavailable: {exc}")
        return

    await message.answer(f"[Pay here]({url})\n\nYour subscription activates as soon as payment confirms\\.")
```

Commit:

```bash
git add src/sportsbot/bot/handlers/subscribe.py
git commit -m "feat(bot): /subscribe generates real Stripe / Razorpay payment links"
```

---

### Task 4.12: Trial lifecycle daily job

**Files:**
- Create: `src/sportsbot/jobs/__init__.py`
- Create: `src/sportsbot/jobs/trial_lifecycle.py`
- Modify: `src/sportsbot/ingest/scheduler.py`
- Create: `tests/unit/test_trial_lifecycle.py`

- [ ] **Step 1: Implement**

```bash
mkdir -p src/sportsbot/jobs
touch src/sportsbot/jobs/__init__.py
```

Create `src/sportsbot/jobs/trial_lifecycle.py`:

```python
from datetime import datetime, timedelta, timezone

from redis.asyncio import from_url
from sqlalchemy import select

from sportsbot.bot.runtime import get_bot
from sportsbot.config import get_settings
from sportsbot.db.models import User
from sportsbot.db.session import session_scope
from sportsbot.logging_ import get_logger

log = get_logger(__name__)
_NUDGE_KEY = "trial_nudge_sent:{user_id}"
_NUDGE_TTL_S = 30 * 24 * 60 * 60  # 30 days dedup


async def run_trial_lifecycle() -> int:
    """Daily: nudge users on trial day 6; mark expired (entitlement is computed at request time)."""
    s = get_settings()
    redis = from_url(s.redis_url)
    nudged = 0
    now = datetime.now(timezone.utc)
    nudge_lo = now + timedelta(hours=12)  # roughly 0.5–1.5 days before trial ends
    nudge_hi = now + timedelta(hours=36)

    bot = None
    if s.telegram_bot_token:
        bot = get_bot()

    async with session_scope() as session:
        res = await session.execute(
            select(User).where(
                User.trial_ends_at.is_not(None),
                User.trial_ends_at >= nudge_lo,
                User.trial_ends_at <= nudge_hi,
            )
        )
        users = res.scalars().all()

        for u in users:
            key = _NUDGE_KEY.format(user_id=u.id)
            already = await redis.set(key, "1", nx=True, ex=_NUDGE_TTL_S)
            if not already:
                continue
            if bot is not None:
                try:
                    await bot.send_message(
                        u.telegram_id,
                        "Your 7\\-day Pro trial ends soon\\. "
                        "Use `/stats` to see how the predictions performed, then `/subscribe` to keep it going\\.",
                    )
                except Exception as exc:
                    log.warning("trial.nudge.send_failed", user_id=str(u.id), error=str(exc))
            nudged += 1

    log.info("trial_lifecycle.done", nudged=nudged, scanned=len(users))
    return nudged
```

- [ ] **Step 2: Wire scheduler**

Modify `src/sportsbot/ingest/scheduler.py`, add:

```python
from apscheduler.triggers.cron import CronTrigger
from sportsbot.jobs.trial_lifecycle import run_trial_lifecycle

scheduler.add_job(run_trial_lifecycle, CronTrigger(hour=9, minute=0), id="trial_lifecycle", replace_existing=True)
```

- [ ] **Step 3: Test**

Create `tests/unit/test_trial_lifecycle.py`:

```python
from datetime import datetime, timedelta, timezone
from unittest.mock import AsyncMock, patch
from uuid import uuid4

import pytest

from sportsbot.db.models import User
from sportsbot.jobs.trial_lifecycle import run_trial_lifecycle


@pytest.mark.asyncio
async def test_nudges_user_in_window(session, monkeypatch):
    u = User(id=uuid4(), telegram_id=77, sport_prefs=["cricket"], geo="IN",
             trial_ends_at=datetime.now(timezone.utc) + timedelta(hours=24))
    session.add(u); await session.flush()

    from sportsbot.db import session as session_module
    monkeypatch.setattr(session_module, "get_sessionmaker",
        lambda: type("M", (), {"__call__": lambda self: _Ctx(session)})())

    redis = AsyncMock()
    redis.set.return_value = True  # not yet nudged
    monkeypatch.setattr("sportsbot.jobs.trial_lifecycle.from_url", lambda *a, **k: redis)

    bot = AsyncMock()
    monkeypatch.setattr("sportsbot.jobs.trial_lifecycle.get_bot", lambda: bot)
    monkeypatch.setenv("TELEGRAM_BOT_TOKEN", "x")

    n = await run_trial_lifecycle()
    assert n == 1
    bot.send_message.assert_awaited_once()


class _Ctx:
    def __init__(self, s): self._s = s
    async def __aenter__(self): return self._s
    async def __aexit__(self, *_): return False
```

- [ ] **Step 4: Commit**

```bash
uv run pytest tests/unit/test_trial_lifecycle.py -v
git add src/sportsbot/jobs/ src/sportsbot/ingest/scheduler.py tests/unit/test_trial_lifecycle.py
git commit -m "feat(jobs): daily trial lifecycle — Day-6 nudge with Redis dedup"
```

---

### Task 4.13: Final verification

- [ ] **Step 1: Lint + types + tests**

```bash
uv run ruff check . && uv run mypy src && uv run pytest
```

- [ ] **Step 2: Stripe CLI smoke**

With `stripe` CLI installed and webhook forwarding configured to `localhost:8000/webhooks/stripe`, trigger:

```bash
stripe trigger customer.subscription.created
```

Expected: row appears in `subscriptions`.

- [ ] **Step 3: Tag**

```bash
git tag plan-04-complete
```

---

## Exit criteria for Plan 04

- [ ] User on geo=IN gets Razorpay link via `/subscribe cricket`; geo=GB gets Stripe link.
- [ ] Webhook signature verification rejects bad signatures (test it).
- [ ] Same event delivered twice produces one DB write (idempotency).
- [ ] `Tier.PRO` resolves correctly from `subscriptions` rows (not just trial).
- [ ] Bundle SKU grants both cricket and football entitlement.
- [ ] Day-6 nudge sent at most once per trial cycle (Redis dedup verified).
- [ ] Stripe + Razorpay live keys provisioned and price/plan IDs in `.env`.

## What Plan 05 inherits

- Real `subscriptions` data drives MRR computation in dashboards.
- `LlmCost` rows persisted for cost dashboard.
- Webhook event log persisted for billing-side audits.
