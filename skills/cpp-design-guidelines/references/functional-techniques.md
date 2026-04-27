# Functional C++ Techniques Reference

Detailed patterns and code examples for functional-style C++23/26 programming.

## 1. Ranges Pipelines

### Filter + Transform + Materialize

```cpp
// Replace: manual loop collecting transformed elements
auto activeNames = entries
    | std::views::filter([](auto const& e) { return e.isActive; })
    | std::views::transform([](auto const& e) { return e.name; })
    | std::ranges::to<std::vector>();
```

### fold_left with Named Accumulator

Use a named struct when the fold accumulates more than a single value:

```cpp
struct ScanResult {
    int validCount = 0;
    bool hasError = false;
    std::optional<Address> firstMatch = std::nullopt;
};

auto const result = std::ranges::fold_left(
    entries, ScanResult{},
    [](ScanResult acc, Entry const& e) -> ScanResult {
        if (!e.isValid) return {acc.validCount, true, acc.firstMatch};
        return {
            acc.validCount + 1,
            acc.hasError,
            acc.firstMatch.or_else([&] { return std::optional{e.address}; })
        };
    }
);
```

### chunk_by for Run-Length Grouping

```cpp
// Group consecutive entries by target, then merge flags within each group
auto merged = sortedEdges
    | std::views::chunk_by([](auto const& a, auto const& b) {
        return a.target == b.target;
    })
    | std::views::transform([](auto chunk) {
        return std::ranges::fold_left(chunk, Edge{}, [](Edge acc, Edge const& e) {
            return Edge{e.target, acc.flags | e.flags};
        });
    })
    | std::ranges::to<std::vector>();
```

### enumerate for Index + Element

```cpp
for (auto const [i, entry] : entries | std::views::enumerate) {
    mask[i] = IsReachable(entry);
}
```

### zip for Parallel Iteration

```cpp
for (auto const [mask, entry] : std::views::zip(reachableMask, analyzerEntries)) {
    if (mask) Process(entry);
}
```

### zip_transform for Paired Computation

```cpp
auto deltas = std::views::zip_transform(
    [](auto a, auto b) { return b.offset - a.offset; },
    entries, entries | std::views::drop(1)
);
```

### adjacent / pairwise for Look-Ahead

```cpp
// Check for consecutive matching patterns
auto hasPair = std::ranges::any_of(
    entries | std::views::pairwise,
    [](auto pair) { auto [a, b] = pair; return a.type == b.type; }
);
```

### cartesian_product for Nested Iteration

Replace nested `for` loops over independent ranges with a flat declarative pipeline:

```cpp
// Before: nested for loops
for (auto const& row : rows) {
    for (auto const& col : cols) {
        Process(row, col);
    }
}

// After: declarative Cartesian product (C++23)
for (auto const [row, col] : std::views::cartesian_product(rows, cols)) {
    Process(row, col);
}

// With filtering — only process matching pairs
auto bindings = std::views::cartesian_product(sources, targets)
    | std::views::filter([](auto pair) {
        auto [s, t] = pair;
        return s.type == t.type;
    })
    | std::views::transform([](auto pair) {
        auto [s, t] = pair;
        return MakeBinding(s, t);
    })
    | std::ranges::to<std::vector>();
```

### stride for Step Iteration

Replace `i += N` index loops:

```cpp
// Before: manual stepping
for (size_t i = 0; i < entries.size(); i += 4) {
    ProcessQuad(entries[i]);
}

// After: declarative stride (C++23)
for (auto const& entry : entries | std::views::stride(4)) {
    ProcessQuad(entry);
}

// Combine with enumerate for index + element at stride
for (auto [i, entry] : entries | std::views::stride(4) | std::views::enumerate) {
    result[i] = Analyze(entry);
}
```

### slide for Sliding Windows

Replace manual `[i..i+n)` window loops:

```cpp
// Before: manual sliding window
for (size_t i = 0; i + 2 < bytes.size(); ++i) {
    auto window = std::span{bytes.data() + i, 3};
    if (IsPattern(window)) return i;
}

// After: declarative sliding window (C++23)
auto match = std::ranges::find_if(
    bytes | std::views::slide(3),
    [](auto window) { return IsPattern(window); }
);

// Moving average via slide + fold
auto movingAvgs = values
    | std::views::slide(windowSize)
    | std::views::transform([&](auto window) {
        return std::ranges::fold_left(window, 0.0, std::plus{})
             / static_cast<double>(windowSize);
    })
    | std::ranges::to<std::vector>();
```

### split / join / join_with for Split-Rejoin Patterns

Replace manual delimiter-based loops:

```cpp
// split: break a range into subranges at a delimiter
auto tokens = input | std::views::split(',');
for (auto token : tokens) {
    auto sv = std::string_view{token.begin(), token.end()};
    HandleToken(sv);
}

// join: flatten a range of ranges into a single range
auto flat = nestedRanges | std::views::join;

// join_with: flatten with a separator between subranges
auto csv = fields
    | std::views::join_with(',')
    | std::ranges::to<std::string>();
```

### as_rvalue + ranges::to for Move Semantics

Move elements out of a source range instead of copying:

```cpp
// Before: manual move loop
std::vector<HeavyObject> dest;
dest.reserve(source.size());
for (auto& obj : source) {
    dest.push_back(std::move(obj));
}

// After: declarative move (C++23)
auto dest = source
    | std::views::as_rvalue
    | std::ranges::to<std::vector>();
```

### iota / repeat for Sequence Generation

Replace manual counter and fill loops:

```cpp
// Generate an index sequence [0, N)
auto indices = std::views::iota(0u, entries.size());

// N copies of a value
auto padding = std::views::repeat(uint8_t{0x90}, paddingSize)
    | std::ranges::to<std::vector>();

// Infinite sequence with take — first 10 powers of 2
auto powers = std::views::iota(0)
    | std::views::transform([](int n) { return 1 << n; })
    | std::views::take(10)
    | std::ranges::to<std::vector>();
```

### Complex Multi-Stage Pipeline

Combining multiple adaptors to replace 20+ lines of imperative code:

```cpp
// Find unique indirect-jump targets, sorted, limited to first 64
// Annotated with SQL equivalents:
auto targets = instructions
    | std::views::filter(isIndirectJump)          // WHERE
    | std::views::transform(extractTarget)         // SELECT
    | std::ranges::to<std::vector>()               // materialize for sort
    ;
std::ranges::sort(targets);                        // ORDER BY
auto [eraseFrom, _] = std::ranges::unique(targets);
targets.erase(eraseFrom, targets.end());           // DISTINCT
auto topTargets = targets
    | std::views::take(64);                        // LIMIT
```

When a pipeline exceeds 5 stages, break into named intermediates for readability and benchmarkability.

## 2. Higher-Order Functions

### Template Callable (Preferred Form)

Accept any callable (lambda, function object, function pointer) via template:

```cpp
template<class F>
auto ApplyToValid(std::span<const Item> items, F&& fn) -> std::vector<decltype(fn(items[0]))> {
    return items
        | std::views::filter([](auto const& x) { return x.isValid(); })
        | std::views::transform(std::forward<F>(fn))
        | std::ranges::to<std::vector>();
}
```

### Backend Abstraction via Callable

Eliminate code duplication across backends by parameterizing the differing operation:

```cpp
template<class DecodeInstr>
auto ExtractMetadataCore(
    const uint8_t* bytes,
    size_t length,
    DecodeInstr&& decode
) -> Metadata {
    Metadata result{};
    size_t offset = 0;
    while (offset < length) {
        auto instr = decode(bytes + offset, length - offset);
        if (!instr) break;
        result.update(*instr);
        offset += instr->length;
    }
    return result;
}

// Backend A
auto metaA = ExtractMetadataCore(bytes, len, ZydisDecoder{});
// Backend B
auto metaB = ExtractMetadataCore(bytes, len, BddisasmDecoder{});
```

### Partial Application with bind_front

```cpp
// Fix the first argument for a two-argument function
auto isInRegion = std::bind_front(AddressInRange, regionBase);
// Equivalent to: [regionBase](auto addr) { return AddressInRange(regionBase, addr); }

auto it = std::ranges::find_if(addresses, isInRegion);
```

### Composition via Chaining

```cpp
// Compose validation + transformation
auto process = [&](RawEntry const& raw) -> std::expected<ProcessedEntry, Error> {
    return Validate(raw)
        .and_then(Normalize)
        .transform(Classify);
};
```

## 3. Monadic Error Handling

### std::optional Chaining

```cpp
// Replace nested if-checks with monadic operations
auto result = FindEntry(table, key)
    .transform([](auto const& entry) { return entry.value; })
    .and_then([&](auto val) -> std::optional<Decoded> {
        return val > 0 ? std::optional{Decode(val)} : std::nullopt;
    });
```

### std::expected Pipeline

```cpp
auto pipeline(Input const& input) -> std::expected<Output, Error> {
    return Parse(input)
        .and_then(Validate)
        .transform(Normalize)
        .transform_error([](Error e) {
            return Error{e.code, std::format("pipeline failed: {}", e.message)};
        });
}
```

### or_else Strategy Chain

Compose fallback strategies that each return `std::optional<T>`:

```cpp
auto InferCount(Context const& ctx) -> std::optional<InferResult> {
    return StrategyFromBounds(ctx)
        .or_else([&] { return StrategyFromHeuristic(ctx); })
        .or_else([&] { return StrategyFromDefault(ctx); });
}
```

Each strategy is a named function with a clear purpose. The chain short-circuits on the first success.

### transform_error for Context Enrichment

```cpp
auto LoadConfig(Path const& path) -> std::expected<Config, Error> {
    return ReadFile(path)
        .transform_error([&](auto e) {
            return Error{e.code, std::format("loading {}: {}", path, e.what)};
        })
        .and_then(ParseConfig);
}
```

### expected<void>::and_then() Callable Signature

`std::expected<void, E>::and_then()` invokes the callable with **no arguments** — not with `void` or `auto`:

```cpp
// WRONG: MSVC error C2672 — callable receives no value from expected<void>
auto result = voidExpected.and_then([&](auto) { return NextStep(); });

// CORRECT: no-arg callable
auto result = voidExpected.and_then([&]() { return NextStep(); });

// Same applies to transform() on expected<void>
auto result = voidExpected.transform([&]() { return ComputeValue(); });
```

This differs from `expected<T, E>::and_then()` which passes `T` to the callable. Always check whether the expected holds a value type or `void`.

### Error Accumulation vs Short-Circuit

Monadic chains short-circuit on first error by default. To collect all errors instead:

```cpp
// Short-circuit: stops at first failure
auto result = Step1(input).and_then(Step2).and_then(Step3);

// Collect all errors: materialize results, filter failures
auto results = inputs
    | std::views::transform([](auto const& x) { return Validate(x); })
    | std::ranges::to<std::vector>();

auto errors = results
    | std::views::filter([](auto const& r) { return !r.has_value(); })
    | std::views::transform([](auto const& r) { return r.error(); })
    | std::ranges::to<std::vector>();
```

### When Monadic Chains Become Unreadable

If a monadic chain exceeds 4 stages, break into named intermediate variables:

```cpp
// Too deep — hard to debug, hard to read
auto result = Parse(input)
    .and_then(Validate)
    .transform(Normalize)
    .and_then(Classify)
    .transform(Serialize)
    .or_else(HandleError);

// Better — named intermediates at natural boundaries
auto parsed = Parse(input).and_then(Validate);
auto classified = parsed.transform(Normalize).and_then(Classify);
auto result = classified.transform(Serialize).or_else(HandleError);
```

Same principle as §17's deep pipeline aliasing guidance: break at semantic boundaries, not arbitrary points.

## 4. Named Predicates and Strategies

### Extract Boolean Expressions

```cpp
// Before: inline boolean soup
if (instr.opcode == 0xFF && instr.modrm.reg == 4 && instr.length == 6) { ... }

// After: named predicate
auto const isIndirectJmpMemDisp32 = [](Instruction const& i) {
    return i.opcode == 0xFF && i.modrm.reg == 4 && i.length == 6;
};
if (isIndirectJmpMemDisp32(instr)) { ... }
```

### Strategy Functions

```cpp
// Each strategy is independently testable
auto StrategyFromBounds(Context const& ctx) -> std::optional<Result> {
    if (ctx.hasBoundsInfo())
        return Result{ctx.bounds().count};
    return std::nullopt;
}

auto StrategyFromHeuristic(Context const& ctx) -> std::optional<Result> {
    auto candidate = AnalyzePattern(ctx.bytes());
    return candidate.isPlausible() ? std::optional{candidate.result()} : std::nullopt;
}
```

## 5. Immutability Patterns

### Value Objects

```cpp
struct RegionDesc {
    Address base;
    Size length;
    Flags flags;

    // Derive new values instead of mutating
    [[nodiscard]] auto withFlags(Flags f) const -> RegionDesc {
        return {base, length, f};
    }
};
```

### Named Accumulator for Folds

Replace multiple mutable variables with a single immutable struct updated in each step:

```cpp
// Before: 6 mutable variables
bool found = false;
bool inconsistent = false;
int candidate = 0;
// ... mutated in a loop

// After: named accumulator
struct Evidence {
    bool found = false;
    bool inconsistent = false;
    int candidate = 0;
};

auto const evidence = std::ranges::fold_left(
    entries, Evidence{},
    [](Evidence ev, auto const& entry) -> Evidence {
        if (!entry.relevant) return ev;
        if (ev.found && ev.candidate != entry.value)
            return {true, true, ev.candidate};
        return {true, false, entry.value};
    }
);
```

### Immediately-Invoked Lambda for Complex Init

```cpp
auto const config = [&] {
    Config c{};
    c.mode = DetermineMode(input);
    c.threshold = ComputeThreshold(input, c.mode);
    c.flags = BuildFlags(c.mode, options);
    return c;
}();
// config is const from this point
```

## 6. HOF Combinators

### RetryN

```cpp
template<class Action, class Cleanup>
auto RetryN(int maxAttempts, Action&& action, Cleanup&& cleanup)
    -> decltype(action())
{
    for (int i = 0; i < maxAttempts; ++i) {
        if (auto result = action()) return result;
        cleanup();
    }
    return std::nullopt;
}

// Usage
auto buffer = RetryN(3,
    [&] { return TryAllocate(size); },
    [&] { CompactHeap(); }
);
```

### WithProtection (Resource Guard + Action)

See also §25 for `scope_guard` / `dismissible_scope_guard` when the cleanup is fire-and-forget rather than a protect-action-restore round-trip.

```cpp
template<class Action>
auto WithCodeProtection(void* base, size_t size, Action&& action) -> decltype(action()) {
    DWORD oldProtect{};
    VirtualProtect(base, size, PAGE_READWRITE, &oldProtect);
    auto result = std::forward<Action>(action)();
    VirtualProtect(base, size, oldProtect, &oldProtect);
    return result;
}
```

### Fixed-Point Iteration

Extract the loop body as a pure function; the outer loop checks convergence:

```cpp
template<class StepFn>
auto FixedPoint(auto initial, StepFn&& step) -> std::expected<decltype(initial), Error> {
    auto current = initial;
    for (;;) {
        auto next = step(current);
        if (!next) return std::unexpected(next.error());
        if (*next == current) return current;  // converged
        current = *next;
    }
}
```

## 7. Pattern Matching with std::variant

**Note:** C++26 proposal P2688 will replace `std::visit(overloaded{...})` with native `match` expressions offering direct destructuring and compiler-checked exhaustiveness. See §26. Use `std::visit` today.

### overloaded Helper

```cpp
template<class... Ts> struct overloaded : Ts... { using Ts::operator()...; };

using ErrorDetail = std::variant<ParseError, ValidationError, IoError>;

auto message = std::visit(overloaded{
    [](ParseError const& e)      { return std::format("parse: {}", e.what); },
    [](ValidationError const& e) { return std::format("validation: {}", e.field); },
    [](IoError const& e)         { return std::format("io: {}", e.path); },
}, detail);
```

### Variant-Based State Machines

```cpp
using State = std::variant<Idle, Scanning, Complete, Failed>;

auto advance(State const& state, Event const& event) -> State {
    return std::visit(overloaded{
        [&](Idle) -> State {
            if (auto* start = std::get_if<StartEvent>(&event))
                return Scanning{start->offset};
            return state;
        },
        [&](Scanning const& s) -> State {
            if (auto* data = std::get_if<DataEvent>(&event))
                return s.offset >= s.limit ? Complete{s.result} : Scanning{s.offset + data->size};
            return Failed{"unexpected event during scan"};
        },
        [](Complete const& c) -> State { return c; },
        [](Failed const& f) -> State { return f; },
    }, state);
}
```

## 8. Parameter Structs (Replacing Primitive Soup)

### Before: Too Many Primitives

```cpp
bool CheckRegion(
    const uint8_t* base, size_t size,
    uint32_t startOffset, uint32_t endOffset,
    bool allowOverlap, bool checkAlignment,
    uint32_t alignment
) { ... }
```

### After: Named Struct + Factory

```cpp
struct RegionCheckParams {
    std::span<const uint8_t> region;
    uint32_t startOffset;
    uint32_t endOffset;
    bool allowOverlap = false;
    bool checkAlignment = false;
    uint32_t alignment = 1;
};

auto CheckRegion(RegionCheckParams const& params) -> bool { ... }

// Factory bridges legacy call sites
auto BuildRegionCheckParams(const uint8_t* base, size_t size, ...) -> RegionCheckParams;
```

### Strong Typing Transformation

Replace multiple primitives with `enum class` + named struct:

```cpp
// Before: 4 primitives — boolean blindness, no domain meaning
void SetState(bool enable, uint32_t refreshRate, uint32_t limit, bool isVSync);
// Caller: SetState(true, 144, 60, false);  — what does each value mean?

// After: strong types + parameter struct
enum class VSyncMode : uint8_t { Off, On };

struct FpsLimitState {
    bool enabled         = false;
    uint32_t refreshRate = 60;
    uint32_t targetFps   = 0;
    VSyncMode vsync      = VSyncMode::Off;
};

void SetState(const FpsLimitState& state);
// Caller: SetState({.enabled = true, .refreshRate = 144, .targetFps = 60});
```

### Designated Initializers at Call Sites

C++20 designated initializers make struct parameters as readable as named arguments:

```cpp
enum class UnitFilter : uint8_t { All, Enemy, EnemyHero, Friendly };
enum class SortMode : uint8_t { Nearest, LowestHp, HighestLevel };

struct FindParams {
    float radius       = 0.f;
    UnitFilter filter  = UnitFilter::All;
    SortMode sort      = SortMode::Nearest;
    float minHpPercent = 0.f;
    int32_t maxCount   = 0;
};

// Call site — every field is named, optional fields use defaults
auto enemies = FindUnits(heroX, heroY, {
    .radius = 800.f,
    .filter = UnitFilter::Enemy,
    .sort = SortMode::LowestHp,
    .maxCount = 5
});
```

### Newtype Wrappers (Phantom Types)

Zero-overhead disambiguation for same-type parameters:

```cpp
// Before: two floats, easy to swap
void SetPosition(float x, float y);        // pixels or percent?

// After: compile-time distinct types, zero runtime cost
struct Pixels { float value; };
struct Percent { float value; };

void SetSize(Pixels width, Pixels height);   // Cannot pass Percent
void SetOpacity(Percent alpha);              // Cannot pass Pixels

// Generic phantom type pattern:
template<typename Tag>
struct StrongFloat {
    float value;
    constexpr explicit StrongFloat(float v) : value(v) {}
};

struct ScreenTag {};
struct WorldTag {};
using ScreenCoord = StrongFloat<ScreenTag>;
using WorldCoord = StrongFloat<WorldTag>;
```

### Factory Bridge for Legacy Compatibility

When introducing parameter structs to existing code, a factory function bridges old call sites:

```cpp
struct RegionCheckParams {
    std::span<const uint8_t> region;
    uint32_t startOffset;
    uint32_t endOffset;
    bool allowOverlap    = false;
    bool checkAlignment  = false;
    uint32_t alignment   = 1;
};

// New API — struct parameter
auto CheckRegion(const RegionCheckParams& params) -> bool {
    if (params.startOffset >= params.endOffset) return false;
    if (params.checkAlignment && (params.startOffset % params.alignment != 0)) return false;
    // ... core logic using params.region, params.allowOverlap, etc.
    return true;
}

// Factory bridges legacy call sites without changing them
auto BuildRegionCheckParams(
    const uint8_t* base, size_t size,
    uint32_t startOffset, uint32_t endOffset,
    bool allowOverlap = false, bool checkAlignment = false,
    uint32_t alignment = 1
) -> RegionCheckParams {
    return {
        .region = {base, size},
        .startOffset = startOffset,
        .endOffset = endOffset,
        .allowOverlap = allowOverlap,
        .checkAlignment = checkAlignment,
        .alignment = alignment,
    };
}
```

## 9. Concepts & Type Constraints

### Constrained Template Syntax

Replace unconstrained `typename` with concepts for self-documenting interfaces and clear error messages:

```cpp
// Before: unconstrained — cryptic errors on misuse
template<typename Range, typename Pred>
auto CountMatches(Range&& range, Pred&& pred) -> size_t;

// After: concept-constrained — intent is explicit
template<std::ranges::input_range R, std::predicate<std::ranges::range_value_t<R>> P>
auto CountMatches(R&& range, P&& pred) -> size_t {
    return std::ranges::count_if(std::forward<R>(range), std::forward<P>(pred));
}
```

### Custom Concepts

Define domain-specific concepts to encode requirements:

```cpp
template<class T>
concept Decoder = requires(T decoder, const uint8_t* ptr, size_t len) {
    { decoder(ptr, len) } -> std::convertible_to<std::optional<Instruction>>;
};

template<Decoder D>
auto ExtractMetadata(std::span<const uint8_t> bytes, D&& decode) -> Metadata;
```

### Concept + Ranges Integration

Constrain HOFs that accept ranges:

```cpp
template<std::ranges::forward_range R, class Proj = std::identity>
    requires std::sortable<std::ranges::iterator_t<R>, std::ranges::less, Proj>
auto SortAndDedup(R&& range, Proj proj = {}) {
    std::ranges::sort(range, {}, proj);
    auto [first, last] = std::ranges::unique(range, {}, proj);
    return std::ranges::subrange(std::ranges::begin(range), first);
}
```

## 10. Compile-Time Computation

### constexpr Functions

Move computation to compile time for zero-runtime-cost lookup tables:

```cpp
constexpr auto BuildOpcodeTable() -> std::array<OpcodeInfo, 256> {
    std::array<OpcodeInfo, 256> table{};
    for (int i = 0; i < 256; ++i) {
        table[i] = ClassifyOpcode(static_cast<uint8_t>(i));
    }
    return table;
}

constexpr auto kOpcodeTable = BuildOpcodeTable();
```

### constexpr Lambdas (C++23)

```cpp
constexpr auto square = [](auto x) { return x * x; };
static_assert(square(5) == 25);

// constexpr with algorithms
constexpr auto allPositive = [](auto const& arr) {
    return std::ranges::all_of(arr, [](auto x) { return x > 0; });
};
```

### static_assert for Contracts

```cpp
template<size_t N>
struct FixedBuffer {
    static_assert(N > 0 && N <= 4096, "Buffer size must be in [1, 4096]");
    std::array<uint8_t, N> data{};
};
```

### consteval for Mandatory Compile-Time Evaluation

```cpp
consteval auto MakeTag(char a, char b, char c, char d) -> uint32_t {
    return (static_cast<uint32_t>(a)) |
           (static_cast<uint32_t>(b) << 8) |
           (static_cast<uint32_t>(c) << 16) |
           (static_cast<uint32_t>(d) << 24);
}

constexpr auto kPESignature = MakeTag('P', 'E', '\0', '\0');
```

## 11. Recursion & Fold Expressions

### Tail Recursion Pattern

When `fold_left` doesn't fit (e.g., early termination with complex state), use tail recursion:

```cpp
auto SearchTree(Node const* node, Key key) -> std::optional<Value> {
    if (!node) return std::nullopt;
    if (key == node->key) return node->value;
    return SearchTree(key < node->key ? node->left : node->right, key);
}
```

### Parameter Pack Fold Expressions

Variadic templates with fold expressions for compile-time aggregation:

```cpp
// Combine multiple flags at compile time
template<class... Flags>
constexpr auto CombineFlags(Flags... flags) -> uint32_t {
    return (static_cast<uint32_t>(flags) | ...);
}

// Check if a value matches any of the given options
template<class T, class... Options>
constexpr auto IsOneOf(T const& value, Options const&... options) -> bool {
    return ((value == options) || ...);
}

auto isControlFlow = IsOneOf(opcode, 0xE8, 0xE9, 0xEB, 0xFF);
```

### Recursive Variant Visitor

Process recursive data structures with `std::visit`:

```cpp
struct Literal { int value; };
struct BinOp;
using Expr = std::variant<Literal, std::unique_ptr<BinOp>>;

struct BinOp { char op; Expr left; Expr right; };

auto Evaluate(Expr const& expr) -> int {
    return std::visit(overloaded{
        [](Literal const& lit) { return lit.value; },
        [](std::unique_ptr<BinOp> const& op) -> int {
            auto l = Evaluate(op->left), r = Evaluate(op->right);
            return op->op == '+' ? l + r : l * r;
        },
    }, expr);
}
```

## 12. Lazy Evaluation & Coroutines

### std::generator for Lazy Sequences (C++23)

Generate values on-demand without materializing the full collection:

```cpp
auto InstructionStream(const uint8_t* base, size_t length)
    -> std::generator<Instruction>
{
    size_t offset = 0;
    while (offset < length) {
        auto instr = Decode(base + offset, length - offset);
        if (!instr) break;
        co_yield *instr;
        offset += instr->length;
    }
}

// Compose with views — lazy all the way down
auto callTargets = InstructionStream(code, size)
    | std::views::filter([](auto const& i) { return i.isCall(); })
    | std::views::transform([](auto const& i) { return i.target(); });
```

### Paginated / Chunked Generator

```cpp
auto ReadChunks(std::ifstream& file, size_t chunkSize)
    -> std::generator<std::span<const uint8_t>>
{
    std::vector<uint8_t> buffer(chunkSize);
    while (file.read(reinterpret_cast<char*>(buffer.data()), chunkSize)) {
        co_yield std::span{buffer.data(), static_cast<size_t>(file.gcount())};
    }
    if (file.gcount() > 0) {
        co_yield std::span{buffer.data(), static_cast<size_t>(file.gcount())};
    }
}
```

## 13. Concurrency & Execution Policies

### Parallel Transform with Execution Policies

For CPU-bound, independent element processing, swap `std::execution::seq` for `par`:

```cpp
#include <execution>

// Parallel map: each element processed independently
std::vector<Result> results(entries.size());
std::transform(
    std::execution::par,
    entries.begin(), entries.end(),
    results.begin(),
    [](Entry const& e) { return Analyze(e); }  // must be thread-safe, no shared mutation
);
```

### Functional Parallel Map-Reduce

```cpp
// Phase 1: parallel map (no shared state)
std::vector<Stats> perEntry(entries.size());
std::transform(std::execution::par, entries.begin(), entries.end(),
    perEntry.begin(), ComputeStats);

// Phase 2: sequential reduce (accumulates)
auto const total = std::reduce(perEntry.begin(), perEntry.end(), Stats{},
    [](Stats acc, Stats const& s) { return acc.merge(s); });
```

### Avoiding Shared Mutable State

```cpp
// BAD: shared mutable counter in parallel loop
int count = 0;
std::for_each(std::execution::par, v.begin(), v.end(),
    [&count](auto x) { if (x > 0) ++count; });  // data race!

// GOOD: use count_if (internally handles reduction)
auto count = std::count_if(std::execution::par, v.begin(), v.end(),
    [](auto x) { return x > 0; });
```

## 14. Value Semantics & Ownership

### std::span over Raw Pointers

Replace pointer+length pairs with `std::span` for bounds-safe, ranges-compatible access:

```cpp
// Before: raw pointer iteration
void ProcessBytes(const uint8_t* data, size_t size) {
    for (size_t i = 0; i < size; ++i) { /* data[i] */ }
}

// After: span + ranges
void ProcessBytes(std::span<const uint8_t> data) {
    for (auto byte : data) { /* byte */ }
    // or: std::ranges::for_each(data, Process);
}
```

### Ownership Transfer with unique_ptr + HOF

Use `std::unique_ptr` for exclusive ownership and pass it through functional pipelines:

```cpp
template<class F>
auto WithAllocatedBuffer(size_t size, F&& action)
    -> decltype(action(std::span<uint8_t>{}))
{
    auto buffer = std::make_unique<uint8_t[]>(size);
    return std::forward<F>(action)(std::span{buffer.get(), size});
}

// Usage: buffer lifetime managed by the combinator
auto checksum = WithAllocatedBuffer(4096, [&](std::span<uint8_t> buf) {
    ReadInto(source, buf);
    return ComputeChecksum(buf);
});
```

### std::move_only_function for Non-Copyable Callbacks

When a callback captures `unique_ptr` or other move-only types:

```cpp
using CleanupAction = std::move_only_function<void()>;

auto MakeScopedAction(Resource res) -> CleanupAction {
    auto handle = std::make_unique<Handle>(res);
    return [h = std::move(handle)] { h->release(); };
}
```

### Value Objects with [[nodiscard]]

```cpp
struct Offset {
    uint32_t value;

    [[nodiscard]] constexpr auto operator+(uint32_t delta) const -> Offset {
        return {value + delta};
    }

    [[nodiscard]] constexpr auto distanceTo(Offset other) const -> int32_t {
        return static_cast<int32_t>(other.value) - static_cast<int32_t>(value);
    }
};
```

## 15. Testing & Static Contracts

### Property-Based Testing of Pure Functions

Pure functions are ideal for property-based tests — deterministic, no setup:

```cpp
// Test: fold_left over reversed input should equal fold_right
TEST_CASE("CombineFlags is commutative") {
    auto flags = GENERATE(take(100, chunk(5, random(0u, 0xFFu))));
    auto forward = std::ranges::fold_left(flags, 0u, std::bit_or{});
    auto reversed = std::ranges::fold_left(flags | std::views::reverse, 0u, std::bit_or{});
    REQUIRE(forward == reversed);
}
```

### static_assert for Compile-Time Invariants

Validate domain constraints at compile time:

```cpp
constexpr auto kMaxJumpTableEntries = 256;
constexpr auto kEntrySize = sizeof(uint32_t);
constexpr auto kMaxTableBytes = kMaxJumpTableEntries * kEntrySize;

static_assert(kMaxTableBytes <= 4096, "jump table exceeds page size");
static_assert(std::has_single_bit(kMaxJumpTableEntries), "must be power of 2");
```

### Concepts as Executable Documentation

Concepts serve as both constraints and documentation, testable at compile time:

```cpp
template<class T>
concept Accumulator = requires(T acc, T other) {
    { acc.merge(other) } -> std::same_as<T>;
    { T{} };  // default constructible (identity element)
};

// This concept IS the spec — verify it holds:
static_assert(Accumulator<Stats>);
static_assert(Accumulator<Evidence>);
```

### Testing or_else Chains

Each strategy in an `or_else` chain is independently testable:

```cpp
TEST_CASE("InferCount strategies") {
    SECTION("StrategyFromBounds succeeds when bounds available") {
        auto ctx = MakeContext({.hasBounds = true, .count = 5});
        REQUIRE(StrategyFromBounds(ctx) == InferResult{5});
    }
    SECTION("full chain falls through to default") {
        auto ctx = MakeContext({.hasBounds = false, .hasHeuristic = false});
        auto result = InferCount(ctx);
        REQUIRE(result == StrategyFromDefault(ctx));
    }
}
```

## 16. Declarative Transformation Recipes

A cookbook of imperative-to-declarative transformations. Each recipe shows the imperative pattern and its declarative replacement.

### Recipe 1: Accumulate with Index

```cpp
// Before: manual index + accumulation
int total = 0;
for (size_t i = 0; i < items.size(); ++i) {
    total += items[i].weight * static_cast<int>(i);
}

// After: enumerate + fold_left
auto total = std::ranges::fold_left(
    items | std::views::enumerate, 0,
    [](int acc, auto pair) {
        auto [i, item] = pair;
        return acc + item.weight * static_cast<int>(i);
    }
);
```

### Recipe 2: Pairwise Comparison

```cpp
// Before: manual i vs i+1
bool hasDuplicate = false;
for (size_t i = 0; i + 1 < sorted.size(); ++i) {
    if (sorted[i] == sorted[i + 1]) { hasDuplicate = true; break; }
}

// After: adjacent + any_of
auto hasDuplicate = std::ranges::any_of(
    sorted | std::views::adjacent<2>,
    [](auto pair) { auto [a, b] = pair; return a == b; }
);
```

### Recipe 3: Nested Iteration with Early Exit

```cpp
// Before: nested for with goto
std::optional<Match> found;
for (auto const& src : sources) {
    for (auto const& tgt : targets) {
        if (Compatible(src, tgt)) { found = {src, tgt}; goto done; }
    }
}
done:

// After: cartesian_product + find_if
auto it = std::ranges::find_if(
    std::views::cartesian_product(sources, targets),
    [](auto pair) { auto [s, t] = pair; return Compatible(s, t); }
);
```

### Recipe 4: Flatten and Collect

```cpp
// Before: nested loop collecting into flat vector
std::vector<Item> all;
for (auto const& group : groups) {
    for (auto const& item : group.items) {
        all.push_back(item);
    }
}

// After: transform + join + materialize
auto all = groups
    | std::views::transform(&Group::items)
    | std::views::join
    | std::ranges::to<std::vector>();
```

### Recipe 5: Manual Grouping into Map

```cpp
// Before: manual grouping
std::map<Type, std::vector<Entry>> grouped;
for (auto const& e : entries) {
    grouped[e.type].push_back(e);
}

// After (sorted input): chunk_by + transform + materialize
std::ranges::sort(entries, {}, &Entry::type);
auto grouped = entries
    | std::views::chunk_by([](auto const& a, auto const& b) {
        return a.type == b.type;
    })
    | std::views::transform([](auto chunk) {
        return std::pair{chunk.front().type, chunk | std::ranges::to<std::vector>()};
    })
    | std::ranges::to<std::map>();
```

### Recipe 6: Generate and Fill

```cpp
// Before: manual fill loop
std::vector<uint8_t> nops(count);
for (auto& b : nops) b = 0x90;

// After: repeat + materialize
auto nops = std::views::repeat(uint8_t{0x90}, count)
    | std::ranges::to<std::vector>();
```

### Recipe 7: Windowed Aggregation

```cpp
// Before: manual window loop
std::vector<double> avgs;
for (size_t i = 0; i + windowSize <= data.size(); ++i) {
    double sum = 0;
    for (size_t j = i; j < i + windowSize; ++j) sum += data[j];
    avgs.push_back(sum / windowSize);
}

// After: slide + transform
auto avgs = data
    | std::views::slide(windowSize)
    | std::views::transform([&](auto window) {
        return std::ranges::fold_left(window, 0.0, std::plus{})
             / static_cast<double>(windowSize);
    })
    | std::ranges::to<std::vector>();
```

### Recipe 8: Move Elements from Source

```cpp
// Before: manual move loop
std::vector<Buffer> dest;
dest.reserve(source.size());
for (auto& buf : source) dest.push_back(std::move(buf));

// After: as_rvalue + materialize
auto dest = source | std::views::as_rvalue | std::ranges::to<std::vector>();
```

### Recipe 9: Split, Process, Rejoin

```cpp
// Before: manual find-delimiter loop
std::string result;
size_t start = 0;
for (size_t i = 0; i <= input.size(); ++i) {
    if (i == input.size() || input[i] == ';') {
        auto token = input.substr(start, i - start);
        if (!result.empty()) result += ',';
        result += Transform(token);
        start = i + 1;
    }
}

// After: split + transform + join_with
auto result = input
    | std::views::split(';')
    | std::views::transform([](auto token) {
        return Transform(std::string_view{token.begin(), token.end()});
    })
    | std::views::join_with(',')
    | std::ranges::to<std::string>();
```

### Recipe 10: Infinite Sequence with Termination

```cpp
// Before: while loop with counter
std::vector<int> powers;
int val = 1;
while (val < limit) {
    powers.push_back(val);
    val *= 2;
}

// After: iota + transform + take_while
auto powers = std::views::iota(0)
    | std::views::transform([](int n) { return 1 << n; })
    | std::views::take_while([&](int v) { return v < limit; })
    | std::ranges::to<std::vector>();
```

## 17. When to Stay Imperative

Declarative style is the default, but performance and safety constraints sometimes demand raw loops.

### filter_view Thread Safety (P3329R0)

`std::views::filter` caches its `begin()` iterator on first call. This makes it **not thread-safe** for concurrent iteration:

```cpp
// UNSAFE: two threads iterating the same filter_view
auto filtered = data | std::views::filter(pred);
// Thread A: for (auto x : filtered) { ... }  — caches begin()
// Thread B: for (auto x : filtered) { ... }  — data race on cached iterator

// SAFE: materialize before sharing
auto filtered = data
    | std::views::filter(pred)
    | std::ranges::to<std::vector>();  // each thread gets its own copy
```

### SIMD Vectorization Inhibition

Range adaptors introduce indirection layers that can prevent the compiler from auto-vectorizing. In hot inner loops (emit, patch, byte-copy), a raw loop may vectorize where a pipeline will not:

```cpp
// This MAY NOT vectorize through views::transform
auto processed = data | std::views::transform(f) | std::ranges::to<std::vector>();

// This WILL typically vectorize
std::vector<Result> processed(data.size());
for (size_t i = 0; i < data.size(); ++i) {
    processed[i] = f(data[i]);
}
```

**Guideline:** For loops processing >10K elements in performance-critical paths, benchmark both forms.

### Deep Pipeline Aliasing (P2881R0)

Deeply composed pipelines (5+ stages) can generate complex iterator types that inhibit compiler optimizations due to pointer aliasing. Mitigations:

- Break into named intermediate results after 4–5 stages.
- Materialize with `ranges::to<>()` at natural boundaries.
- Profile before and after.

### When to Materialize with `ranges::to<>()`

| Materialize (eager) | Stay lazy (view) |
|-|-|
| Need to `sort`, `unique`, or `shuffle` | Consumer is `for_each` or single-pass |
| Source is ephemeral (generator, moved-from) | Source outlives the view |
| Debugging: need to inspect intermediate state | Performance: avoid allocation |
| Result is stored or returned | Result is consumed inline |

### Decision Matrix

| Situation | Recommendation |
|-|-|
| Business logic, analysis, graph transforms | Declarative (ranges, algorithms) |
| Hot inner loop (emit, patch, memcpy-like) | Raw loop; benchmark to confirm |
| Multithreaded shared `filter_view` | Materialize first, then share |
| Pipeline > 5 stages | Break into named intermediates; benchmark |
| No standard algorithm fits | Clear raw loop with a comment explaining why |
| Prototype / first draft | Declarative first; optimize later if needed |

## 18. Expression-Oriented Value Selection

Replace `if/else` blocks that assign a value with expressions. The result variable becomes `const`, eliminating a mutable intermediate.

### Ternary for Simple Two-Branch

```cpp
// Before: mutable variable assigned in if/else
int priority;
if (entry.isUrgent) {
    priority = 1;
} else {
    priority = 5;
}

// After: const expression
auto const priority = entry.isUrgent ? 1 : 5;
```

### IIFE for Complex Initialization

When initialization requires multi-step logic, use an immediately-invoked lambda to keep the result `const`:

```cpp
// Before: mutable, assigned in branches
Config config;
if (mode == Mode::Fast) {
    config.threads = 8;
    config.bufferSize = 4096;
    config.validate = false;
} else {
    config.threads = 2;
    config.bufferSize = 1024;
    config.validate = true;
}

// After: const via IIFE
auto const config = [&] {
    if (mode == Mode::Fast)
        return Config{.threads = 8, .bufferSize = 4096, .validate = false};
    return Config{.threads = 2, .bufferSize = 1024, .validate = true};
}();
```

### value_or / or_else for Optional Defaults

```cpp
// Before: if/else on optional
std::string name;
if (user.nickname) {
    name = *user.nickname;
} else {
    name = "Anonymous";
}

// After: value_or (simple default)
auto const name = user.nickname.value_or("Anonymous");

// After: or_else (computed fallback)
auto const name = user.nickname
    .or_else([&] { return LookupDefaultName(user.id); });
```

### if constexpr for Compile-Time Branching

Eliminate runtime type dispatch with compile-time branching:

```cpp
template<class T>
auto Serialize(T const& value) -> std::vector<uint8_t> {
    if constexpr (std::is_trivially_copyable_v<T>) {
        auto bytes = std::vector<uint8_t>(sizeof(T));
        std::memcpy(bytes.data(), &value, sizeof(T));
        return bytes;
    } else {
        return value.serialize();
    }
}
```

### Decision Matrix

| Situation | Expression form |
|-|-|
| Simple A-or-B value | Ternary `cond ? a : b` |
| Multi-step init with branches | IIFE `[&] { ... }()` |
| Optional with default | `opt.value_or(default)` |
| Optional with computed fallback | `opt.or_else(computeFallback)` |
| Type-dependent logic at compile time | `if constexpr` |

## 19. Table-Driven & Data-Driven Dispatch

Replace large `switch`/`if-else if` chains with lookup tables. Tables are data — extensible, enumerable, and testable without reading control flow.

### constexpr Array Indexed Lookup

For dense integer/enum keys, use a `constexpr` array for O(1) dispatch:

```cpp
// Before: 256-case switch
switch (opcode) {
    case 0x00: return OpcodeClass::Arithmetic;
    case 0x01: return OpcodeClass::Arithmetic;
    // ... 254 more cases
}

// After: constexpr lookup table
constexpr auto kOpcodeClasses = [] {
    std::array<OpcodeClass, 256> table{};
    table[0x00] = OpcodeClass::Arithmetic;
    table[0x01] = OpcodeClass::Arithmetic;
    table[0xE8] = OpcodeClass::Call;
    table[0xE9] = OpcodeClass::Jump;
    // ...
    return table;
}();

auto classify = kOpcodeClasses[opcode];  // O(1), no branching
```

### Hash Map Dispatch Table

For string or sparse keys, use `std::unordered_map` mapping keys to handlers:

```cpp
// Before: if/else if chain on strings
if (cmd == "load") { return HandleLoad(ctx); }
else if (cmd == "save") { return HandleSave(ctx); }
else if (cmd == "export") { return HandleExport(ctx); }
// ...

// After: dispatch table
using Handler = auto(*)(Context&) -> Result;
static auto const kDispatch = std::unordered_map<std::string_view, Handler>{
    {"load",   HandleLoad},
    {"save",   HandleSave},
    {"export", HandleExport},
};

auto it = kDispatch.find(cmd);
if (it != kDispatch.end()) return it->second(ctx);
return Result::UnknownCommand;
```

### Data-Driven Validation Rules

Replace nested `if`-validation with an array of `{description, predicate}` pairs:

```cpp
// Before: nested if-chain
if (param.size == 0) return Error{"size must be non-zero"};
if (param.size > kMaxSize) return Error{"size exceeds maximum"};
if (!IsAligned(param.offset, 4)) return Error{"offset not aligned"};
if (!IsInRange(param.offset, region)) return Error{"offset out of range"};

// After: data-driven validation
struct Rule {
    std::string_view description;
    bool (*check)(Params const&);
};

constexpr auto kRules = std::array<Rule, 4>{{
    {"size must be non-zero",     [](auto const& p) { return p.size != 0; }},
    {"size exceeds maximum",      [](auto const& p) { return p.size <= kMaxSize; }},
    {"offset not aligned",        [](auto const& p) { return IsAligned(p.offset, 4); }},
    {"offset out of range",       [](auto const& p) { return IsInRange(p.offset, region); }},
}};

auto failed = std::ranges::find_if(kRules,
    [&](auto const& rule) { return !rule.check(param); });
if (failed != kRules.end()) return Error{failed->description};
```

### Decision: Switch vs Table

| Criterion | Prefer `switch` | Prefer table |
|-|-|-|
| Key space | Small dense enum (≤ ~10 values) | Large, sparse, or string keys |
| Extensibility | Rarely changes | Frequently extended / config-driven |
| Compiler optimization | Jump table generated automatically | Manual O(1) lookup |
| Enumeration needed | No (just dispatch) | Yes (iterate rules, generate help text) |
| Different return types per branch | Yes (heterogeneous logic) | No (uniform handler signature) |

## 20. Predicate Combinators

Extend §4 (Named Predicates) with composition algebra. Combine simple predicates into complex conditions without nested `if`-chains.

### all_of Combinator (AND Composition)

Use a fold expression to AND-compose variadic predicates:

```cpp
template<class... Preds>
constexpr auto all_of(Preds... preds) {
    return [=](auto const& x) { return (preds(x) && ...); };
}

// Before: nested boolean conditions
if (isValid(entry) && isAligned(entry) && isInRange(entry)) { ... }

// After: composed predicate
auto const isAcceptable = all_of(isValid, isAligned, isInRange);
if (isAcceptable(entry)) { ... }

// Compose with ranges
auto accepted = entries | std::views::filter(all_of(isValid, isAligned, isInRange));
```

### any_of Combinator (OR Composition)

```cpp
template<class... Preds>
constexpr auto any_of_pred(Preds... preds) {
    return [=](auto const& x) { return (preds(x) || ...); };
}

auto const isControlFlow = any_of_pred(isCall, isJump, isReturn);
auto cfInstructions = instructions | std::views::filter(isControlFlow);
```

### std::not_fn (Standard Negator)

C++17 provides `std::not_fn` for predicate negation:

```cpp
// Before: manual negation lambda
auto nonEmpty = entries | std::views::filter([](auto const& e) { return !e.empty(); });

// After: std::not_fn
auto nonEmpty = entries | std::views::filter(std::not_fn(&Entry::empty));
```

### Composing Filter Pipelines

Combine predicates into a single-pass filter instead of chained `views::filter` calls:

```cpp
// Suboptimal: multiple filter stages (multiple passes over predicate checks)
auto result = entries
    | std::views::filter(isValid)
    | std::views::filter(isAligned)
    | std::views::filter(isInRange);

// Better: single composed predicate (one filter pass)
auto result = entries | std::views::filter(all_of(isValid, isAligned, isInRange));
```

### Before/After: Complex Condition

```cpp
// Before: deeply nested boolean expression
if (entry.size > 0 && entry.size <= kMaxSize
    && (entry.flags & kRequired) == kRequired
    && IsPageAligned(entry.offset)
    && !IsBlacklisted(entry.id))
{
    Process(entry);
}

// After: composed named predicates
auto const hasSizeInRange = [](auto const& e) { return e.size > 0 && e.size <= kMaxSize; };
auto const hasRequiredFlags = [](auto const& e) { return (e.flags & kRequired) == kRequired; };
auto const isPageAligned = [](auto const& e) { return IsPageAligned(e.offset); };
auto const isAllowed = [](auto const& e) { return !IsBlacklisted(e.id); };

if (all_of(hasSizeInRange, hasRequiredFlags, isPageAligned, isAllowed)(entry)) {
    Process(entry);
}
```

## 21. Functional Core, Imperative Shell

Separate **pure decision logic** (the core) from **side-effecting I/O** (the shell). All `if`-branching lives in testable pure functions; the shell just executes the decisions.

### Pattern Overview

```
┌─────────────────────────────────────────┐
│  Imperative Shell (thin)                │
│  - Reads input (files, network, user)   │
│  - Calls pure core                      │
│  - Executes the returned action/plan    │
│  - Writes output                        │
└────────────────┬────────────────────────┘
                 │ calls
┌────────────────▼────────────────────────┐
│  Functional Core (thick)                │
│  - Pure functions: no I/O, no mutation  │
│  - All decisions, classification, logic │
│  - Returns data describing WHAT to do   │
│  - Fully testable without mocks         │
└─────────────────────────────────────────┘
```

### Pure Decision Function

Return a data structure describing what to do, rather than doing it:

```cpp
// Pure core: classifies input, returns action descriptor
enum class Action { Skip, Relocate, RelocateWithFixup, Error };

struct Decision {
    Action action;
    std::optional<FixupInfo> fixup;
    std::string_view reason;
};

auto ClassifyEntry(Entry const& entry, Config const& cfg) -> Decision {
    if (!entry.isValid)
        return {Action::Skip, std::nullopt, "invalid entry"};
    if (entry.needsFixup)
        return {Action::RelocateWithFixup, ComputeFixup(entry, cfg), "fixup required"};
    if (entry.isRelocatable)
        return {Action::Relocate, std::nullopt, "standard relocation"};
    return {Action::Error, std::nullopt, "unrecognized entry type"};
}
```

### Thin Imperative Shell

The shell calls the pure core and executes the decisions:

```cpp
// Imperative shell: I/O + execute decisions
auto ProcessEntries(std::span<Entry const> entries, Context& ctx) -> Result {
    for (auto const& entry : entries) {
        auto const decision = ClassifyEntry(entry, ctx.config());  // pure
        switch (decision.action) {                                  // execute
            case Action::Skip:     Log(decision.reason); break;
            case Action::Relocate: ctx.relocate(entry); break;
            case Action::RelocateWithFixup:
                ctx.relocate(entry, *decision.fixup); break;
            case Action::Error:    return Result::failure(decision.reason);
        }
    }
    return Result::success();
}
```

### Monadic Wiring Between Pure Stages

Chain pure stages in the shell using `std::expected`:

```cpp
auto Pipeline(RawInput const& raw, Context& ctx) -> std::expected<Output, Error> {
    return Parse(raw)                          // pure: RawInput → ParsedData
        .and_then(Validate)                    // pure: ParsedData → ValidData
        .transform([&](auto const& data) {
            return Classify(data, ctx.config()); // pure: ValidData → Plan
        })
        .and_then([&](auto const& plan) {
            return ctx.execute(plan);            // impure shell: Plan → Output
        });
}
```

### Before/After: Entangled vs Separated

```cpp
// Before: decisions and side effects entangled
void ProcessFile(Path const& path, Database& db) {
    auto data = ReadFile(path);               // I/O
    if (data.empty()) {                       // decision
        Log("empty file");                    // I/O
        return;
    }
    auto parsed = Parse(data);                // pure
    if (!parsed.isValid()) {                  // decision
        db.recordError(path, parsed.error()); // I/O
        return;
    }
    db.store(parsed.result());                // I/O
}

// After: pure core + thin shell
// Core (testable without mocks):
auto DecideFileAction(std::span<const uint8_t> data)
    -> std::expected<ParsedResult, FileError>
{
    if (data.empty()) return std::unexpected(FileError::Empty);
    return Parse(data);
}

// Shell (thin, mechanical):
void ProcessFile(Path const& path, Database& db) {
    auto data = ReadFile(path);                         // I/O
    DecideFileAction(data)                              // pure
        .transform([&](auto const& r) { db.store(r); })  // I/O
        .transform_error([&](auto e) {
            if (e == FileError::Empty) Log("empty file");
            else db.recordError(path, e);
        });
}
```

### When to Apply

| Signal | Action |
|-|-|
| Function mixes `if`-decisions with I/O calls | Extract pure decision function |
| Testing requires mocking databases/files | Pure core eliminates need for mocks |
| Same logic reused with different I/O targets | Pure core is I/O-agnostic |
| Function is long and hard to reason about | Core+shell split clarifies intent |

## 22. Callable Type Selection & Type Erasure

Choosing the right callable wrapper is critical for performance and correctness. C++23/26 provides a hierarchy of options beyond `std::function`.

### Callable Preference Hierarchy

| Priority | Type | Allocation | Overhead | Use when |
|-|-|-|-|-|
| 1 (default) | Template `template<class F>` | None | Zero (inlined) | Any HOF parameter — the default choice |
| 2 | `std::function_ref<Sig>` (C++26) | None | Indirect call | Non-owning param where template is impractical (virtual, type-erased API) |
| 3 | `std::move_only_function<Sig>` (C++23) | SBO / heap | Indirect call | Stored callback with move-only captures |
| 4 | `std::function<Sig>` | SBO / heap | Indirect call | Stored + copyable + nullable (legacy, ABI boundary) |

### Decision Matrix

| Need to store? | Move-only captures? | ABI boundary? | → Choice |
|-|-|-|-|
| No | — | — | Template callable |
| No | — | Yes | `std::function_ref` (C++26) or template |
| Yes | Yes | — | `std::move_only_function` |
| Yes | No | No | `std::move_only_function` (prefer) or `std::function` |
| Yes | No | Yes | `std::function` |

### Template Callable with Concept Constraints

The zero-cost default. Use `std::invocable` or a custom concept for self-documenting constraints:

```cpp
// Before: unconstrained template
template<class F>
auto ApplyToEach(std::span<const Entry> entries, F&& fn) -> void;

// After: concept-constrained — clear intent, clear errors
template<std::invocable<Entry const&> F>
auto ApplyToEach(std::span<const Entry> entries, F&& fn) -> void {
    std::ranges::for_each(entries, std::forward<F>(fn));
}
```

See §9 for full concept syntax and custom concept definitions.

### `std::move_only_function` (C++23)

Owns a callable that may capture move-only resources. Unlike `std::function`, it does not require the target to be copyable.

```cpp
// Problem: std::function rejects move-only captures
auto handle = std::make_unique<Handle>(resource);
std::function<void()> fn = [h = std::move(handle)] { h->release(); };
// ERROR: std::function requires CopyConstructible

// Solution: move_only_function accepts move-only captures
std::move_only_function<void()> fn = [h = std::move(handle)] { h->release(); };
// OK: only MoveConstructible required
```

Supports cv/ref qualifiers for call-time const-correctness:

```cpp
// const-qualified: callable is invoked as const
std::move_only_function<int() const> getter = [] { return 42; };

// rvalue-qualified: callable consumed on invocation (single-shot)
std::move_only_function<Result() &&> oneShot = [res = AcquireResource()] {
    return Process(res);
};
auto result = std::move(oneShot)();  // consumed
```

**Use cases:** task queues, scope guards with owned resources, callback registries.

### `std::function_ref` (C++26)

Non-owning, non-allocating callable reference — like `std::string_view` for callables. Zero overhead beyond an indirect call.

```cpp
// Before: template makes the function a template (can't be virtual, can't go in .cpp)
template<class F>
auto RunValidation(Data const& data, F&& validate) -> bool;

// After: function_ref — non-template, non-owning, zero allocation
auto RunValidation(Data const& data, std::function_ref<bool(Data const&)> validate) -> bool {
    return validate(data);
}
```

**Compiler support:** C++26. Feature test: `__cpp_lib_function_ref`. If unavailable, fall back to template parameter — it is the universally portable alternative.

**Danger:** `function_ref` does not own the callable. Never store it beyond the current call scope.

### `std::function` — When It's Still Correct

`std::function` remains the right choice when you need **all three**: stored + copyable + nullable.

Exemplars showing the three required properties (stored + copyable + nullable):

```cpp
// 1. Stored callbacks in a public struct — nullable, copyable, user-provided
struct EventCallbacks {
    std::function<void(uint32_t Id, uint32_t CallerAddr)> BeforeCall = {};
    std::function<void(uint32_t Id, EventKind Kind)> AfterCall = {};
};
// Default = {} means "no callback" — callers check `if (cb.BeforeCall)` before invoking.
// Struct must be copyable → std::function is the correct choice.

// 2. Type-erased callback across module boundary — stored, nullable
using ProgressCallback = std::function<void(
    size_t Index,
    std::string_view Name,
    std::optional<uint32_t> Result,
    std::optional<Error> Err
)>;
// Crosses shared-library boundary, stored in a config struct, may be null.
```

Both use `std::function` correctly: the callbacks are stored in structs, may be null (default `= {}`), and must be copyable for the struct to be copyable.

### Performance Characteristics

| Property | `std::function` | `move_only_function` | `function_ref` | Template |
|-|-|-|-|-|
| Allocation | SBO or heap | SBO or heap | None | None |
| SBO threshold (MSVC) | ~32–64 bytes | ~32–64 bytes | N/A | N/A |
| Virtual dispatch | Yes | Yes | Yes | No (inlined) |
| Copyable | Required | Not required | N/A (non-owning) | N/A |
| Nullable (`if (fn)`) | Yes | Yes | No | No |

**Guideline:** Never use `std::function` or `move_only_function` in tight loops (>10K iterations). The virtual dispatch prevents inlining and inhibits vectorization. Use templates for hot paths.

### Common Pitfalls

**1. Calling empty `std::function`**

```cpp
std::function<void()> fn;      // default: empty
fn();                           // THROWS std::bad_function_call
// Fix: check before calling, or use a no-op default
std::function<void()> fn = [] {};  // safe default
```

**2. Dangling references in stored callbacks**

```cpp
auto MakeCallback(std::vector<int>& data) -> std::function<int()> {
    return [&data] { return data.front(); };  // DANGER: data may be destroyed
}
// Fix: capture by value, or use move_only_function with owned data
```

**3. Move-only lambda rejected by `std::function`**

```cpp
auto ptr = std::make_unique<Resource>();
std::function<void()> fn = [p = std::move(ptr)] { p->use(); };  // ERROR
// Fix: use std::move_only_function<void()>
```

**4. Large captures exceed SBO — silent heap allocation**

```cpp
std::array<uint8_t, 256> buffer{};
std::function<void()> fn = [buffer] { /* ... */ };  // heap allocation!
// Awareness: captures > ~32–64 bytes trigger heap allocation in std::function/move_only_function
```

**5. `std::function` in tight loop — virtual dispatch prevents inlining**

```cpp
// BAD: std::function in inner loop
void ProcessAll(std::span<int> data, std::function<int(int)> fn) {
    for (auto& x : data) x = fn(x);  // virtual dispatch on every call
}

// GOOD: template — compiler inlines the callable
template<class F>
void ProcessAll(std::span<int> data, F&& fn) {
    for (auto& x : data) x = std::forward<F>(fn)(x);  // inlined
}
```

## 23. Function Composition & Partial Application

Techniques for building new functions from existing ones without writing full lambdas.

### `std::bind_front` (C++20)

Fix leading arguments of a callable:

```cpp
// Before: capturing lambda to fix first argument
auto isInRegion = [&regionBase](Address addr) { return AddressInRange(regionBase, addr); };

// After: bind_front — concise, no lambda boilerplate
auto isInRegion = std::bind_front(AddressInRange, regionBase);

// Use with algorithms
auto it = std::ranges::find_if(addresses, std::bind_front(AddressInRange, base));
```

### `std::bind_back` (C++23)

Fix trailing arguments — symmetric to `bind_front`:

```cpp
// Before: lambda fixing the last argument
auto divideBy10 = [](double x) { return Divide(x, 10.0); };

// After: bind_back
auto divideBy10 = std::bind_back(Divide, 10.0);
```

### Decision: `bind_front` vs Init-Capture Lambda

| Situation | Prefer |
|-|-|
| Simple argument fix (forward remaining args) | `std::bind_front` / `std::bind_back` |
| Derived or transformed state in capture | Init-capture lambda `[v = f(x)](auto arg) { ... }` |
| Multiple statements in body | Lambda (bind only wraps a single call) |
| Need to name the parameter for clarity | Lambda |

### Lambda-Based Currying

Manual curry for multi-argument functions:

```cpp
// Curry a 3-argument function into f(a)(b)(c)
auto curried = [](auto a) {
    return [a](auto b) {
        return [a, b](auto c) { return Compute(a, b, c); };
    };
};

auto step1 = curried(config);      // fix config
auto step2 = step1(mode);          // fix mode
auto result = step2(input);        // compute
```

**Note:** Rarely needed in practice. `std::bind_front` covers 90% of partial-application use cases.

### `compose` Helper

C++ has no standard `compose`. For simple f∘g composition:

```cpp
template<class F, class G>
auto compose(F f, G g) {
    return [f, g](auto&&... args) {
        return f(g(std::forward<decltype(args)>(args)...));
    };
}

auto toUpperHex = compose(ToUpper, ToHex);
auto result = toUpperHex(255);  // "FF"
```

**Prefer monadic chains** (`and_then`, `transform`) over `compose` when working with `std::optional`/`std::expected` — they handle error propagation automatically.

### Decision Matrix

| Need | Solution |
|-|-|
| Fix leading arguments | `std::bind_front(f, a, b)` |
| Fix trailing arguments | `std::bind_back(f, y, z)` (C++23) |
| Derived state in capture | Init-capture lambda `[v = expr](args) { ... }` |
| Chained transforms on `optional`/`expected` | Monadic chain: `.and_then(f).transform(g)` |
| General f∘g composition (rare) | `compose(f, g)` helper |

## 24. Deducing This (C++23)

Explicit object parameter (`this auto&& self`) eliminates const/non-const duplication, replaces CRTP, and enables mixin patterns.

### Replacing Const/Non-Const Duplication

```cpp
// Before: two overloads differing only in const
struct Container {
    auto data()       -> int*       { return ptr_; }
    auto data() const -> int const* { return ptr_; }
private:
    int* ptr_;
};

// After: single implementation with deducing this
struct Container {
    auto data(this auto&& self) -> decltype(auto) {
        return std::forward_like<decltype(self)>(self.ptr_);
    }
private:
    int* ptr_;
};
```

### Replacing CRTP

```cpp
// Before: CRTP for static polymorphism
template<class Derived>
struct Addable {
    auto operator+(Derived const& other) const -> Derived {
        auto result = static_cast<Derived const&>(*this);
        result += other;
        return result;
    }
};
struct Vec2 : Addable<Vec2> { /* ... */ };

// After: deducing this — no template parameter, no static_cast
struct Addable {
    auto operator+(this auto const& self, auto const& other) {
        auto result = self;
        result += other;
        return result;
    }
};
struct Vec2 : Addable { /* ... */ };
```

### Mixin Patterns

Add cross-cutting behavior (logging, tracing) without CRTP boilerplate:

```cpp
struct Loggable {
    auto log(this auto const& self, std::string_view msg) -> void {
        std::println("[{}] {}", typeid(self).name(), msg);
    }
};

struct Service : Loggable {
    auto process(this auto&& self) {
        self.log("processing started");
        // ...
    }
};
```

### Builder / Fluent API with Move Optimization

Return by value from rvalue `this` to enable zero-copy builder chains:

```cpp
struct QueryBuilder {
    auto where(this QueryBuilder self, std::string_view clause) -> QueryBuilder {
        self.clauses_.push_back(std::string{clause});
        return self;  // moved, not copied, when called on rvalue
    }

    auto limit(this QueryBuilder self, int n) -> QueryBuilder {
        self.limit_ = n;
        return self;
    }

private:
    std::vector<std::string> clauses_;
    int limit_ = 0;
};

// Chain: each step moves from the previous temporary — zero copies
auto query = QueryBuilder{}
    .where("age > 18")
    .where("active = true")
    .limit(100);
```

### Compiler Support

| Compiler | Minimum version |
|-|-|
| MSVC | 19.32+ (VS 2022 17.2) |
| GCC | 14+ |
| Clang | 18+ |

Feature test macro: `__cpp_explicit_this_parameter >= 202110L`.

**Note:** If your project must support older compilers, stick with the traditional const/non-const overload pair or CRTP. Deducing this is a convenience, not a necessity.

## 25. RAII & Scope Guards as Functional Cleanup

Replace `goto Cleanup` + `bool Success` patterns with composable RAII guards. Guards express cleanup as a value — the destructor is the cleanup function, and the object's lifetime is the scope.

### scope_guard (Always-Execute)

Runs a cleanup action unconditionally when the scope exits:

```cpp
template<class F>
class scope_guard {
    F func_;
public:
    explicit scope_guard(F f) : func_(std::move(f)) {}
    ~scope_guard() { func_(); }
    scope_guard(scope_guard const&) = delete;
    scope_guard& operator=(scope_guard const&) = delete;
};

// Usage: unconditional cleanup
auto tempFile = CreateTempFile();
auto guard = scope_guard{[&] { DeleteFile(tempFile); }};
// tempFile is deleted regardless of how the scope exits
```

For argument-forwarding (function pointer + args without lambda):

```cpp
template<class F, class... Args>
class scope_guard_args {
    F func_;
    std::tuple<Args...> args_;
public:
    scope_guard_args(F f, Args... args) : func_(f), args_(std::move(args)...) {}
    ~scope_guard_args() { std::apply(func_, args_); }
};

// Usage: no lambda needed for simple API calls
auto handle = OpenHandle(resource);
auto guard = scope_guard_args{CloseHandle, handle};
```

### dismissible_scope_guard (Transactional Rollback)

Runs cleanup only on failure; success calls `dismiss()` to suppress cleanup:

```cpp
template<class F>
class dismissible_scope_guard {
    F func_;
    bool armed_ = true;
public:
    explicit dismissible_scope_guard(F f) : func_(std::move(f)) {}
    ~dismissible_scope_guard() { if (armed_) func_(); }
    void dismiss() { armed_ = false; }
    dismissible_scope_guard(dismissible_scope_guard const&) = delete;
    dismissible_scope_guard& operator=(dismissible_scope_guard const&) = delete;
};
```

Before/After:

```cpp
// Before: goto + bool Success
bool Success = false;
auto* buf = Allocate(size);
if (!buf) goto Cleanup;
if (!Fill(buf, data)) goto Cleanup;
if (!Validate(buf)) goto Cleanup;
Success = true;
Cleanup:
if (!Success) Free(buf);
return Success ? buf : nullptr;

// After: dismissible_scope_guard
auto* buf = Allocate(size);
if (!buf) return nullptr;
auto rollback = dismissible_scope_guard{[&] { Free(buf); }};
if (!Fill(buf, data)) return nullptr;   // rollback fires
if (!Validate(buf)) return nullptr;     // rollback fires
rollback.dismiss();                      // success — keep buf
return buf;
```

### Dual-Guard Pattern (Always + Failure)

Combine always-execute and failure-only guards for complex resource management:

```cpp
auto TransferOwnership(Source& src) -> std::expected<Resource, Error> {
    auto scratch = AllocScratch();
    auto alwaysCleanup = scope_guard{[&] { FreeScratch(scratch); }};

    auto resource = AcquireResource(src);
    auto failureRollback = dismissible_scope_guard{[&] { ReleaseResource(resource); }};

    auto result = Transform(resource, scratch);
    if (!result) return std::unexpected(result.error());

    failureRollback.dismiss();  // success — caller now owns resource
    return resource;
    // scratch freed regardless by alwaysCleanup
}
```

### Composition with std::expected

Scope guards work naturally alongside monadic chains — the guard outlives the chain:

```cpp
auto AllocateAndInitialize(Config const& cfg)
    -> std::expected<Buffer, Error>
{
    auto buf = Allocate(cfg.size);
    if (!buf) return std::unexpected(Error::OutOfMemory);
    auto rollback = dismissible_scope_guard{[&] { Free(buf); }};

    auto result = Initialize(buf, cfg)
        .and_then([&]() { return Validate(buf); })  // note: no-arg for expected<void>
        .transform([&]() { return Buffer{buf, cfg.size}; });

    if (result) rollback.dismiss();
    return result;
}
```

### Decision Matrix

| Situation | Use |
|-|-|
| Resource must be released at scope exit | `scope_guard` |
| Rollback on failure, keep on success | `dismissible_scope_guard` |
| Protect-action-restore with return value | `WithProtection` HOF (§6) |
| OS handle close (no lambda) | `scope_guard_args{CloseHandle, handle}` |
| Combined always + failure cleanup | Dual-guard pattern (both types) |

### When NOT to Use Scope Guards

| Situation | Prefer instead |
|-|-|
| Single cleanup at one exit point | Direct cleanup call |
| Cleanup is conditional on computed state | Explicit `if` + cleanup |
| RAII wrapper already exists (`unique_ptr`, `fstream`) | Standard RAII type |

## 26. C++26 Forward Look

Brief notes on upcoming proposals that will enhance the patterns in this guide. These are **proposals, not finalized** — use the noted current alternatives today.

### Pattern Matching (P2688)

Today, `std::variant` + `std::visit(overloaded{...})` (§7) is the idiomatic pattern match. C++26 proposes native `match` expressions with destructuring:

```cpp
// Today (§7): verbose, requires overloaded helper
auto msg = std::visit(overloaded{
    [](ParseError const& e)  { return std::format("parse: {}", e.what); },
    [](IoError const& e)     { return std::format("io: {}", e.path); },
}, detail);

// C++26 proposal (P2688): direct destructuring, compiler-checked exhaustiveness
auto msg = detail match {
    <ParseError e> => std::format("parse: {}", e.what),
    <IoError e>    => std::format("io: {}", e.path),
};
```

**Today:** use `std::visit` + `overloaded`. Watch P2688 for when `match` becomes available.

### Senders/Receivers (P2300 — `std::execution`)

Monadic async composition using the same mental model as `std::expected` chains:

```cpp
// Conceptual: same pipeline shape as expected chains, but async
auto work = just(input) | then(Parse) | then(Validate) | upon_error(LogError);
```

The API is still in flux. When stabilized, senders will replace ad-hoc async callback patterns with composable, type-safe pipelines.

### Contracts (P2900)

Preconditions and postconditions as first-class language features. Today, use `static_assert` for compile-time contracts (§10, §15) and concepts for type-level contracts (§9). P2900 will add runtime contract annotations:

```cpp
auto Divide(double a, double b) -> double
    pre(b != 0.0)    // runtime precondition
    post(r: !std::isnan(r))  // runtime postcondition
{ return a / b; }
```

## 27. Memoization & Caching

The functional approach to caching: the cache is an explicit, scoped value — not hidden global state.

### Scoped Cache Pattern

Wrap a pure function in a caching lambda. The cache's lifetime is scoped to the caller:

```cpp
// Scoped cache — lifetime tied to the calling scope, not global
auto lookup = [cache = std::unordered_map<uint32_t, std::string>{}]
    (uint32_t key) mutable -> std::string const& {
        auto it = cache.find(key);
        if (it != cache.end()) return it->second;
        auto [inserted, _] = cache.emplace(key, ExpensiveCompute(key));
        return inserted->second;
    };

auto value1 = lookup(42);  // computes
auto value2 = lookup(42);  // cached
```

Generic `Memoized` wrapper for any single-argument callable:

```cpp
template<class F>
auto Memoized(F fn) {
    return [fn = std::move(fn),
            cache = std::unordered_map<
                std::decay_t<first_argument_t<F>>,
                std::decay_t<std::invoke_result_t<F, first_argument_t<F>>>
            >{}](auto const& key) mutable -> decltype(auto) {
        if (auto it = cache.find(key); it != cache.end()) return it->second;
        return cache.emplace(key, fn(key)).first->second;
    };
}

// Usage: cache lives as long as `cachedLookup`
auto cachedLookup = Memoized([](uint32_t key) { return ExpensiveCompute(key); });
```

### When NOT to Memoize

| Situation | Reason |
|-|-|
| Impure function (I/O, randomness) | Cache returns stale/wrong results |
| Cheap-to-compute function | Cache overhead exceeds computation |
| Unbounded key space | Memory grows without bound |
| Multithreaded hot path | Cache contention > computation cost |

### Anti-Pattern: Static Mutable Cache

```cpp
// BAD: hidden global state + data race risk
auto Lookup(uint32_t key) -> std::string {
    static std::unordered_map<uint32_t, std::string> cache;  // hidden state!
    // ... data race if called from multiple threads
}

// GOOD: scoped cache owned by caller
auto cache = std::unordered_map<uint32_t, std::string>{};
auto lookup = [&cache](uint32_t key) { /* ... uses caller-owned cache */ };
```

Prefer: scoped cache owned by caller, or explicit cache parameter. Never hide mutable state behind a `static` local.

## Summary of Key Transformations

| From | To | Benefit |
|-|-|-|
| Mutable loop variable | `fold_left` + named struct | Eliminates mutation; struct is testable |
| Nested `if`/`else` | `and_then`/`or_else` chain | Flat, linear flow; each step independent |
| Duplicated backend code | Template + callable | Single source of truth |
| Boolean conditions inline | Named predicate lambdas | Self-documenting; reusable in tests |
| Multiple fallback `if` blocks | `or_else` strategy chain | Short-circuits; composable |
| Many primitive parameters | Parameter struct | Named fields; defaults; extensible |
| `bool + out-param` | `std::optional<T>` | Monadic; composable; no partial state |
| Global/static mutable cache | Scoped or recomputed | Thread-safe; testable; no hidden deps |
| Unconstrained `template<typename>` | Concept-constrained template | Clear errors; self-documenting |
| Runtime constant computation | `constexpr` function + `static_assert` | Zero runtime cost; compile-time validation |
| Manual recursive descent | Fold expression `(args op ...)` | Declarative; no explicit recursion |
| Eager collection materialization | `std::generator` + views | Lazy; memory-efficient |
| Sequential `for` loop | `std::execution::par` + algorithm | Parallel; no shared mutation |
| Raw pointer + length | `std::span` + ranges | Bounds-safe; composable |
| Runtime invariant check | `static_assert` + concept | Caught at compile time; zero overhead |
| Nested `for` loops | `views::cartesian_product` | Flat; composable with filter |
| Manual stepping `i += N` | `views::stride(n)` | Declarative; no off-by-one risk |
| Manual sliding window | `views::slide(n)` | No index arithmetic; composable |
| Flatten nested containers | `views::join` / `views::join_with` | Eliminates nested loop |
| Manual fill / repeat | `views::repeat(val, n)` + `ranges::to` | Declarative; no mutation |
| Manual index sequence | `views::iota(0, n)` | No counter variable |
| Manual move loop | `views::as_rvalue` + `ranges::to` | Declarative; intent-revealing |
| Manual split + rejoin | `views::split` / `views::join_with` | No delimiter bookkeeping |
| Ranges in hot loop (>10K elements) | Benchmark or use raw loop | SIMD vectorization preserved |
| `filter_view` in multithreaded code | Materialize first | Thread-safe; no cached `begin()` race |
| `if/else` value assignment | Expression (ternary, IIFE, `value_or`) | Result is `const`; no mutable intermediate |
| `if/else if` type dispatch | `variant` + `visit(overloaded{...})` | Exhaustive; compiler-checked |
| Large `switch`/`if-else` chain | Lookup table / dispatch map | Data-driven; extensible; O(1) |
| Nested boolean `if` conditions | Predicate combinator `all_of(p1, p2, p3)` | Composable; named; reusable |
| Decision + side effect entangled | Pure decision function + imperative shell | Testable core; thin impure boundary |
| `std::function` parameter (no storage) | Template `template<class F>` | Zero overhead; inlineable |
| Stored callback needing ownership | `std::move_only_function<Sig>` (C++23) | Supports move-only captures |
| Non-owning callback (template impractical) | `std::function_ref<Sig>` (C++26) | Zero allocation; no ownership |
| Manual `f(g(x))` nesting | `compose(f, g)` or monadic chain | Point-free; composable |
| `std::bind(f, x, _1)` | `std::bind_front(f, x)` | No placeholder confusion |
| Trailing arg binding | `std::bind_back(f, y)` (C++23) | Symmetric to `bind_front` |
| Const/non-const method pair | `(this auto&& self)` deducing this | Single implementation |
| CRTP static polymorphism | Deducing this + mixin | No `static_cast`; clearer |
| `goto Cleanup` + `bool Success` | `scope_guard` + `dismissible_scope_guard` | RAII; no forgotten cleanup paths |
| `expected<void>::and_then([](auto){...})` | `and_then([&](){...})` (no-arg) | Correct `void` expected callable signature |
| `static` mutable cache | Scoped `Memoized(fn)` wrapper | No hidden state; no data races |
| `std::visit(overloaded{...})` | C++26 `match` expression (future) | Direct destructuring; exhaustive |
