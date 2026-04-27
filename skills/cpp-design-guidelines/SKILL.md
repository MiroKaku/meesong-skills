---
name: cpp-design-guidelines
description: >-
  C++ multi-paradigm expert for C++20/23/26: OOP design, functional
  programming (ranges, monadic chaining, HOFs), no-throw error handling
  (std::expected/optional), naming conventions (Framework Design Guidelines),
  type/member/parameter design, and paradigm selection.
  Use this skill whenever writing, reviewing, refactoring, or designing
  C++ code where naming, style, type design, or API conventions matter
  — including naming conventions (PascalCase classes/methods, camelCase
  locals/params, UPPER_SNAKE constants, trailing underscore private members),
  type design (class vs struct, abstract classes, interfaces with I prefix,
  enum class), member design (constructors, explicit, initializer lists,
  operator overloading, getters/setters, Is/Has/Can bool naming),
  extensibility patterns (NVI, virtual, final, composition over inheritance),
  error handling (std::expected, std::optional, no-throw policy, boundary
  try/catch), functional patterns (ranges pipelines, fold_left, monadic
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
8. **No-Throw Error Handling.** User code MUST NOT `throw`. Use `std::expected<T, E>` [C++23] or `std::optional<T>` for error reporting. `try/catch` is permitted ONLY at system boundaries to catch third-party/standard-library exceptions, and MUST immediately convert to `expected`/`optional`. See Error Handling Strategy below.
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

| Question | Answer | Use |
|-|-|-|
| Can this operation fail? | No | Return value directly |
| Failure = "no value" (lookup miss, parse nothing) | Yes | `std::optional<T>` |
| Failure needs error detail | Yes | `std::expected<T, Error>` [C++23] |
| Simple success/fail, no payload | Yes | `bool` return |

### No-throw policy

```
User code:
  ❌ throw / throw; (rethrow) — FORBIDDEN
  ❌ #include <stdexcept> for throwing — FORBIDDEN
  ❌ Custom exception classes — FORBIDDEN
  ✅ std::expected<T, Error> — primary error path
  ✅ std::optional<T> — absence without error detail
  ✅ bool — simple success/fail

System boundary (catching third-party exceptions):
  ✅ try/catch wrapping std::filesystem, JSON parsers, third-party APIs
  ✅ Catch block MUST return expected/optional, NEVER rethrow
  ❌ Letting exceptions propagate beyond boundary function
```

### Factory function pattern

When construction may fail, use a private constructor with a public static factory:

```cpp
class Connection {
    Connection(Socket s) : socket_(std::move(s)) {}  // private: pre-validated
public:
    static auto Create(Address addr) -> std::expected<Connection, Error> {
        try {
            auto socket = Socket::Connect(addr);           // may throw (third-party)
            return Connection{std::move(socket)};
        } catch (const std::exception& e) {
            return std::unexpected(Error::System{e.what()}); // boundary conversion
        }
    }
};
```

### Error type design

Define domain-specific lightweight error types — NOT exception hierarchies:

```cpp
enum class ParseError { InvalidFormat, UnexpectedEof, EncodingError };

struct SystemError {
    int code;
    std::string message;
};

using Error = std::variant<ParseError, SystemError>;
```

### Monadic chaining

Prefer chaining over nested if-checks:

```cpp
auto result = Parse(input)
    .and_then(Validate)       // short-circuits on error
    .transform(Normalize)
    .or_else(HandleRecoverable);
```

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

- **throw from user code**: NEVER. Return `std::expected` or `std::optional`. If you must handle third-party exceptions, catch at the boundary and convert immediately.
- **try/catch beyond system boundary**: try/catch is ONLY for wrapping std::filesystem, JSON parsers, third-party libraries. Never use try/catch as flow control within your own logic.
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
4. **Introduce `std::optional`/`std::expected`.** Replace `bool + out-param` with value-or-nothing returns. Chain with monadic operations.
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
