# Multi-Paradigm Bridge Patterns

Real-world C++ combines paradigms. These patterns show how OOP and FP complement each other.

## Pattern 1: RAII Class + Functional Core

Class manages resource lifecycle (OOP), methods use ranges and monadic chains internally (FP).

```cpp
class DataProcessor {
    std::ifstream source_;   // RAII lifecycle

    DataProcessor(std::ifstream source) : source_(std::move(source)) {}
public:
    static auto Open(std::string_view path) -> std::expected<DataProcessor, Error> {
        try {
            std::ifstream f{std::string{path}};
            if (!f.is_open()) return std::unexpected(Error::FileNotFound);
            return DataProcessor{std::move(f)};
        } catch (const std::exception& e) {
            return std::unexpected(Error::System{e.what()});
        }
    }

    auto ProcessEntries() const -> std::expected<Summary, Error> {
        return ReadAll()                                    // FP: monadic chain
            .transform([](auto entries) {
                return entries
                    | std::views::filter(&Entry::isValid)   // FP: ranges pipeline
                    | std::views::transform(&Entry::score)
                    | std::ranges::to<std::vector>();
            })
            .transform(ComputeSummary);
    }
};```

When to use: Class owns a resource (file, socket, handle) but its processing logic is pure data transformation.

## Pattern 2: Factory + Monadic Chain

Static factory returns expected, caller chains with monadic operations.

```cpp
auto pipeline = Connection::Create(address)
    .and_then([](auto& conn) { return conn.Authenticate(creds); })
    .and_then([](auto& session) { return session.Query(sql); })
    .transform(FormatResults)
    .or_else(LogAndRecover);
```

When to use: Multi-step initialization where each step may fail. The factory pattern (Pattern 1) naturally composes into monadic pipelines.

## Pattern 3: Interface Dispatch + Functional Strategy

Abstract base class defines the interface (OOP), each implementation uses FP internally.

```cpp
class IEncoder {
public:
    virtual ~IEncoder() = default;
    virtual auto Encode(std::span<const uint8_t> data)
        -> std::expected<Blob, Error> = 0;
};

class RangeEncoder final : public IEncoder {
    auto Encode(std::span<const uint8_t> data)
        -> std::expected<Blob, Error> override
    {        return data
            | std::views::chunk(blockSize_)
            | std::views::transform(CompressBlock)     // FP inside OOP interface
            | std::ranges::to<std::vector>()
            | JoinBlobs;
    }
};
```

When to use: Multiple interchangeable strategies selected at runtime, but each strategy's logic is a pure data pipeline.

## Pattern 4: Variant State Machine inside OOP Wrapper

variant models algebraic states (FP), class provides encapsulation (OOP).

```cpp
class Connection {
    struct Idle {};
    struct Connecting { Address target; };
    struct Connected { Socket socket; };
    struct Failed { std::string reason; };

    using State = std::variant<Idle, Connecting, Connected, Failed>;
    State state_ = Idle{};                    // OOP: encapsulated state

    // FP: pure state transition function
    static auto Advance(State const& state, Event const& event) -> State {
        return std::visit(overloaded{
            [&](Idle) -> State {
                if (auto* c = std::get_if<ConnectEvent>(&event))
                    return Connecting{c->address};
                return state;
            },            [&](Connecting const& s) -> State {
                if (std::holds_alternative<SuccessEvent>(event))
                    return Connected{CreateSocket(s.target)};
                if (auto* f = std::get_if<FailEvent>(&event))
                    return Failed{f->reason};
                return state;
            },
            [](Connected const& c) -> State { return c; },  // terminal
            [](Failed const& f) -> State { return f; },      // terminal
        }, state);
    }
public:
    void OnEvent(Event const& e) { state_ = Advance(state_, e); }
    bool IsConnected() const { return std::holds_alternative<Connected>(state_); }
};
```

When to use: Object has discrete states with different data per state. The transition function is pure -- takes current state + event, returns new state. The class just wraps it.

## When to Mix: Decision Guide

| Signal | Pattern |
|-|-|
| Class owns a resource + methods transform data | Pattern 1: RAII + FP Core |
| Multi-step fallible initialization | Pattern 2: Factory + Monadic Chain |
| Runtime strategy selection + pure processing | Pattern 3: Interface + FP Strategy |
| Discrete states with different data per state | Pattern 4: Variant SM + OOP Wrapper |

### Multi-Paradigm Anti-Patterns
- **Inheritance for data variants**: Use `std::variant` + `std::visit` instead of a class hierarchy when the set of types is closed and you need exhaustive dispatch.
- **Virtual methods for stateless transforms**: If the "strategy" doesn't need runtime selection, use a template callable (zero-cost) instead of virtual dispatch.
- **Shared mutable state across FP pipelines**: Ranges pipelines should be pure. If you need shared state, use the OOP shell (class member) to manage it, not captures in lambdas.
- **`std::function` where a concept suffices**: In mixed code, prefer `template<Concept F>` for callable parameters. Use `std::function` only when you must store + copy + null-check the callable.