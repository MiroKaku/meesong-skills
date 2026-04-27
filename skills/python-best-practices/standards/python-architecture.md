# Python Architecture Patterns

Practical architecture patterns for Python applications that need to scale beyond single-script complexity. Based on Clean Architecture principles adapted for Pythonic idioms.

---

## When to Apply

Apply these patterns when:
- Project has 3+ modules with cross-cutting concerns
- Business logic needs to survive framework/database swaps
- Multiple entry points (CLI, Web API, worker) share the same logic
- Team size > 1 and boundaries need to be explicit

Skip when: single script, notebook, quick prototype, or throwaway tool.

---

## Layered Project Structure

### Recommended Layout

```
project/
├── domain/                  # Entities — pure data, no dependencies
│   ├── __init__.py
│   └── room.py
├── use_cases/               # Business logic — depends only on domain/
│   ├── __init__.py
│   └── room_list.py
├── repository/              # Gateways — interfaces + concrete implementations
│   ├── __init__.py
│   ├── repo_interface.py    # Abstract base
│   ├── memrepo.py           # In-memory (testing)
│   └── postgresrepo.py      # Production
├── serializers/             # Data format translation (JSON, Protobuf)
│   ├── __init__.py
│   └── room_json.py
├── application/             # External systems — web, CLI, workers
│   ├── __init__.py
│   ├── app.py               # Flask/FastAPI factory
│   └── rest/
│       └── room.py          # HTTP endpoints
├── config/                  # Environment-specific configs
│   ├── development.json
│   ├── testing.json
│   └── production.json
├── tests/
│   ├── domain/
│   ├── use_cases/
│   ├── repository/
│   └── application/
└── manage.py
```

### Dependency Direction (Golden Rule)

```
External Systems  →  Gateways  →  Use Cases  →  Entities
    (outer)                                      (inner)

- Inner layers NEVER import from outer layers
- Outer layers depend inward via interfaces
- Entities know nothing about the outside world
```

---

## Domain Models

Domain models come in two flavors — **Entities** and **Value Objects**. Both hold business attributes with **zero** infrastructure logic, but they differ in identity and mutability.

### Entity vs Value Object

| Aspect | Entity | Value Object |
|--------|--------|--------------|
| Identity | Has a unique ID (`code`, `user_id`) | No ID — defined entirely by its attributes |
| Equality | Same ID = same entity (even if attributes differ) | Same attributes = same value object |
| Mutability | May be mutable | Always immutable |
| Example | `User(id=42, name="Alice")` | `Money(amount=100, currency="USD")` |

### Entity Example

```python
from dataclasses import dataclass
from uuid import UUID


@dataclass(slots=True)
class Room:
    """Entity — identified by `code`, attributes may change."""
    code: UUID
    size: int
    price: float
    longitude: float
    latitude: float

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Room):
            return NotImplemented
        return self.code == other.code  # Identity-based equality

    def __hash__(self) -> int:
        return hash(self.code)
```

### Value Object Example

```python
@dataclass(frozen=True, slots=True)
class Money:
    """Value Object — no ID, immutable, compared by all attributes."""
    amount: float
    currency: str

@dataclass(frozen=True, slots=True)
class Address:
    """Value Object — two addresses with same fields are equal."""
    street: str
    city: str
    postal_code: str
    country: str
```

**Rule of thumb**: If you'd care about *which specific one* it is → Entity. If you only care about *what it is* → Value Object. Use `frozen=True` for Value Objects — they're natural `dict` keys and `set` members.

### What Belongs in an Entity

Entities hold business data plus serialization helpers. They should **not** contain ORM logic, HTTP logic, or database sessions.

```python
from dataclasses import dataclass
from uuid import UUID


@dataclass(slots=True)
class Room:
    """Entity — same as the Entity Example above.
    Mutable by default. Use from_dict/to_dict for serialization."""
    code: UUID
    size: int
    price: float
    longitude: float
    latitude: float

    @classmethod
    def from_dict(cls, data: dict) -> "Room":
        return cls(
            code=UUID(data["code"]) if isinstance(data["code"], str) else data["code"],
            size=data["size"],
            price=data["price"],
            longitude=data["longitude"],
            latitude=data["latitude"],
        )

    def to_dict(self) -> dict:
        return {
            "code": str(self.code),
            "size": self.size,
            "price": self.price,
            "longitude": self.longitude,
            "latitude": self.latitude,
        }
```

### What Does NOT Belong in an Entity

```python
# BAD: Entity coupled to SQLAlchemy
@dataclass
class Room:
    id: int
    __tablename__ = "rooms"       # ← ORM concern
    session: Session              # ← DB connection

    def save(self):               # ← persistence logic
        self.session.add(self)
        self.session.commit()

    def to_json(self):            # ← serialization concern
        return json.dumps(...)
```

### Domain Entity vs ORM Model — Keep Them Separate

```python
# domain/room.py — pure, no dependencies
@dataclass(slots=True)
class Room:
    code: UUID
    size: int
    price: float

# repository/orm_models.py — SQLAlchemy, lives in repository layer
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class RoomORM(Base):
    __tablename__ = "rooms"

    id: Mapped[int] = mapped_column(primary_key=True)
    code: Mapped[str] = mapped_column(unique=True)
    size: Mapped[int]
    price: Mapped[float]

# Mapping between the two happens in the repository
def _to_domain(orm_room: RoomORM) -> Room:
    return Room(
        code=UUID(orm_room.code),
        size=orm_room.size,
        price=orm_room.price,
    )
```

**Why separate?** ORM models change when your DB schema changes. Domain entities change when your business rules change. These evolve at different rates for different reasons.

---

## Repository Pattern (Dependency Inversion)

### Define the Interface

Two Pythonic approaches — choose one per project and stay consistent.

#### Option A: `typing.Protocol` (Structural Subtyping — Recommended)

```python
# repository/repo_interface.py
from typing import Protocol
from collections.abc import Mapping, Sequence
from domain.room import Room


class RoomRepository(Protocol):
    """Structural interface — any class with matching methods qualifies.
    No inheritance required. Duck typing with type checker support."""

    def list(self, filters: Mapping[str, str] | None = None) -> Sequence[Room]:
        ...

    def get_by_code(self, code: str) -> Room | None:
        ...
```

```python
# repository/postgresrepo.py
class PostgresRepo:  # No inheritance — just implement the same signatures
    def list(self, filters=None) -> Sequence[Room]:
        ...  # type checker validates this matches RoomRepository

    def get_by_code(self, code: str) -> Room | None:
        ...
```

#### Option B: `abc.ABC` (Nominal Subtyping)

```python
# repository/repo_interface.py
from abc import ABC, abstractmethod
from collections.abc import Mapping, Sequence
from domain.room import Room


class RoomRepository(ABC):
    """Abstract interface — subclasses MUST explicitly inherit and implement."""

    @abstractmethod
    def list(self, filters: Mapping[str, str] | None = None) -> Sequence[Room]:
        ...

    @abstractmethod
    def get_by_code(self, code: str) -> Room | None:
        ...
```

```python
# repository/postgresrepo.py
class PostgresRepo(RoomRepository):  # Must inherit explicitly
    def list(self, filters=None) -> Sequence[Room]:
        ...

    def get_by_code(self, code: str) -> Room | None:
        ...
```

#### Protocol vs ABC — When to Use Which

| Criteria | `Protocol` | `abc.ABC` |
|----------|-----------|-----------|
| Inheritance required? | No (duck typing) | Yes (explicit) |
| Runtime `isinstance` check | Only with `@runtime_checkable` | Yes, by default |
| Forgot to implement a method? | Type checker warns | `TypeError` at instantiation |
| 3rd-party classes you can't modify | ✅ Works — just match signatures | ❌ Can't add base class |
| Team familiarity (Java/C# devs) | Lower | Higher |
| **Recommended default** | **✅ Most Pythonic** | Good for strict enforcement |

**Rule of thumb**: Use `Protocol` unless you need runtime `isinstance` checks or want `TypeError` on missing methods at instantiation time.

### In-Memory Implementation (for Testing)

```python
# repository/memrepo.py
from collections.abc import Mapping, Sequence
from domain.room import Room
from repository.repo_interface import RoomRepository


class MemRepo(RoomRepository):
    """In-memory store — fast, deterministic, perfect for unit tests."""

    def __init__(self, data: list[dict]) -> None:
        self._data = [Room.from_dict(d) for d in data]

    def list(self, filters: Mapping[str, str] | None = None) -> Sequence[Room]:
        if not filters:
            return self._data

        result = self._data
        for key, value in filters.items():
            field, operator = key.rsplit("__", 1)
            result = [
                r for r in result
                if self._apply_filter(r, field, operator, value)
            ]
        return result

    def get_by_code(self, code: str) -> Room | None:
        return next((r for r in self._data if str(r.code) == code), None)

    @staticmethod
    def _apply_filter(room: Room, field: str, operator: str, value: str) -> bool:
        room_value = getattr(room, field)
        match operator:
            case "eq":
                return room_value == type(room_value)(value)
            case "lt":
                return room_value < type(room_value)(value)
            case "gt":
                return room_value > type(room_value)(value)
            case _:
                raise ValueError(f"Unknown operator: {operator}")
```

### Production Implementation (Postgres)

```python
# repository/postgresrepo.py
from collections.abc import Mapping, Sequence
from sqlalchemy import create_engine, select
from sqlalchemy.orm import Session

from domain.room import Room
from repository.orm_models import RoomORM
from repository.repo_interface import RoomRepository


class PostgresRepo(RoomRepository):
    def __init__(self, connection_string: str) -> None:
        self._engine = create_engine(connection_string)

    def list(self, filters: Mapping[str, str] | None = None) -> Sequence[Room]:
        with Session(self._engine) as session:
            stmt = select(RoomORM)
            if filters:
                stmt = self._apply_filters(stmt, filters)
            rows = session.execute(stmt).scalars().all()
            return [self._to_domain(r) for r in rows]

    def get_by_code(self, code: str) -> Room | None:
        with Session(self._engine) as session:
            row = session.execute(
                select(RoomORM).where(RoomORM.code == code)
            ).scalar_one_or_none()
            return self._to_domain(row) if row else None

    @staticmethod
    def _to_domain(orm_room: RoomORM) -> Room:
        return Room(
            code=UUID(orm_room.code),
            size=orm_room.size,
            price=orm_room.price,
        )

    @staticmethod
    def _apply_filters(stmt, filters: Mapping[str, str]):
        for key, value in filters.items():
            field, operator = key.rsplit("__", 1)
            column = getattr(RoomORM, field)
            match operator:
                case "eq":
                    stmt = stmt.where(column == value)
                case "lt":
                    stmt = stmt.where(column < float(value))
                case "gt":
                    stmt = stmt.where(column > float(value))
        return stmt
```

### Swapping Implementations — Zero Use Case Changes

```python
# In CLI entry point
repo = MemRepo(data=sample_data)
result = room_list_use_case(repo)

# In Flask endpoint — only this line changes
repo = PostgresRepo(connection_string=config["DB_URI"])
result = room_list_use_case(repo)

# Use case code is identical in both cases
```

### When NOT to Use Repository Pattern

The abstraction layer adds code and indirection. Skip it when:
- **CRUD-dominant app** with little business logic — ORM methods directly in routes are simpler
- **Single storage backend** with no foreseeable swap — the flexibility isn't needed
- **Prototype / MVP stage** — get it working first, extract the pattern when pain appears

As business complexity grows, the Repository abstraction pays for itself by keeping the domain model clean. The crossover point is roughly when you have 3+ use cases querying the same data in different ways.

---

## Unit of Work Pattern

The Unit of Work (UoW) manages transactions across one or more repositories. It ensures that a set of operations either all succeed (commit) or all fail (rollback), and hides session/connection lifecycle from use cases.

### Abstract UoW

```python
# unit_of_work.py
from abc import ABC, abstractmethod
from typing import Self


class AbstractUnitOfWork(ABC):
    """Context manager that wraps a transactional boundary."""

    rooms: RoomRepository  # Repositories are accessed via UoW

    def __enter__(self) -> Self:
        return self

    def __exit__(self, exc_type, exc_val, exc_tb) -> None:
        if exc_type:
            self.rollback()

    @abstractmethod
    def commit(self) -> None:
        ...

    @abstractmethod
    def rollback(self) -> None:
        ...
```

### SQLAlchemy Implementation

```python
# unit_of_work_sqlalchemy.py
from sqlalchemy import create_engine
from sqlalchemy.orm import Session


class SqlAlchemyUnitOfWork(AbstractUnitOfWork):
    def __init__(self, connection_string: str) -> None:
        self._engine = create_engine(connection_string)

    def __enter__(self) -> "SqlAlchemyUnitOfWork":
        self._session = Session(self._engine)
        self.rooms = SqlAlchemyRoomRepo(self._session)  # Repo receives session, not connection string
        return self

    def __exit__(self, exc_type, exc_val, exc_tb) -> None:
        super().__exit__(exc_type, exc_val, exc_tb)
        self._session.close()

    def commit(self) -> None:
        self._session.commit()

    def rollback(self) -> None:
        self._session.rollback()
```

### In-Memory Implementation (for Testing)

```python
class FakeUnitOfWork(AbstractUnitOfWork):
    def __init__(self) -> None:
        self.rooms = MemRepo(data=[])
        self.committed = False

    def commit(self) -> None:
        self.committed = True

    def rollback(self) -> None:
        pass
```

### Use Case with UoW

```python
def allocate_room(
    uow: AbstractUnitOfWork,
    room_code: str,
    guest_id: str,
) -> None:
    with uow:
        room = uow.rooms.get_by_code(room_code)
        if not room:
            raise ValueError(f"Room {room_code} not found")
        room.allocate(guest_id)
        uow.commit()
```

### When NOT to Use UoW

- **Read-only operations** — no transaction to manage
- **Single-repo, single-write use cases** — the repository's own session handling is enough
- **Framework already manages transactions** — Django's `@transaction.atomic` or FastAPI middleware may suffice

UoW shines when a use case touches **multiple repositories** in a single business transaction, or when you need to **collect domain events** from committed entities for downstream processing.

---

## Use Cases

Use cases are the single source of truth for business logic. They receive a repository (injected) and return structured results.

### Simple Use Case (Function Style)

```python
# use_cases/room_list.py
from collections.abc import Sequence
from domain.room import Room
from repository.repo_interface import RoomRepository


def room_list_use_case(
    repo: RoomRepository,
    filters: dict[str, str] | None = None,
) -> Sequence[Room]:
    """Retrieve rooms matching the given filters."""
    return repo.list(filters=filters)
```

**Why a function, not a class?** If the use case has no state, a function is simpler. Promote to a class only when you need constructor-injected dependencies beyond the repository.

### Class Style (When Multiple Dependencies)

```python
# use_cases/create_booking.py
from domain.booking import Booking
from repository.repo_interface import BookingRepository
from services.payment import PaymentGateway


class CreateBookingUseCase:
    def __init__(
        self,
        booking_repo: BookingRepository,
        payment: PaymentGateway,
    ) -> None:
        self._booking_repo = booking_repo
        self._payment = payment

    def execute(self, user_id: str, room_code: str, nights: int) -> Booking:
        # Business rules here
        room = self._booking_repo.get_room(room_code)
        if not room:
            raise ValueError(f"Room {room_code} not found")

        total = room.price * nights
        self._payment.charge(user_id, total)

        booking = Booking(user_id=user_id, room_code=room_code, nights=nights, total=total)
        self._booking_repo.save(booking)
        return booking
```

### When NOT to Use a Separate Use Case Layer

- **Thin CRUD endpoints** where the route handler IS the use case — adding a layer just forwards arguments
- **< 3 entry points** sharing the same logic — extract the layer when duplication actually appears

Use cases earn their keep when the same business operation is invoked from Web API, CLI, background worker, or tests — each with a different entry point but identical logic.

---

## Request / Response Pattern

For use cases exposed to external systems (Web, CLI), wrap input validation and output formatting in Request/Response objects. This keeps HTTP status codes and framework errors out of the business layer.

### Request Objects

```python
# requests/room_list.py
from dataclasses import dataclass, field


VALID_FILTERS = {
    "code__eq", "price__eq", "price__lt", "price__gt",
    "size__eq", "size__lt", "size__gt",
}


@dataclass(frozen=True)
class RoomListValidRequest:
    filters: dict[str, str] = field(default_factory=dict)

    def __bool__(self) -> bool:
        return True


@dataclass
class RoomListInvalidRequest:
    errors: list[dict[str, str]] = field(default_factory=list)

    def __bool__(self) -> bool:
        return False

    def add_error(self, parameter: str, message: str) -> None:
        self.errors.append({"parameter": parameter, "message": message})


def build_room_list_request(
    filters: dict[str, str] | None = None,
) -> RoomListValidRequest | RoomListInvalidRequest:
    """Factory: validate input and return the appropriate request type."""
    if filters is None:
        return RoomListValidRequest()

    invalid = RoomListInvalidRequest()
    for key in filters:
        if key not in VALID_FILTERS:
            invalid.add_error("filters", f"Unknown filter: {key}")

    if invalid.errors:
        return invalid
    return RoomListValidRequest(filters=filters)
```

### Response Objects

```python
# responses/response.py
from dataclasses import dataclass
from enum import Enum
from typing import Any


class ResponseFailureType(Enum):
    RESOURCE_ERROR = "ResourceError"
    PARAMETERS_ERROR = "ParametersError"
    SYSTEM_ERROR = "SystemError"


@dataclass(frozen=True)
class ResponseSuccess:
    value: Any

    def __bool__(self) -> bool:
        return True

    @property
    def type(self) -> str:
        return "Success"


@dataclass(frozen=True)
class ResponseFailure:
    failure_type: ResponseFailureType
    message: str

    def __bool__(self) -> bool:
        return False

    @property
    def type(self) -> str:
        return self.failure_type.value
```

### Use Case with Request/Response

```python
# use_cases/room_list.py
from repository.repo_interface import RoomRepository
from requests.room_list import RoomListValidRequest, RoomListInvalidRequest
from responses.response import ResponseSuccess, ResponseFailure, ResponseFailureType


def room_list_use_case(
    repo: RoomRepository,
    request: RoomListValidRequest | RoomListInvalidRequest,
) -> ResponseSuccess | ResponseFailure:
    if not request:
        return ResponseFailure(
            failure_type=ResponseFailureType.PARAMETERS_ERROR,
            message=str(request.errors),
        )
    try:
        rooms = repo.list(filters=request.filters)
        return ResponseSuccess(value=rooms)
    except Exception as e:
        return ResponseFailure(
            failure_type=ResponseFailureType.SYSTEM_ERROR,
            message=str(e),
        )
```

### Mapping Responses to HTTP (Flask Example)

```python
# application/rest/room.py
from flask import Blueprint, Response, json, request as http_request
from responses.response import ResponseFailureType

STATUS_MAP: dict[str, int] = {
    "Success": 200,
    ResponseFailureType.RESOURCE_ERROR.value: 404,
    ResponseFailureType.PARAMETERS_ERROR.value: 400,
    ResponseFailureType.SYSTEM_ERROR.value: 500,
}

room_bp = Blueprint("room", __name__)


@room_bp.route("/rooms", methods=["GET"])
def list_rooms() -> Response:
    filters = {k: v for k, v in http_request.args.items()}
    req = build_room_list_request(filters or None)
    response = room_list_use_case(repo=current_repo, request=req)

    return Response(
        json.dumps(response.value if response else {"error": response.message}),
        mimetype="application/json",
        status=STATUS_MAP.get(response.type, 500),
    )
```

### When NOT to Use Request/Response Objects

- **Internal-only use cases** never exposed to external systems — plain arguments and return values are fine
- **Framework already handles validation** — FastAPI's Pydantic models or Django Forms do input validation; adding another layer duplicates effort
- **Simple endpoints** — if the use case takes 1-2 primitive arguments and returns a list, the ceremony isn't worth it

The pattern pays off when the same use case serves multiple entry points (Web + CLI + worker) that each need different error format mappings.

---

## Dependency Injection in Practice

### Manual Wiring (Recommended for Most Python Projects)

```python
# application/app.py — composition root
from flask import Flask
from repository.postgresrepo import PostgresRepo
from repository.memrepo import MemRepo


def create_app(config: dict) -> Flask:
    app = Flask(__name__)

    # Wire dependencies based on config
    if config.get("TESTING"):
        app.repo = MemRepo(data=config["TEST_DATA"])
    else:
        app.repo = PostgresRepo(connection_string=config["DB_URI"])

    # Register blueprints
    from application.rest.room import room_bp
    app.register_blueprint(room_bp)

    return app
```

### Why Not a DI Framework?

Python's duck typing and first-class functions make manual wiring straightforward. Reach for a framework (`dependency-injector`, `inject`) only when:
- 20+ services with complex dependency graphs
- Multiple scopes (request-scoped, singleton, transient) needed
- Team unfamiliar with manual composition patterns

### DI with `dependency-injector` (When You Outgrow Manual Wiring)

```bash
pip install dependency-injector
```

```python
# container.py
from dependency_injector import containers, providers
from repository.postgresrepo import PostgresRepo
from repository.memrepo import MemRepo
from services.user_service import UserService


class Container(containers.DeclarativeContainer):
    config = providers.Configuration()

    database = providers.Singleton(
        PostgresRepo,
        connection_string=config.database.url,
    )

    cache = providers.Singleton(
        RedisCache,
        url=config.cache.url,
    )

    user_service = providers.Factory(
        UserService,
        repository=database,
        cache=cache,
    )


# Wire up
container = Container()
container.config.from_yaml("config.yml")

service = container.user_service()  # Auto-resolves all dependencies
```

**Key concepts**: `Singleton` (one instance), `Factory` (new instance per call), `Configuration` (external config binding).

### DI with FastAPI `Depends`

FastAPI has built-in DI — no external container needed:

```python
from typing import Annotated
from fastapi import FastAPI, Depends, Request
from contextlib import asynccontextmanager


# --- Lifespan: manage startup/shutdown resources ---

@asynccontextmanager
async def lifespan(app: FastAPI):
    db = PostgresRepo(connection_string="postgresql://localhost/mydb")
    app.state.db = db
    yield
    db.close()

app = FastAPI(lifespan=lifespan)


# --- Dependency providers ---

def get_repo(request: Request) -> RoomRepository:
    return request.app.state.db

def get_use_case(
    repo: Annotated[RoomRepository, Depends(get_repo)],
) -> RoomListUseCase:
    return RoomListUseCase(repo)


# --- Route uses injected dependencies ---

@app.get("/rooms")
async def list_rooms(
    use_case: Annotated[RoomListUseCase, Depends(get_use_case)],
):
    return use_case.execute()
```

**Advantages**: Type-safe, auto-documented in OpenAPI, testable via `app.dependency_overrides`.

### Three Injection Styles

```python
# 1. Constructor injection (RECOMMENDED — dependencies explicit at creation)
class UserService:
    def __init__(self, repo: UserRepository, cache: Cache) -> None:
        self._repo = repo
        self._cache = cache

# 2. Method injection (when dependency varies per call)
class ReportService:
    def generate(self, exporter: Exporter, data: list) -> bytes:
        return exporter.export(data)

# 3. Property injection (AVOID — leaves object in incomplete state)
class UserService:
    repo: UserRepository | None = None  # Might be None — error-prone
```

### DI Approach Selection

| Approach | Complexity | Best for |
|----------|-----------|----------|
| Manual wiring (`create_app`) | ⭐ | < 20 services, small teams |
| `dependency-injector` | ⭐⭐⭐ | General Python projects, complex graphs |
| FastAPI `Depends` | ⭐⭐ | FastAPI web applications |
| `injector` | ⭐⭐ | Simple auto-wiring needs |

---

## Configuration Management

### Pydantic Settings (Recommended for Typed Config)

```bash
pip install pydantic-settings
```

```python
# config/settings.py
from functools import lru_cache
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    """Typed configuration with automatic env variable loading."""

    database_url: str = "postgresql://localhost:5432/mydb"
    redis_url: str = "redis://localhost:6379"
    debug: bool = False
    max_connections: int = 10

    model_config = {"env_file": ".env", "env_file_encoding": "utf-8"}


@lru_cache
def get_settings() -> Settings:
    """Singleton via lru_cache — created once, cached forever."""
    return Settings()

# Usage
settings = get_settings()
print(settings.database_url)  # Reads from env var DATABASE_URL or .env file
```

**Why Pydantic Settings?**
- Type validation at startup (fail fast on bad config)
- Auto-reads from environment variables and `.env` files
- IDE autocompletion on `settings.database_url`
- Immutable by default (no accidental mutation)

### Config in Layered Architecture

```python
# application/app.py — composition root reads config
from config.settings import get_settings

def create_app() -> Flask:
    settings = get_settings()
    app = Flask(__name__)

    if settings.debug:
        app.repo = MemRepo(data=TEST_DATA)
    else:
        app.repo = PostgresRepo(connection_string=settings.database_url)

    return app
```

---

## Key Principles Summary

| Principle | Rule | Python Idiom |
|-----------|------|--------------|
| Dependency Inversion | Inner layers define interfaces, outer layers implement | `Protocol` (recommended) or `abc.ABC` |
| Entities are pure | No ORM, no framework, no I/O | `@dataclass(frozen=True, slots=True)` |
| Use cases are thin | One business operation per function/class | Plain functions or single-method classes |
| Repositories hide storage | Same interface for Postgres, Mongo, memory | Interface with `list()`, `get()`, `save()` |
| Request/Response at boundaries | Decouple HTTP from business logic | Dataclass pairs with `__bool__` |
| Composition root | Wire dependencies in one place | App factory, `main()`, or DI container |
| Configuration | Typed, validated, centralized | `pydantic_settings.BaseSettings` |

---

## References

- [Clean Architectures in Python](https://www.thedigitalcatbooks.com/pycabook-introduction/) — Leonardo Giordani
- [Cosmic Python (Architecture Patterns with Python)](https://www.cosmicpython.com/) — Harry Percival & Bob Gregory
- [PEP 3119 — Abstract Base Classes](https://peps.python.org/pep-3119/)
