# Advanced Architecture Patterns

Patterns for Python applications that have outgrown basic layered architecture. Based on Domain-Driven Design (DDD) and Event-Driven Architecture as described in *Architecture Patterns with Python* (Cosmic Python).

**Prerequisite**: Read [python-architecture.md](python-architecture.md) first. The patterns below build on Repository, Use Cases, and Unit of Work.

---

## When to Apply

Apply these patterns when:
- Multiple bounded contexts / services need to collaborate
- Business logic has complex consistency requirements
- System needs to react to state changes asynchronously
- Read and write workloads have fundamentally different characteristics

Skip when: single-service CRUD app, prototype, or team lacks infrastructure for message queues.

---

## Aggregates and Consistency Boundaries

An Aggregate is a cluster of domain objects treated as a single unit for data changes. The **Aggregate Root** is the only entry point — external code never modifies child objects directly.

### Why Aggregates?

Without them, any code can modify any entity, making it impossible to enforce business invariants consistently.

### Example

```python
from dataclasses import dataclass, field


@dataclass
class OrderLine:
    """Value Object — belongs to an Order, never accessed independently."""
    sku: str
    quantity: int
    price: float


@dataclass
class Order:
    """Aggregate Root — all modifications go through Order methods."""
    id: str
    customer_id: str
    lines: list[OrderLine] = field(default_factory=list)
    _status: str = "draft"

    def add_line(self, sku: str, quantity: int, price: float) -> None:
        if self._status != "draft":
            raise ValueError("Cannot modify a submitted order")
        self.lines.append(OrderLine(sku=sku, quantity=quantity, price=price))

    def submit(self) -> None:
        if not self.lines:
            raise ValueError("Cannot submit empty order")
        self._status = "submitted"

    @property
    def total(self) -> float:
        return sum(line.price * line.quantity for line in self.lines)
```

### Design Guidelines

- **Keep aggregates small** — smaller = better concurrency, fewer lock conflicts
- **Reference other aggregates by ID**, not by object reference
- **One aggregate per transaction** — if a use case touches multiple aggregates, use domain events for eventual consistency
- **Repository per aggregate root** — `OrderRepository`, not `OrderLineRepository`

### Concurrency Control

```python
# Optimistic locking — add a version field
@dataclass
class Order:
    id: str
    version: int = 0  # Incremented on each save

    def submit(self) -> None:
        ...
        self.version += 1

# Repository checks version on save
# UPDATE orders SET ... WHERE id = :id AND version = :expected_version
# If 0 rows updated → concurrent modification → raise ConcurrencyError
```

### Bounded Contexts

Different parts of the business may model the same real-world concept differently:

```
┌─ Warehouse Context ──┐    ┌─ Sales Context ────────┐
│ Product               │    │ Product                 │
│   sku: str            │    │   sku: str              │
│   weight: float       │    │   price: float          │
│   location: str       │    │   description: str      │
│                       │    │   image_url: str         │
└───────────────────────┘    └─────────────────────────┘
```

**Each context has its own models, repositories, and services.** They communicate via events, not shared databases.

### When NOT to Use Aggregates

- **Simple CRUD** — entities with no cross-entity invariants don't need aggregate boundaries
- **Single-entity domain** — if your domain model is one entity, it IS the aggregate; no extra ceremony needed

---

## Domain Events

Domain Events capture **something that happened** in the domain that other parts of the system need to react to.

### Defining Events

```python
from dataclasses import dataclass, field
from datetime import datetime, UTC


@dataclass(frozen=True)
class Event:
    """Base class for all domain events."""
    occurred_at: datetime = field(default_factory=lambda: datetime.now(UTC))


@dataclass(frozen=True)
class OrderSubmitted(Event):
    order_id: str
    customer_id: str
    total: float


@dataclass(frozen=True)
class PaymentReceived(Event):
    order_id: str
    amount: float


@dataclass(frozen=True)
class StockDepleted(Event):
    sku: str
    warehouse: str
```

### Recording Events on Aggregates

```python
@dataclass
class Order:
    id: str
    _events: list[Event] = field(default_factory=list, repr=False)

    def submit(self) -> None:
        if not self.lines:
            raise ValueError("Cannot submit empty order")
        self._status = "submitted"
        self._events.append(OrderSubmitted(
            order_id=self.id,
            customer_id=self.customer_id,
            total=self.total,
        ))

    def collect_events(self) -> list[Event]:
        events = list(self._events)
        self._events.clear()
        return events
```

### UoW Publishes Events After Commit

```python
class SqlAlchemyUnitOfWork(AbstractUnitOfWork):
    def commit(self) -> None:
        self._session.commit()
        self._publish_events()

    def _publish_events(self) -> None:
        for repo in [self.orders, self.products]:
            for entity in repo.seen:
                for event in entity.collect_events():
                    self.message_bus.handle(event)
```

---

## Message Bus

The Message Bus routes events to their handlers within a single application process.

### Implementation

```python
from typing import Callable, Type
from collections import defaultdict


class MessageBus:
    """In-process message bus — routes events to registered handlers."""

    def __init__(self) -> None:
        self._handlers: dict[Type[Event], list[Callable]] = defaultdict(list)

    def register(self, event_type: Type[Event], handler: Callable) -> None:
        self._handlers[event_type].append(handler)

    def handle(self, event: Event) -> None:
        for handler in self._handlers[type(event)]:
            handler(event)
```

### Registering Handlers

```python
# bootstrap.py — wire handlers at startup
def bootstrap() -> MessageBus:
    bus = MessageBus()
    bus.register(OrderSubmitted, send_confirmation_email)
    bus.register(OrderSubmitted, reserve_stock)
    bus.register(StockDepleted, notify_purchasing_team)
    return bus


def send_confirmation_email(event: OrderSubmitted) -> None:
    """Side effect — not in the domain, handled externally."""
    email.send(to=event.customer_id, subject=f"Order {event.order_id} confirmed")


def reserve_stock(event: OrderSubmitted) -> None:
    """Triggers another domain operation — may produce more events."""
    ...
```

---

## Commands vs Events

| Aspect | Command | Event |
|--------|---------|-------|
| Intent | "Do this" (imperative) | "This happened" (past tense) |
| Recipients | Exactly one handler | Zero or more handlers |
| Failure | Raises exception — caller needs to know | Handler fails independently — other handlers still run |
| Naming | `AllocateStock`, `SubmitOrder` | `StockAllocated`, `OrderSubmitted` |

### Separate Handler Types

```python
@dataclass(frozen=True)
class AllocateStock:  # Command — imperative name
    order_id: str
    sku: str
    quantity: int

@dataclass(frozen=True)
class StockAllocated:  # Event — past tense
    order_id: str
    sku: str
    quantity: int


class MessageBus:
    def handle_command(self, command: Command) -> Any:
        """Exactly one handler. Exceptions propagate."""
        handler = self._command_handlers[type(command)]
        return handler(command)

    def handle_event(self, event: Event) -> None:
        """Zero or more handlers. Failures logged, not propagated."""
        for handler in self._event_handlers.get(type(event), []):
            try:
                handler(event)
            except Exception:
                logger.exception("Error handling %s", event)
```

---

## Cross-Service Communication

For multiple services (microservices), replace the in-process message bus with an **external message broker**:

```
┌──────────┐    publish     ┌─────────────┐    subscribe    ┌──────────┐
│ Order    │ ──────────────→│ Redis /      │←───────────────│ Warehouse│
│ Service  │                │ Kafka /      │                │ Service  │
│          │←───────────────│ RabbitMQ     │──────────────→ │          │
└──────────┘    subscribe   └─────────────┘    publish      └──────────┘
```

### Publishing (Producer)

```python
import json
import redis

def publish_event(channel: str, event: Event) -> None:
    r = redis.Redis()
    r.publish(channel, json.dumps({
        "type": type(event).__name__,
        "data": asdict(event),
    }))
```

### Subscribing (Consumer)

```python
def start_consumer(bus: MessageBus) -> None:
    r = redis.Redis()
    pubsub = r.pubsub()
    pubsub.subscribe("orders")

    for message in pubsub.listen():
        if message["type"] == "message":
            data = json.loads(message["data"])
            event = deserialize_event(data)
            bus.handle(event)
```

### Trade-offs

- **Pro**: Services are decoupled — deploy, scale, fail independently
- **Con**: Eventual consistency — no instant confirmation across services
- **Con**: Infrastructure complexity — needs message broker, monitoring, dead-letter queues
- **Con**: Debugging is harder — no single call stack, need distributed tracing

---

## CQRS (Command-Query Responsibility Segregation)

Reads and writes have fundamentally different characteristics:

| Aspect | Writes (Commands) | Reads (Queries) |
|--------|-------------------|-----------------|
| Complexity | High (business rules, validation) | Low (select + format) |
| Consistency | Must be strongly consistent | Can tolerate staleness |
| Shape | Normalized (entities, aggregates) | Denormalized (view-optimized) |
| Volume | Low | High |

### Separate Read and Write Paths

```python
# WRITE path — goes through domain model, use cases, UoW
def submit_order(uow: AbstractUnitOfWork, order_data: dict) -> str:
    with uow:
        order = Order(**order_data)
        order.submit()
        uow.orders.add(order)
        uow.commit()
    return order.id

# READ path — bypasses domain model entirely, hits DB directly
def get_order_summary(order_id: str, session: Session) -> dict:
    """Raw SQL or simple ORM query — no domain objects needed."""
    row = session.execute(
        text("SELECT id, customer_id, total, status FROM order_view WHERE id = :id"),
        {"id": order_id},
    ).one_or_none()
    return dict(row._mapping) if row else {}
```

### View Tables (Read Models)

Maintain denormalized tables optimized for specific queries, updated by event handlers:

```python
def update_order_view(event: OrderSubmitted) -> None:
    """Event handler — updates the read model when an order is submitted."""
    session.execute(
        text("""
            INSERT INTO order_view (id, customer_id, total, status, submitted_at)
            VALUES (:id, :customer_id, :total, 'submitted', :submitted_at)
        """),
        {
            "id": event.order_id,
            "customer_id": event.customer_id,
            "total": event.total,
            "submitted_at": event.occurred_at,
        },
    )
```

### When NOT to Use CQRS

- **Read and write patterns are similar** — one set of models serves both fine
- **Low traffic** — the optimization doesn't justify the maintenance cost
- **No event infrastructure** — CQRS works best with domain events to keep read models in sync

---

## Pattern Adoption Roadmap

Don't adopt everything at once. Start small, add patterns when pain appears:

```
Stage 1: Domain Modeling
  → Entity + Value Object + dataclass
  → Pure domain logic, unit-testable
  → ALWAYS worth doing, even without other patterns

Stage 2: Repository + Use Cases
  → Decouple storage from domain
  → Service layer for orchestration
  → Worth it at 3+ use cases sharing data access

Stage 3: Unit of Work
  → Transaction management across repositories
  → Worth it when use cases touch multiple repos

Stage 4: Domain Events + Message Bus
  → Decouple side effects from domain logic
  → Worth it when actions trigger cross-cutting reactions

Stage 5: CQRS
  → Separate read/write models
  → Worth it when read patterns diverge significantly from write patterns

Stage 6: Cross-Service Events
  → Microservice communication via message broker
  → Worth it when bounded contexts need independent deployment
```

**The golden rule**: Each pattern solves a specific problem. If you don't have the problem, don't add the pattern.

---

## References

- [Architecture Patterns with Python (Cosmic Python)](https://www.cosmicpython.com/) — Harry Percival & Bob Gregory (free online)
- [Domain-Driven Design](https://www.dddcommunity.org/book/evans_2003/) — Eric Evans
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) — Robert C. Martin
