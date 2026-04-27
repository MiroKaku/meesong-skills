# Functional C++ Overview

Quick-reference tables and checklists for functional C++ patterns. For detailed code examples, see functional-techniques.md.

## Declarative Mindset

**Describe WHAT to compute, not HOW to iterate.** Every raw `for` loop is a missed opportunity for a named algorithm (Sean Parent's "No Raw Loops" rule). Think in data transformations, not control flow.

### SQL-to-C++ Mapping

| SQL clause | C++ equivalent |
|-|-|
| `SELECT` | `views::transform` |
| `WHERE` | `views::filter` |
| `GROUP BY` | `views::chunk_by` (sorted input) |
| `ORDER BY` | `std::ranges::sort` |
| `LIMIT` | `views::take` |
| `OFFSET` | `views::drop` |
| `DISTINCT` | `std::ranges::unique` (sorted) |
| `COUNT` | `std::ranges::count_if` / `fold_left` |
| `JOIN` (cross) | `views::cartesian_product` |
| `FLATTEN` | `views::join` |

### When Raw Loops Are Acceptable

| Condition | Reason |
|-|-|
| Hot inner loop needing SIMD | Ranges can inhibit auto-vectorization |
| Multithreaded code using `filter_view` | `filter_view` caches `begin()` — not thread-safe |
| Pipeline exceeds 5 stages | Benchmark first; deep composition can regress |
| No standard algorithm fits | A clear loop beats a forced abstraction |

## Eliminating If-Statements

**Every `if` is a fork in reasoning. Minimize forks by expressing decisions as data.** Classify each `if` and apply the matching declarative pattern:

| If-statement pattern | Declarative replacement |
|-|-|
| Select a value from two branches | Expression: ternary, IIFE, `value_or` |
| Dispatch on type or state | `std::variant` + `std::visit` (exhaustive) |
| Large `switch` / `if-else if` chain | Lookup table or data-driven dispatch |
| Nested boolean conditions | Predicate combinators: `all_of(p1, p2, p3)` |
| Branch interleaved with side effects | Pure decision function + imperative shell |
| Check-then-act on optional value | Monadic `and_then` / `transform` / `or_else` |

## Core Principles

1. **Pure functions first.** Isolate side effects at boundaries; keep analysis, transforms, and validation pure.
2. **Immutability by default.** Use `const`, `constexpr`, value objects. Produce new values instead of mutating shared state.
3. **Ranges over raw loops.** Replace `for`/`while` with `std::views::filter`, `transform`, `fold_left`, `chunk_by`, `enumerate`, `zip`.
4. **Higher-order functions.** Accept callables via the preference hierarchy: **templates** (zero-cost default) > `std::function_ref` (C++26, non-owning) > `std::move_only_function` (C++23, owning) > `std::function` (stored + copyable + nullable only). See `references/techniques.md` §22 for the full decision matrix.
5. **Monadic error handling.** Chain `std::optional` / `std::expected` with `and_then`, `or_else`, `transform` instead of nested `if` checks.
6. **Named predicates and strategies.** Extract boolean expressions and fallback logic into named lambdas or functions.
7. **Concepts over unconstrained templates.** Use `template<std::ranges::range R>` instead of raw `typename`. Custom concepts document intent and produce clear errors.
8. **Maximize `constexpr`.** Push computation to compile time; use `constexpr` lambdas and algorithms. Validate invariants with `static_assert`.
9. **Value semantics over pointer indirection.** Prefer value passing, `std::span`, `std::unique_ptr`; avoid raw pointer iteration.
10. **No shared mutable state in concurrency.** Use execution policies (`std::execution::par`) with ranges; avoid shared mutation.

## Higher-Order Function Patterns

### Template callable (preferred)

```cpp
template<class DecodeOp>
auto ProcessEntries(std::span<const Entry> entries, DecodeOp&& decode) -> Result {
    return std::ranges::fold_left(entries, Result{}, [&](Result acc, const Entry& e) {
        return acc.merge(std::forward<DecodeOp>(decode)(e));
    });
}
```

### Retry combinator

```cpp
template<class Action, class Cleanup>
auto RetryN(int maxAttempts, Action&& action, Cleanup&& cleanup) -> decltype(action()) {
    for (int i = 0; i < maxAttempts; ++i) {
        if (auto result = action()) return result;
        cleanup();
    }
    return std::nullopt;
}
```

### Resource protection combinator

```cpp
template<class Action>
auto WithCodeProtection(void* base, size_t size, Action&& action) -> decltype(action()) {
    auto guard = MakeProtectionGuard(base, size, PAGE_READWRITE);
    auto result = std::forward<Action>(action)();
    // guard restores original protection on destruction
    return result;
}
```

### When to type-erase (use `std::function` family)

Templates are the default for callable parameters, but type erasure is needed when:

- **Stored callbacks**: The callable outlives the call site (e.g., in a struct, container, or registry). Use `std::move_only_function` (C++23); use `std::function` only if copyable + nullable is required.
- **Non-template context**: The function cannot be a template (virtual method, separate compilation in `.cpp`, type-erased API). Use `std::function_ref` (C++26) for non-owning parameters.
- **ABI boundary**: The callable crosses a shared library boundary where template instantiation is impractical. Use `std::function`.

See `references/techniques.md` §22 for the full callable hierarchy, decision matrix, and performance characteristics.

## Writing New Functional Code

When writing new code from scratch:

- Start with the **type signature**: define input types, return type (`std::optional`, `std::expected`, or value), and side-effect boundary.
- For parameter struct design and the Type-First workflow, see [design-guidelines.md](references/design-guidelines.md) §Parameter Design and §Type System Design.
- Use **`const auto`** for all local bindings that don't need mutation.
- Prefer **immediately-invoked lambdas** for complex initialization: `auto const result = [&] { ... }();`.
- For fold operations with more than one accumulated value, define a **named struct** (e.g., `struct Accum { int count; bool found; };`).
- Prefer **`std::bind_front`** over a capturing lambda for simple "fix first N args" partial application.
- Use **`std::variant` + `std::visit`** (with `overloaded` helper) for exhaustive pattern matching.

## Refactoring Workflow

When refactoring existing code to functional style:

1. **Identify pure logic.** Find loops, conditionals, and accumulations that don't perform I/O or mutation of external state.
2. **Extract named predicates.** Pull boolean conditions into `auto const pred = [](auto const& x) { ... };`.
3. **Replace loops with algorithms.** Map to the quick reference table above. For complex state, define a named accumulator struct.
4. **Introduce `std::optional`/`std::expected`.** Replace `bool + out-param` with value-or-nothing returns. Chain with monadic operations.
5. **Compose strategies.** If there are fallback paths, make each a function returning `std::optional<T>` and chain with `or_else`.
6. **Extract HOFs for duplication.** If two code paths differ only in a callback (e.g., different backends), template the shared logic.
7. **Verify behavior preservation.** Run existing tests. Functional refactors must not change observable behavior.

## Anti-Patterns to Avoid

- **Raw `for` loop for an expressible algorithm**: Before writing any `for`, ask: "Is there a standard algorithm or range adaptor for this?" If `find_if`, `fold_left`, `transform`, `any_of`, or a views adaptor fits, use it. A raw loop is the last resort, not the default.
- **`if/else` for value selection**: When both branches simply produce a value, use an expression (ternary, IIFE, `value_or`) to keep the variable `const`. Mutable result variables assigned inside `if/else` blocks break immutability and make reasoning harder.
- **Premature `std::function`**: `std::function` heap-allocates for large captures (>~32 bytes on MSVC), requires the callable to be copyable, and uses virtual dispatch that prevents inlining. Never call an empty `std::function` — it throws `std::bad_function_call`. Use templates for parameters, `std::move_only_function` (C++23) when you need ownership of move-only captures, and `std::function_ref` (C++26) for non-owning non-template parameters. Reserve `std::function` for stored + copyable + nullable callbacks (see §22 in `references/techniques.md`).
- **Clever pipelines in hot loops**: Ranges are for clarity in non-hot paths. In performance-critical emit/patch loops, prefer direct iteration if it aids debuggability.
- **Returning views of temporaries**: Range views are lazy; ensure the source range outlives the view.
- **Hidden global state**: No `static` mutable caches without explicit scoping and lifetime management.
- **Over-abstracting**: Three similar lines are better than a premature abstraction. Extract only when there are 3+ call sites or the pattern genuinely differs by a callable.
- **Unconstrained templates**: `template<typename T>` produces cryptic errors on misuse. Constrain with concepts (`template<std::ranges::range R>`) to get clear diagnostics and self-documenting interfaces.
- **Raw pointer iteration**: `static_cast` and pointer arithmetic to iterate buffers obscures intent. Use `std::span` to get bounds-safe, ranges-compatible iteration.

## Project-Local References

When working in a project that contains `docs/references/functional_cpp23.md`, consult it for project-specific idioms, proven patterns, and gold-standard exemplars. That document takes precedence over this skill for project-specific decisions.
