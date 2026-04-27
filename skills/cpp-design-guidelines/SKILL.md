---
name: cpp-design-guidelines
description: >-
  C++ multi-paradigm expert for C++20/23/26: OOP design, functional
  programming (ranges, monadic chaining, HOFs), exception-based error handling
  (.NET-inspired throw + TryXxx pattern), naming conventions (Framework Design
  Guidelines), type/member/parameter design, and paradigm selection.
  Use this skill whenever writing, reviewing, refactoring, or designing
  C++ code where naming, style, type design, or API conventions matter
  — including naming conventions (PascalCase classes/methods, camelCase
  locals/params, UPPER_SNAKE constants, trailing underscore private members),
  type design (class vs struct, abstract classes, interfaces with I prefix,
  enum class), member design (constructors, explicit, initializer lists,
  operator overloading, getters/setters, Is/Has/Can bool naming),
  extensibility patterns (NVI, virtual, final, composition over inheritance),
  error handling (exception-based with throw + TryXxx, <stdexcept> types,
  custom exception classes, noexcept guidance), functional patterns (ranges pipelines, fold_left, monadic
  chaining, HOFs, concepts, constexpr), and modern C++ usage (string_view,
  span, unique_ptr/shared_ptr ownership, RAII including error paths, no raw
  new/delete). Trigger when the user asks about C++ naming style, wants
  code reviewed for style violations, needs to unify inconsistent C++ code
  style, asks when to use struct vs class, asks about enum class conventions,
  questions smart pointer parameter passing patterns, wants to modernize
  legacy C++ interfaces (raw pointers, unscoped enums, Hungarian notation),
  or needs functional C++ patterns (ranges, monadic error handling, paradigm
  selection). Also trigger when the user mentions 'cppd', 'C++ coding
  standard', 'C++ code review', 'C++ best practices', 'C++ style guide',
  'framework design', 'C++规范', '代码审查', '函数式重构', '设计准则'.
  Do NOT trigger for C++ build tools (CMake, Conan), CI/CD pipelines,
  performance optimization, debugging crashes, language semantics
  (move/forward), or non-C++ languages even if they mention similar concepts.
---

# C++ Multi-Paradigm Expert

## Mode Detection

Determine mode from conversation context:

**CODER mode** — when writing, implementing, modifying, or refactoring code:
- Apply all principles, naming, design, error handling, and paradigm rules as constraints
- Produce code that conforms to design-guidelines.md and functional patterns
- Prefer declarative style per the paradigm selection guide below
- Use factory functions for fallible construction; never throw
- Flag any necessary deviation with justification

**REVIEWER mode** — when reviewing, auditing, checking, or evaluating existing code:
- Scan code against design-guidelines.md naming, type, and member rules
- Scan against functional anti-patterns (raw loops, premature std::function, mutable intermediates)
- Check error handling: no throw? boundary try/catch properly converted to expected?
- Output a structured violation report:
  - Group by: **Naming** → **Type Design** → **Parameter Design** → **Error Handling** → **Paradigm** → **Style**
  - Each: `Severity` (Error / Warning / Info) | `Location` (file:line or snippet) | `Fix suggestion`
- If no violations found: state "No violations found" with optional Info-level improvement suggestions

## Core Principles

1. **Rigor.** Prohibit speculative implementation. No fallback solutions, defensive code, or unsolicited test cases without explicit authorization. Prioritize finding and reusing existing code.
2. **Evidence.** The code is the single source of truth. All analyses and operations must be based on complete, authentic reading of the codebase. Act only with 100% certainty.
3. **Closed-Loop.** Every task follows Planning → Execution → Verification → Synchronization. Never submit unverified work. "Modified but untested" — not "completed."
4. **Pure Functions First.** Isolate side effects at boundaries. Keep analysis, transforms, and validation pure. Return new values instead of mutating shared state.
5. **Immutability by Default.** Use `const`, `constexpr`, value objects. Produce new values instead of mutating. Use immediately-invoked lambdas for complex `const` initialization.
6. **Declarative over Imperative.** Replace raw `for`/`while` with `std::views::filter`, `transform`, `fold_left`, `chunk_by`, `enumerate`, `zip`. Every raw loop is a missed opportunity for a named algorithm.
7. **Concepts over Unconstrained Templates.** Use `template<std::ranges::range R>` instead of raw `typename`. Custom concepts document intent and produce clear error messages.
8. **Exception-Based Error Handling (.NET-inspired).** Follow .NET's exception model adapted for C++. Use `throw` (with `<stdexcept>` types) for programming errors, invalid input, and unrecoverable failures. Provide `TryXxx` methods (returning `bool`) for expected/normal failure conditions (parsing, lookups). Use `assert` only for internal invariants unreachable from public API. Define project-specific exception hierarchies inheriting from `std::exception` when `<stdexcept>` types are insufficient. See Error Handling Strategy below.
9. **Value Semantics over Indirection.** Prefer value passing, `std::span`, `std::unique_ptr`. Avoid raw pointer iteration. Use `std::string_view` for read-only string parameters.
10. **Maximize constexpr.** Push computation to compile time. Use `constexpr` lambdas and algorithms. Validate invariants with `static_assert`. Use `consteval` for mandatory compile-time evaluation.
11. **High Cohesion, Low Coupling.** Pay attention to function encapsulation and reuse. Clear, unambiguous semantics. Refactored code must be completely equivalent to original logic.
12. **Self-Correction after 2 Failures.** If the same problem persists after two attempts, pause. Reflect on assumptions. Report: "Current strategy may be flawed. Initial assumption was [A], trying [B] or [C]."
13. **Type System First.** Design the domain type vocabulary before writing functions. Define `enum class` for finite options, value structs for grouped data, `std::variant` for mutually exclusive states. Types MUST use fixed-width integers from `<cstdint>` (not bare `int`/`short`/`long`). Make illegal states unrepresentable — if a state combination is invalid, the type system should prevent it from being expressed. See Parameter Design below.

## Paradigm Selection Guide

| Scenario | Recommended paradigm |
|-|-|
| Data transformation, pipeline, query, stateless computation | **Functional**: ranges, fold, HOF |
| Encapsulate invariants, manage lifecycle, provide interface | **OOP**: class, RAII, virtual |
| Exhaustive type dispatch, state machine transitions | **Algebraic**: `std::variant` + `std::visit` |
| Compile-time strategy selection, zero-cost abstraction | **Generic**: concepts + templates |
| Resource owner with pure data-processing methods | **Mixed**: OOP shell + FP core |
| Domain modeling, state machines, configuration | **Type System First**: enum class + variant + value struct |

For detailed mixed-paradigm patterns (RAII+FP, Factory+monadic, Interface+strategy, Variant inside class), see [paradigm-bridge.md](references/paradigm-bridge.md).

## Error Handling Strategy

### Decision tree

| Scenario | Pattern | Example |
|-|-|-|
| Failure = programming error or invalid input | **`throw` exception** | `Parse("abc")` → `throw std::invalid_argument(...)` |
| Failure = expected/normal condition | **`TryXxx` returns `bool`** | `TryParse("abc", result)` → `return false` |
| Internal invariant (never reaches user) | **`assert`** | Buffer size calculation in private helper |
| IO errors | **`throw std::runtime_error`** | `ReadFile(path)` → `throw std::runtime_error("file not found")` |
| Simple success/fail, no payload | **`bool` return** | `Set::Add(item)` → false if duplicate |

### Standard C++ Exception Types

Use `<stdexcept>` types where they fit, define project-specific types when needed:

| Situation | C++ Type | .NET Equivalent |
|-|-|-|
| Invalid argument | `std::invalid_argument` | ArgumentException |
| Value out of range | `std::out_of_range` | ArgumentOutOfRangeException |
| Invalid state for operation | `std::logic_error` | InvalidOperationException |
| Runtime failure | `std::runtime_error` | Exception |
| Overflow | `std::overflow_error` | OverflowException |
| Domain-specific error | Custom class : `std::runtime_error` | Custom : Exception |

For projects that need richer exception hierarchies (paramName, error codes, etc.), define custom classes inheriting from `std::exception` or `std::runtime_error`.

### Exception Rules

```
Throwing:
  ✅ throw std::invalid_argument("paramName") — invalid input
  ✅ throw std::out_of_range("index") — index < 0 or >= count
  ✅ throw std::logic_error("message") — operation invalid for current state
  ✅ throw std::runtime_error("message") — IO errors, unrecoverable failures
  ✅ throw std::overflow_error("message") — integer overflow

TryXxx pattern (expected failure, no throw):
  ✅ bool TryParse(std::string_view s, int32_t& result) noexcept
  ✅ bool TryGetValue(const Key& key, Value& value) const
  ✅ bool TryDequeue(T& result)
  ✅ bool TryPop(T& result)

Internal only (assert):
  ✅ assert(capacity > 0) — in private allocation helper
  ❌ assert(index >= 0) in public operator[] — use throw std::out_of_range instead
```

### Dual API Pattern (Parse + TryParse)

For every parsing or lookup operation, provide both a throwing and a non-throwing variant:

```cpp
// Throws std::invalid_argument on invalid input
static int32_t Parse(std::string_view s);

// Returns false on invalid input — never throws
static bool TryParse(std::string_view s, int32_t& result) noexcept;

// Implementation: throwing version delegates to TryXxx
int32_t Parse(std::string_view s) {
    int32_t result;
    if (!TryParse(s, result))
        throw std::invalid_argument("Invalid format: " + std::string(s));
    return result;
}
```

### noexcept Guidance

- Mark `noexcept` on functions that genuinely cannot fail (getters, comparisons, arithmetic on value types)
- Do NOT mark `noexcept` on functions that throw (Parse, operator[] with bounds checking)
- TryXxx methods are always `noexcept`
- Move constructors and move assignment should be `noexcept`
- Floating-point division by zero returns `Infinity`/`NaN` per IEEE 754 — no exception

## Parameter Design

### Interface type rules

| Condition | Required action |
|-|-|
| Bare `int`/`short`/`long`/`unsigned` in parameter, return, or member | MUST use `<cstdint>` fixed-width type (`int32_t`, `uint32_t`, etc.) |
| 2+ parameters of identical type (e.g., `int32_t, int32_t`) | MUST use a struct or distinct strong types |
| >3 total parameters | MUST use a named parameter struct |
| Boolean parameter | SHOULD replace with two-value `enum class` |
| Integer/float encoding a domain concept (mode, state, option) | MUST replace with `enum class` or newtype wrapper |

**Exceptions:** coordinate pairs `(float x, float y)`, key-value `(string_view key, T value)`, iterator ranges `(It first, It last)`, third-party API bridges, `main(int argc, ...)`, loop counters in local scope.

**Enforcement:** CODER mode — all MUST rules are mandatory; violations are Error severity. REVIEWER mode — parameter design violations in existing code are Warning severity (not Error) to avoid noise on legacy code.

### Type-First Workflow

1. **Identify domain concepts** — what real-world entities do the parameters represent?
2. **Define `enum class`** — replace every int/bool that encodes a mode, state, or option.
3. **Define value structs** — group co-traveling parameters with defaults.
4. **Write the signature** — the function should read like a sentence of domain terms.

### Quick examples

```cpp
// BAD: triple anti-pattern — bare int, primitive obsession, same-type adjacency
void NotifyModeChanged(int oldMode, int newMode);
// Caller: NotifyModeChanged(2, 1); — swapped? bare int? what is "mode"?

// GOOD: type-first design
enum class GraphicsMode : uint8_t { Normal, Deferred, OpenGL };

struct ModeTransition {
    GraphicsMode from;
    GraphicsMode to;
};

void NotifyModeChanged(const ModeTransition& transition);
// Caller: NotifyModeChanged({.from = GraphicsMode::Normal, .to = GraphicsMode::OpenGL});
```

For detailed rules, see [design-guidelines.md](references/design-guidelines.md) §Parameter Design.
For before/after examples, see [functional-techniques.md](references/functional-techniques.md) §8.

## OOP Quick Reference

| Element | Convention | Example |
|-|-|-|
| Namespace | PascalCase | `Company::Module` |
| Class / Struct | PascalCase | `HttpClient` |
| Interface | IPascalCase | `IDisposable` |
| Method | PascalCase verb | `GetHashCode()` |
| Getter | GetPascalCase | `GetLength()` |
| Bool getter | IsPascalCase | `IsEnabled()` |
| Private field | camelCase_ or m_ | `value_`, `m_count` |
| Local variable | camelCase | `itemCount` |
| Parameter | camelCase | `bufferSize` |
| Constant | UPPER_SNAKE | `MAX_SIZE` |
| Enum type | PascalCase | `FileAccess` |
| Enum value | PascalCase | `FileAccess::Read` |

For detailed naming, type design, member design, extensibility, and usage guidelines, see [design-guidelines.md](references/design-guidelines.md).

## FP Quick Reference

| Imperative pattern | Functional replacement |
|-|-|
| `for` loop accumulating | `std::ranges::fold_left` + named accumulator struct |
| `for` loop filter + collect | `views::filter \| views::transform \| ranges::to<vector>()` |
| `bool found = false; for (...)` | `std::ranges::find_if` / `any_of` |
| `bool + out-param` return | `std::optional<T>` return |
| Deep `if/else` error chain | `expected.and_then(f).transform(g).or_else(h)` |
| Multiple fallback strategies | `Strategy1().or_else(Strategy2).or_else(Strategy3)` |
| Nested `for` loops | `views::cartesian_product` [C++23] |
| Manual stepping `i += N` | `views::stride(n)` [C++23] |
| Sliding window `[i..i+n)` | `views::slide(n)` [C++23] |
| `if/else` assigning a value | Ternary, IIFE `[&]{ ... }()`, or `value_or` |
| `if/else if` type dispatch | `std::variant` + `std::visit(overloaded{...})` |
| Large `switch` chain | `constexpr` lookup table or dispatch map |
| `std::function` parameter (no storage) | Template callable `template<class F>` |
| Stored callback needing ownership | `std::move_only_function<Sig>` [C++23] |
| 3+ structurally identical if/else blocks (different data) | Descriptor `struct` array + `std::ranges::for_each` |
| `int count = 0; for (...) if (...) ++count;` | `std::ranges::count_if(range, pred)` |
| `if (p->cb) p->cb(args);` in loop | `range \| std::views::filter(has_cb) \| std::ranges::for_each(invoke)` |
| 14+ identical function calls (different args) | `constexpr` parameter array + `std::ranges::for_each` |
| Non-owning callback (template impractical) | `std::function_ref<Sig>` [C++26] |

For the full SQL-to-C++ mapping, if-elimination guide, HOF patterns, and type-erase decision matrix, see [functional-overview.md](references/functional-overview.md).

For 27 detailed technique sections with code examples, see [functional-techniques.md](references/functional-techniques.md).

## Anti-Patterns

- **Using `assert` for public API validation**: `assert(index >= 0)` in operator[] is wrong — it disappears in Release builds. Throw `IndexOutOfRangeException` instead. Reserve `assert` for internal invariants that external callers can never trigger.
- **Swallowing exceptions silently**: Empty `catch(...){}` blocks hide bugs. Either handle the exception meaningfully, log it, or let it propagate.
- **Using exceptions for control flow**: Don't throw to signal expected conditions like "key not found" or "parse failed on user input". Provide `TryXxx` methods returning `bool` for these cases.
- **Missing TryXxx counterpart**: Every throwing Parse/Get/Find should have a non-throwing TryParse/TryGetValue/TryFind alternative.
- **Raw `for` loop for an expressible algorithm**: Check if `find_if`, `fold_left`, `transform`, `any_of`, or a views adaptor fits. Raw loop is the last resort.
- **`if/else` for value selection**: When both branches produce a value, use an expression (ternary, IIFE, `value_or`) to keep the variable `const`.
- **Premature `std::function`**: Heap-allocates for large captures, prevents inlining. Use templates for parameters, `std::move_only_function` [C++23] for stored ownership, `std::function_ref` [C++26] for non-owning. Reserve `std::function` for stored + copyable + nullable only.
- **Unconstrained templates**: `template<typename T>` produces cryptic errors. Constrain with concepts.
- **Hidden global state**: No `static` mutable caches without explicit scoping and lifetime management.
- **Over-abstracting**: Three similar lines are better than a premature abstraction. Extract only at 3+ call sites.
- **Returning views of temporaries**: Range views are lazy; ensure the source range outlives the view.
- **Deep inheritance hierarchies**: Prefer composition. Use `final` to prevent unwanted inheritance.
- **Setter-only properties**: Always provide a getter. Prefer read-only (getter-only) where possible.
- **Hungarian notation**: Do not use. Exception: `m_` prefix for private members is acceptable.
- **Bare `int` in interfaces**: `int`, `short`, `long`, `unsigned` in function parameters, return types, or member variables. Use `<cstdint>` fixed-width types (`int32_t`, `uint32_t`). `int mode` is a double anti-pattern — unspecified width AND semantic void. See MISRA C++ Rule 3-9-2, C++ Core Guidelines I.4.
- **Primitive obsession in parameters**: Multiple `int`, `float`, or `bool` parameters with no domain meaning. Replace with `enum class`, newtype wrappers, or parameter structs. See C++ Core Guidelines I.23, I.4.
- **Same-type parameter adjacency**: `void Foo(int32_t a, int32_t b)` invites transposition bugs. Use a struct with named fields or distinct strong types. See C++ Core Guidelines I.24.
- **Repetitive code blocks with minor variations**: When 3+ structurally identical blocks differ only in data values (indices, names, function pointers), extract a descriptor struct/array and iterate. Data-driven design eliminates duplication and makes additions a one-line array append. See C++ Core Guidelines ES.3 (Don't repeat yourself).
- **Manual counter in loop**: `int count = 0; for (...) { if (cond) ++count; }` — use `std::ranges::count_if(range, predicate)` instead. Manual counters increase cognitive load and are prone to off-by-one when the loop body evolves. See C++ Core Guidelines ES.1 (Prefer the standard library).
- **Hardcoded identity strings**: String literals that duplicate function/variable/enum names (e.g., `"OnSpellEffect"` alongside `BotHooks::OnSpellEffect`). Use preprocessor `#` stringification or `constexpr` derivation to maintain a single source of truth. Renaming the identifier without updating the string causes silent logging bugs.
- **AI-style comments**: Narrator voice, step-by-step commenting, formal transitions, buzzword stuffing, over-explained trivials. For detailed C++ comment guidelines and AI slop detection, invoke `/writing-cpp-comments`.

## Refactoring Workflow

When refactoring existing code to functional style:

1. **Identify pure logic.** Find loops, conditionals, and accumulations that don't perform I/O or mutation of external state.
2. **Extract named predicates.** Pull boolean conditions into `auto const pred = [](auto const& x) { ... };`.
3. **Replace loops with algorithms.** Map to the quick reference table above. For complex state, define a named accumulator struct.
4. **Introduce TryXxx pattern.** Replace `bool + out-param` with TryXxx methods returning `bool`. Use `std::optional<T>` for "no value" lookups. Throw exceptions for invalid input.
5. **Compose strategies.** If there are fallback paths, make each a function returning `std::optional<T>` and chain with `or_else`.
6. **Extract HOFs for duplication.** If two code paths differ only in a callback, template the shared logic.
7. **Verify behavior preservation.** Run existing tests. Functional refactors must not change observable behavior.

## Project Override Notice

**Project-level `.claude/rules/` files override these guidelines when conflicts exist.** For example, a project rule requiring `C` prefix for engine structs (e.g., `CUnit`, `CGameUI`) takes precedence over this skill's "DO NOT use C prefix" guideline. This is intentional — project conventions reflect domain-specific decisions that general guidelines cannot anticipate.

## References

For detailed guidance, consult these reference files (loaded on demand):

- **[Design Guidelines](references/design-guidelines.md)**: Framework Design Guidelines adapted for C++. Naming, type design, member design, extensibility, error handling, usage. (~1000 lines)
- **[Functional Overview](references/functional-overview.md)**: SQL-to-C++ mapping, if-elimination, HOF patterns, type-erase hierarchy, refactoring workflow, anti-patterns. (~120 lines)
- **[Functional Techniques](references/functional-techniques.md)**: 27 detailed sections with code examples — ranges, monadic chaining, pattern matching, concepts, constexpr, coroutines, concurrency, scope guards, and more. (~2345 lines)
- **[Paradigm Bridge](references/paradigm-bridge.md)**: Mixed OOP+FP patterns — RAII+FP core, Factory+monadic, Interface+strategy, Variant inside class. (~80 lines)

Code formatting: see [.editorconfig](.editorconfig) for project-wide formatting rules.

## Version Labeling

- No label = **C++20** baseline (universally supported)
- `[C++23]` = Requires C++23 compiler (`std::expected`, `views::zip`, `std::generator`, `std::move_only_function`)
- `[C++26]` = Proposed, not finalized. Always include "Today:" alternative (`match` → `variant + visit`)
