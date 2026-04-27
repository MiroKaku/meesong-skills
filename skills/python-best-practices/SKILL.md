---
name: python-best-practices
description: "Modern Python development patterns and best practices. Use this skill whenever writing, reviewing, or refactoring Python code — including type hints, dataclasses, error handling, async patterns, singleton, thread safety, Protocol vs ABC interfaces, repository/DI/UoW architecture, pytest testing (TDD, mocks, fakes, integration), FastAPI/Flask patterns, Pydantic settings, domain events, CQRS, and aggregates. Trigger even for simple Python questions about naming, imports, or code style."
---

# Python Best Practices

Modern Python development patterns for Python 3.10+ based on PEP 8, Google Python Style Guide, and current community standards.

## How to Use This Skill

This skill is organized as a routing table. Find your topic below and read the linked section for detailed patterns and examples. The standards files contain the authoritative guidance — use them as your primary reference when writing or reviewing code.

## Topic Router

Use this table to find the right reference for your task:

| Topic | Go to |
|-------|-------|
| **Type hints** (generics, unions, TypedDict, aliases) | [python-core.md § Type Annotations](standards/python-core.md) |
| **Data structures** (dataclass vs attrs vs pydantic) | [python-core.md § Data Structures](standards/python-core.md) |
| **Error handling** (specific exceptions, chaining, early validation) | [python-core.md § Error Handling](standards/python-core.md) |
| **Resource management** (context managers, pathlib) | [python-core.md § Resource Management](standards/python-core.md) |
| **Path handling** (pathlib, security) | [python-core.md § Path Handling](standards/python-core.md) |
| **Async** (gather, semaphore, CPU-bound offload) | [python-core.md § Async Programming](standards/python-core.md) |
| **Singleton** (module-level, decorator, thread safety) | [python-core.md § Singleton Patterns](standards/python-core.md) |
| **Thread safety** (GIL, locks, RLock) | [python-core.md § Thread Safety Basics](standards/python-core.md) |
| **Module vs Class decision** | [python-core.md § Functions and Classes](standards/python-core.md) |
| **Naming, imports, docstrings** | [python-core.md § Naming Conventions / Imports / Docstrings](standards/python-core.md) |
| **Comprehensions, generators, strings** | [python-core.md § Comprehensions / String Handling](standards/python-core.md) |
| **Project structure** (layered layout, dependency direction) | [python-architecture.md § Layered Project Structure](standards/python-architecture.md) |
| **Domain models** (Entity vs Value Object, ORM separation) | [python-architecture.md § Domain Models](standards/python-architecture.md) |
| **Repository pattern** (Protocol vs ABC, in-memory, Postgres) | [python-architecture.md § Repository Pattern](standards/python-architecture.md) |
| **Unit of Work** (transaction boundaries) | [python-architecture.md § Unit of Work Pattern](standards/python-architecture.md) |
| **Use cases** (function vs class style) | [python-architecture.md § Use Cases](standards/python-architecture.md) |
| **Request/Response pattern** (validation, HTTP mapping) | [python-architecture.md § Request / Response Pattern](standards/python-architecture.md) |
| **Dependency injection** (manual, dependency-injector, FastAPI Depends) | [python-architecture.md § Dependency Injection in Practice](standards/python-architecture.md) |
| **Configuration** (Pydantic Settings) | [python-architecture.md § Configuration Management](standards/python-architecture.md) |
| **Aggregates** (consistency boundaries, concurrency) | [python-advanced-architecture.md § Aggregates](standards/python-advanced-architecture.md) |
| **Domain events** (defining, recording, publishing) | [python-advanced-architecture.md § Domain Events](standards/python-advanced-architecture.md) |
| **Message bus** (in-process routing, commands vs events) | [python-advanced-architecture.md § Message Bus](standards/python-advanced-architecture.md) |
| **CQRS** (read/write separation, view tables) | [python-advanced-architecture.md § CQRS](standards/python-advanced-architecture.md) |
| **Cross-service communication** (Redis/Kafka pub-sub) | [python-advanced-architecture.md § Cross-Service Communication](standards/python-advanced-architecture.md) |
| **TDD workflow** (Red-Green-Refactor, gear shifting) | [testing-pytest.md § TDD Workflow / Strategy Evolution](standards/testing-pytest.md) |
| **Fake vs Mock** (when to use which) | [testing-pytest.md § Fake vs Mock](standards/testing-pytest.md) |
| **Integration testing** (marks, Docker fixtures) | [testing-pytest.md § Integration Testing](standards/testing-pytest.md) |
| **Mock strategies** (mock at boundaries, never mock ORM) | [testing-pytest.md § Mock Strategies for Layered Architecture](standards/testing-pytest.md) |
| **Test structure** (AAA, fixtures, parametrize) | [testing-pytest.md § Test Structure / Fixtures](standards/testing-pytest.md) |

## Critical Rules (Always Apply)

These rules apply regardless of which standards file you reference:

1. **Full type annotations on all functions** — Every parameter and return value MUST have explicit type annotations, including `-> None` for void functions. This is non-negotiable. Code must pass `pyright --pythonversion 3.10` in basic mode without errors.
2. **No bare `Any`** — Never use `typing.Any` unless the value truly can be anything (e.g., JSON deserialization). When you must, add a `# type: ignore[<rule>]` comment explaining why. Prefer `object` for "I don't care about the type" and narrow generic types (`T`) for "same type but unknown."
3. **Modern type hints only** — `list[str]`, `dict[str, int]`, `str | None`. Never `typing.List`, `typing.Dict`, `typing.Optional`.
4. **`@dataclass(slots=True)`** on domain entities. Add `frozen=True` for value objects.
5. **`Protocol` over `abc.ABC`** for interfaces (unless runtime isinstance checks needed).
6. **Specific exceptions** — Never bare `except:` or broad `except Exception:`. Chain with `from`.
7. **Context managers** for all resources. `pathlib.Path` for file operations.
8. **FastAPI: `Annotated[Dep, Depends(provider)]`** — Not the old `param = Depends(...)` style.
9. **Custom errors inherit `ValueError`/`TypeError`** for business rule violations, not bare `Exception`.
10. **Tests use `pytest.raises`** — Not `try/except + assert False`.
11. **FakeRepository for use case tests** — Never mock ORM internals.
12. **`with uow:`** context manager pattern for Unit of Work in use cases.

### Type Annotation Examples

```python
# GOOD — fully annotated, pyright-clean
def create_user(email: str, name: str, repository: UserRepository) -> User:
    ...

def process_items(items: list[dict[str, int]]) -> None:
    ...

# BAD — missing return type, untyped parameter
def create_user(email, name, repository):
    ...

def process_items(items) -> None:  # parameter untyped
    ...

# BAD — bare Any
from typing import Any
def handle(data: Any) -> Any:  # Never do this
    ...

# ACCEPTABLE — Any with justification for raw JSON
import json
def parse_config(path: Path) -> dict[str, object]:  # Use object, not Any
    raw: object = json.loads(path.read_text())
    ...
```

## Key Principles

1. **Readability counts** — Code is read more often than written
2. **Explicit is better than implicit** — Clear intent over cleverness
3. **Errors should never pass silently** — Handle or propagate explicitly
4. **Flat is better than nested** — Limit nesting depth
5. **Practicality beats purity** — Standards serve code, not vice versa
