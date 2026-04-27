# Pytest Testing Standards

Standards for writing reliable, isolated pytest tests in Python projects. Covers unit tests, integration tests, TDD workflow, and mock strategies for layered architectures.

## Test Structure

### Naming Conventions

```python
# Test files: test_<module>.py
test_user_service.py
test_build_wrapper.py

# Test functions: test_<behavior>
def test_detect_wrapper_finds_unix_on_unix():
    ...

def test_returns_none_when_missing():
    ...
```

### AAA Pattern

Structure tests with Arrange-Act-Assert:

```python
def test_calculate_total():
    # Arrange
    items = [Item(price=10), Item(price=20)]

    # Act
    result = calculate_total(items)

    # Assert
    assert result == 30
```

## Test Isolation

### Working Directory Restoration

Tests that change `cwd` must restore it. Use an autouse fixture as a safety net:

```python
import os
import pytest

@pytest.fixture(autouse=True)
def _restore_cwd():
    """Restore cwd after each test to prevent pollution."""
    original_cwd = os.getcwd()
    yield
    if os.getcwd() != original_cwd:
        os.chdir(original_cwd)
```

For explicit cwd changes within a test, use `monkeypatch`:

```python
def test_script_in_different_directory(monkeypatch, tmp_path):
    monkeypatch.chdir(tmp_path)
    # Test runs with tmp_path as cwd
    # Automatically restored after test
```

### Temporary Directories

Use `tmp_path` for isolated file operations:

```python
def test_creates_output_file(tmp_path):
    output = tmp_path / "result.json"
    generate_report(output)
    assert output.exists()
```

## Script Path Discovery (Project-Specific Pattern)

> **Note**: This pattern is useful in projects where scripts are run from varying working directories. Skip if your project uses a standard package layout with `pyproject.toml`.

Scripts using `Path.cwd()` break when tests run from different directories. Use dual-path discovery:

```python
from pathlib import Path

# Script-relative path (works regardless of cwd)
SCRIPT_DIR = Path(__file__).resolve().parent
_ROOT_FROM_SCRIPT = SCRIPT_DIR.parent.parent.parent

def find_project_root() -> Path | None:
    """Find root with cwd-first, script-relative fallback.

    cwd-first allows tests to use fixture directories.
    Script-relative fallback works when cwd is different.
    """
    # Check cwd-based paths first (supports test fixtures)
    if (Path.cwd() / 'expected_marker').is_dir():
        return Path.cwd()

    # Fallback to script-relative (works regardless of cwd)
    if _ROOT_FROM_SCRIPT.is_dir():
        return _ROOT_FROM_SCRIPT

    return None
```

## Fixtures

### Scope and Autouse

```python
# Function scope (default) - runs for each test
@pytest.fixture
def sample_data():
    return {"key": "value"}

# Module scope - runs once per test file
@pytest.fixture(scope="module")
def database_connection():
    conn = create_connection()
    yield conn
    conn.close()

# Autouse - runs automatically for every test
@pytest.fixture(autouse=True)
def _clear_cache():
    cache.clear()
    yield
```

### Parametrization

```python
@pytest.mark.parametrize("input,expected", [
    ("hello", "HELLO"),
    ("world", "WORLD"),
    ("", ""),
])
def test_uppercase(input, expected):
    assert input.upper() == expected
```

## Mocking

### Patching Module State

```python
from unittest.mock import patch

def test_platform_detection():
    with patch('module.IS_WINDOWS', True):
        result = detect_wrapper()
        assert 'bat' in result
```

### Patching Functions

```python
def test_fallback_to_system(tmp_path):
    with patch('shutil.which', return_value='/usr/bin/tool'):
        result = detect_wrapper(str(tmp_path), 'tool', 'tool.bat', 'tool')
        assert result == 'tool'
```

## Assertions

### Basic Assertions

```python
assert result == expected
assert item in collection
assert value is None
assert len(items) == 3
```

### Exception Testing

```python
import pytest

def test_raises_on_invalid_input():
    with pytest.raises(ValueError, match="must be positive"):
        process_value(-1)
```

### Approximate Comparisons

```python
assert result == pytest.approx(3.14159, rel=1e-3)
```

## Test Organization

### Shared Infrastructure

Place shared fixtures and helpers in `conftest.py`:

```python
# test/conftest.py
import pytest

@pytest.fixture
def sample_config():
    return {"debug": True}

def run_script(script_path, *args):
    """Helper to run scripts with subprocess."""
    ...
```

### Test File Structure

```
test/
├── conftest.py              # Shared fixtures
├── bundle_name/
│   ├── conftest.py          # Bundle-specific fixtures
│   ├── test_feature.py
│   └── test_integration.py
```

---

## TDD Workflow

### Red → Green → Refactor

```python
# 1. RED: Write a failing test first
def test_room_list_returns_all_rooms():
    repo = MemRepo(data=SAMPLE_ROOMS)
    result = room_list_use_case(repo)
    assert len(result) == 4

# 2. GREEN: Write minimal code to make it pass
def room_list_use_case(repo):
    return repo.list()

# 3. REFACTOR: Clean up without changing behavior
#    Add type hints, improve naming, extract helpers
```

### TDD for Use Cases

Always test use cases in isolation from external systems:

```python
from unittest.mock import MagicMock

def test_use_case_calls_repository():
    """Verify the use case delegates to the repo — not what the repo returns."""
    repo = MagicMock()
    repo.list.return_value = [Room.from_dict(SAMPLE_ROOMS[0])]

    result = room_list_use_case(repo)

    repo.list.assert_called_once()
    assert len(result) == 1
```

### TDD for Domain Models

Test data creation, equality, and serialization round-trips:

```python
def test_room_model_init():
    room = Room(code=uuid4(), size=200, price=10.0, longitude=-0.09, latitude=51.75)
    assert room.size == 200

def test_room_from_dict_round_trip():
    data = {"code": str(uuid4()), "size": 200, "price": 10.0, "longitude": -0.09, "latitude": 51.75}
    room = Room.from_dict(data)
    assert room.to_dict() == data
```

---

## TDD Strategy Evolution (Low Gear → High Gear)

Like shifting gears on a bicycle: start in low gear (fine-grained domain tests), shift to high gear (service-level tests) as the project stabilizes.

### Low Gear — Early Development

Write tests against **domain models and individual functions** directly. Fast feedback, tight coupling to implementation:

```python
# Fine-grained — tests every domain method
def test_room_can_be_allocated():
    room = Room(code=uuid4(), size=200, price=50.0)
    room.allocate(guest_id="guest-1")
    assert room.is_allocated

def test_room_cannot_double_allocate():
    room = Room(code=uuid4(), size=200, price=50.0)
    room.allocate(guest_id="guest-1")
    with pytest.raises(AlreadyAllocatedError):
        room.allocate(guest_id="guest-2")
```

### High Gear — Mature Project

Replace fine-grained domain tests with **service-level tests** that exercise the same logic through the use case layer. Less coupling to internal implementation, more freedom to refactor:

```python
# Coarse-grained — same behavior, tested via use case
def test_allocate_room_via_service():
    uow = FakeUnitOfWork()
    uow.rooms = MemRepo(data=[SAMPLE_ROOM])

    allocate_room(uow=uow, room_code=str(SAMPLE_ROOM["code"]), guest_id="guest-1")

    assert uow.committed is True

def test_allocate_nonexistent_room_fails():
    uow = FakeUnitOfWork()  # empty repo

    with pytest.raises(ValueError, match="not found"):
        allocate_room(uow=uow, room_code="bad-code", guest_id="guest-1")
```

### When to Shift

```
Project kickoff    → Low gear: domain-level tests (fast iteration)
Feature complete   → High gear: service-level tests (safe refactoring)
Legacy rescue      → Start with high-gear E2E, then push tests down
```

**The bicycle metaphor**: You don't remove low gear — you keep a few critical domain tests for complex business rules. But the bulk of your suite should live at the service level, where refactoring doesn't break tests.

---

## Fake vs Mock: Two TDD Schools

### Classic-style TDD (Fakes)

Build **simplified in-memory implementations** of your interfaces:

```python
class FakeRepository:
    """Real behavior, fake storage — tests exercise actual logic paths."""

    def __init__(self, data: list[dict] | None = None) -> None:
        self._data = [Room.from_dict(d) for d in (data or [])]

    def list(self, filters=None) -> list[Room]:
        if not filters:
            return list(self._data)
        # Real filter logic — simplified but functional
        return [r for r in self._data if self._matches(r, filters)]

    def add(self, room: Room) -> None:
        self._data.append(room)
```

**Pros**: Tests real behavior paths. Survives refactoring of internals. Easy to reason about.
**Cons**: Must maintain fake implementations alongside real ones.

### London-school TDD (Mocks)

Verify **interactions** between collaborators using `unittest.mock`:

```python
from unittest.mock import MagicMock

def test_allocate_calls_repo_and_commits():
    repo = MagicMock()
    repo.get_by_code.return_value = sample_room
    uow = MagicMock()
    uow.rooms = repo

    allocate_room(uow=uow, room_code="abc", guest_id="guest-1")

    repo.get_by_code.assert_called_once_with("abc")
    uow.commit.assert_called_once()
```

**Pros**: No fake implementations to maintain. Precise interaction verification.
**Cons**: Tightly coupled to implementation. Breaks when you rename methods or change call order.

### When to Use Which

| Situation | Approach |
|-----------|----------|
| Testing use cases / service layer | **Fakes** — resilient to refactoring |
| Testing web layer calls use case correctly | **Mocks** — verify delegation without running business logic |
| Testing repository against real DB | **Neither** — integration test with real DB |
| Complex business rules with edge cases | **Fakes** — exercise real logic paths |
| Quick verification of wiring/glue code | **Mocks** — fast and focused |

**Pragmatic default**: Use Fakes for the core domain boundary (repository, UoW), Mocks for the outer boundaries (web layer, external APIs).

---

## Integration Testing

### When to Write Integration Tests

- Real database queries (SQLAlchemy, Django ORM, pymongo)
- External API calls
- File system operations beyond `tmp_path`
- Docker-dependent services

### Labeling with pytest.mark

Register custom marks in `pytest.ini` or `pyproject.toml`:

```ini
# pytest.ini
[pytest]
markers =
    integration: Tests that require external services (database, API)
```

```python
# tests/repository/postgres/test_postgresrepo.py
import pytest

pytestmark = pytest.mark.integration  # Mark entire module

def test_repository_list_returns_all_rooms(pg_session):
    repo = PostgresRepo(pg_session)
    rooms = repo.list()
    assert len(rooms) == 4
```

### Skip Integration Tests by Default

```python
# tests/conftest.py
def pytest_addoption(parser):
    parser.addoption(
        "--integration",
        action="store_true",
        default=False,
        help="Run integration tests (requires external services)",
    )


def pytest_collection_modifyitems(config, items):
    if config.getoption("--integration"):
        return  # Run everything
    skip_integration = pytest.mark.skip(reason="Pass --integration to run")
    for item in items:
        if "integration" in item.keywords:
            item.add_marker(skip_integration)
```

```bash
# Unit tests only (fast, default)
pytest

# Include integration tests
pytest --integration
```

### Database Fixtures with Docker

```python
# tests/conftest.py
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import Session

from repository.orm_models import Base


@pytest.fixture(scope="session")
def pg_engine():
    """Create a test database engine. Assumes Docker Postgres is running."""
    engine = create_engine("postgresql://test:test@localhost:5433/testdb")
    Base.metadata.create_all(engine)
    yield engine
    Base.metadata.drop_all(engine)
    engine.dispose()


@pytest.fixture
def pg_session(pg_engine):
    """Per-test session with automatic rollback."""
    with Session(pg_engine) as session:
        session.begin_nested()  # SAVEPOINT
        yield session
        session.rollback()
```

---

## Mock Strategies for Layered Architecture

### The Golden Rule: Mock at Boundaries, Not Internals

```
                   Mock HERE (interfaces)
                         ↓
  Web Layer  →  Use Case  →  Repository Interface  →  Database
       ↑                          ↑
  Mock HERE                  Mock HERE
  (mock use case)            (mock repo)
```

**Which test double to use at each boundary?** See the [Fake vs Mock](#fake-vs-mock-two-tdd-schools) section above for when to choose Fakes vs Mocks. Summary:
- **Repository boundary** → Fakes (resilient to refactoring) or Mocks (quick wiring checks)
- **Use Case boundary** → Mocks (verify delegation from web layer)
- **ORM internals** → **NEVER mock** — use integration tests with a real database

### Mock the Use Case (When Testing Web/CLI Layer)

```python
from unittest.mock import patch

def test_flask_endpoint_returns_json(client):
    """Test that the web layer correctly serializes the response.
    We mock the use case — we're NOT testing business logic here."""
    mock_rooms = [Room(code=uuid4(), size=200, price=10.0, longitude=0, latitude=0)]

    with patch("application.rest.room.room_list_use_case") as mock_uc:
        mock_uc.return_value = ResponseSuccess(value=mock_rooms)
        response = client.get("/rooms")

    assert response.status_code == 200
    assert response.content_type == "application/json"
    data = response.get_json()
    assert len(data) == 1
```

### NEVER Mock the ORM

```python
# BAD — Mocking SQLAlchemy internals is brittle and tests nothing useful
def test_postgres_repo_bad():
    mock_session = MagicMock()
    mock_session.query.return_value.filter.return_value.all.return_value = [...]
    # This tests your mock setup, not your query logic

# GOOD — Use a real database with integration tests
@pytest.mark.integration
def test_postgres_repo_list_with_filter(pg_session, sample_rooms):
    repo = PostgresRepo(pg_session)
    rooms = repo.list(filters={"price__gt": "50"})
    assert all(r.price > 50 for r in rooms)
```

**Why?** ORM query chains (`session.query().filter().join()`) are implementation details. Mocking them couples your tests to the ORM's internal API. When you upgrade SQLAlchemy or refactor a query, every mock breaks — even though the behavior is correct.

---

## Running Tests

```bash
# Unit tests only (fast, default)
pytest

# Include integration tests
pytest --integration

# Run specific test file
pytest tests/use_cases/test_room_list.py

# Run with parallel execution
pytest -n auto

# Run with coverage
pytest --cov=src --cov-report=term-missing
```
