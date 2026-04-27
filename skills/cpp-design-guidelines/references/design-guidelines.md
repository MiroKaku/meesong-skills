# Framework Design Guidelines (Adapted for C++)

> This document is adapted from [Microsoft Framework Design Guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/) for C++17/C++20 development.
> Error handling adapted from exception-based to value-based (`std::expected` [C++23] / `std::optional`).

---

## Table of Contents

1. [Naming Guidelines](#naming-guidelines)
2. [Type Design Guidelines](#type-design-guidelines)
3. [Member Design Guidelines](#member-design-guidelines)
4. [Designing for Extensibility](#designing-for-extensibility)
5. [Error Handling Guidelines](#error-handling-guidelines)
6. [Usage Guidelines](#usage-guidelines)

---

## Naming Guidelines

### General Naming Conventions

#### Word Choice
- **DO** use easily readable identifier names.
- **DO** favor readability over brevity.
- **DO NOT** use underscores, hyphens, or any other non-alphanumeric characters in public identifiers.
- **DO NOT** use Hungarian notation.

> **C++ Adaptation:** For private member variables, a trailing underscore (e.g., `value_`) or `m_` prefix is acceptable.

#### Using Abbreviations and Acronyms
- **DO NOT** use abbreviations or contractions as part of identifier names.
- **DO NOT** use acronyms that are not widely accepted in the field.

| Avoid | Prefer |
|-------|--------|
| `GetWin` | `GetWindow` |
| `OnBtnClick` | `OnButtonClick` |

#### Capitalization Conventions

| Identifier Type | C++ Convention | Example |
|-----------------|----------------|---------|
| Namespace | PascalCase | `MyCompany::Utilities` |
| Class / Struct | PascalCase | `FileReader`, `HttpRequest` |
| Function | PascalCase | `GetValue()`, `ComputeHash()` |
| Public Member Variable | PascalCase | `Size`, `Count` |
| Private Member Variable | camelCase + suffix | `size_`, `m_count` |
| Local Variable | camelCase | `tempValue`, `index` |
| Constant | UPPER_SNAKE_CASE | `MAX_BUFFER_SIZE` |
| Enum Type | PascalCase | `ConnectionState` |
| Enum Value | PascalCase | `ConnectionState::Connected` |
| Template Parameter | PascalCase | `typename TValue` |
| Macro | UPPER_SNAKE_CASE | `PLATFORM_WINDOWS` |

#### Compound Words and Common Terms

| Correct | Incorrect |
|---------|-----------|
| `Callback` | `CallBack` |
| `Filename` | `FileName` |
| `Email` | `EMail` |
| `Hashtable` | `HashTable` |
| `Endpoint` | `EndPoint` |
| `Metadata` | `MetaData` |
| `Namespace` | `NameSpace` |
| `Ok` | `OK` |
| `UserName` | `Username` |

### Names of Namespaces

- **DO** use a stable, version-independent product name at the first level.
- **DO** use PascalCase for namespace names.
- **CONSIDER** using plural namespace names where appropriate.

```cpp
// Good
namespace MyCompany::Collections {}
namespace MyCompany::IO::FileSystem {}

// Avoid
namespace mycompany::collections {}  // Wrong case
namespace MyCompany::Collection {}   // Should be plural
```

> **C++ Adaptation:** Use `::` for nested namespaces. C++17 allows inline namespace declarations: `namespace A::B::C {}`

### Names of Classes, Structs, and Interfaces

- **DO** name classes and structs with nouns or noun phrases.
- **DO** prefix interface names with the letter `I`.
- **DO NOT** give class names a prefix (e.g., `C`).

```cpp
// Good
class FileStream {};
class StringBuilder {};
struct IComparable {};  // C++ "interface" as abstract class

// Avoid
class CFileStream {};   // Don't use C prefix
class MyFileStreamClass {};  // Redundant suffix
```

### Names of Type Members

#### Names of Methods
- **DO** name methods with verbs or verb phrases.

```cpp
// Good
void Save();
void RemoveAll();
std::string ToString();
int CompareTo(const T& other);

// Avoid
void DoSave();      // Redundant "Do"
void Process();     // Too vague
```

#### Names of Properties (Accessor Methods in C++)
- **DO** name properties using noun, noun phrase, or adjective.
- **DO** name boolean properties with affirmative phrases.

```cpp
// Good - Getter/Setter pairs
int GetLength() const;
void SetLength(int value);

bool IsEnabled() const;
bool HasChildren() const;
bool CanSeek() const;

// Avoid
bool GetEnabled();  // Should be "IsEnabled"
bool AreEnabled();  // Should be "IsEnabled" for singular
```

#### Names of Events (Callbacks in C++)
- **DO** name events with a verb or verb phrase.
- **DO** use present and past tense to indicate timing.

```cpp
// Good
using ClosingCallback = std::function<void()>;
using ClosedCallback = std::function<void()>;
using ClickCallback = std::function<void(const MouseEventArgs&)>;

// Avoid
using OnClose = std::function<void()>;  // "On" prefix is for handlers
```

### Names of Parameters
- **DO** use camelCase for parameter names.
- **DO** use descriptive parameter names.

```cpp
// Good
void SetPosition(int x, int y);
void CopyTo(std::span<char> destination);
void Write(std::string_view message);

// Avoid
void SetPosition(int a, int b);  // Non-descriptive
void CopyTo(std::span<char> arr);  // Abbreviation
```

> For parameter *design* (not just naming) — struct rules, strong typing, and type-first workflow — see [Parameter Design](#parameter-design) in Member Design Guidelines below.

---

## Type Design Guidelines

### Choosing Between Class and Struct

- **DO** define a struct instead of a class if instances are small and commonly short-lived or are embedded in other objects.
- **AVOID** defining a struct unless it has all of the following characteristics:
  - Logically represents a single value (like primitive types).
  - Has an instance size under 16 bytes.
  - Is immutable.
  - Will not have to be boxed frequently.

> **C++ Adaptation:** In C++, `struct` and `class` are nearly identical (only default access differs). Use `struct` for POD-like types and `class` for types with invariants.

```cpp
// Good - struct for simple aggregate
struct Point {
    int X;
    int Y;
};

// Good - class for types with invariants
class Rectangle {
public:
    Rectangle(int width, int height);
    int GetArea() const;
private:
    int width_;
    int height_;
};
```

### Abstract Class Design
- **DO NOT** define public or protected internal constructors in abstract types.
- **DO** define a protected constructor in abstract classes.

```cpp
// Good
class Shape {
protected:
    Shape() = default;
public:
    virtual ~Shape() = default;
    virtual double GetArea() const = 0;
};

// Avoid - public constructor in abstract class
class Shape {
public:
    Shape() = default;  // Should be protected
    virtual double GetArea() const = 0;
};
```

### Static Class Design

> **C++ Adaptation:** C++ does not have static classes. Use namespaces with free functions instead.

```cpp
// Good - namespace with free functions
namespace MathUtilities {
    double Sqrt(double value);
    double Pow(double base, double exponent);
}

// Avoid - class with only static members
class MathUtilities {
public:
    static double Sqrt(double value);
    static double Pow(double base, double exponent);
private:
    MathUtilities() = delete;  // Prevent instantiation
};
```

### Interface Design

> **C++ Adaptation:** C++ uses abstract base classes with pure virtual functions as interfaces.

- **DO** use the `I` prefix for interface names.
- **DO** define at least one type that implements the interface.
- **DO** provide at least one member that uses each interface you define.

```cpp
// Good
class IComparable {
public:
    virtual ~IComparable() = default;
    virtual int CompareTo(const IComparable& other) const = 0;
};

class IEquatable {
public:
    virtual ~IEquatable() = default;
    virtual bool Equals(const IEquatable& other) const = 0;
    virtual size_t GetHashCode() const = 0;
};
```

### Enum Design
- **DO** use an enum to strongly type parameters, properties, and return values.
- **DO** use PascalCase for enum type names and enum values.
- **DO** use `enum class` (scoped enumerations) instead of plain `enum`.

```cpp
// Good
enum class FileMode {
    Create,
    Open,
    OpenOrCreate,
    Truncate,
    Append
};

enum class FileAccess {
    Read = 1,
    Write = 2,
    ReadWrite = Read | Write
};

// Avoid
enum FileMode {  // Unscoped enum
    FM_CREATE,   // Wrong naming convention
    FM_OPEN
};
```

> Enum classes are also the primary tool for eliminating primitive parameters in function interfaces. See [Parameter Design](#parameter-design) in Member Design Guidelines.

### Type System Design

> **References:** C++ Core Guidelines I.4 (Make interfaces precisely and strongly typed). Yaron Minsky: "Make illegal states unrepresentable."

#### Type-First Design Workflow

Design the domain type vocabulary before writing function signatures:

1. **Identify domain concepts** — what entities, states, modes, and options exist?
2. **Define `enum class`** — each finite set of options becomes a scoped enumeration with explicit underlying type.
3. **Define value structs** — group co-traveling data into named aggregates with defaults.
4. **Define `std::variant`** — mutually exclusive states become sum types, not boolean flag combinations.
5. **Write function signatures** — they follow naturally from the types, reading like domain sentences.

```cpp
// Step 1: "Graphics can be in exactly one rendering mode"
// Step 2:
enum class GraphicsMode : uint8_t { Normal, Deferred, OpenGL };

// Step 3: "A mode transition carries the source and destination"
struct ModeTransition {
    GraphicsMode from;
    GraphicsMode to;
};

// Step 4: not needed here (no mutually exclusive state combos)
// Step 5: function signature is self-documenting
void NotifyModeChanged(const ModeTransition& transition);
```

#### Make Illegal States Unrepresentable

Use the type system to prevent invalid state combinations at compile time, not runtime checks.

- **DO** model mutually exclusive states as `std::variant` — the type enforces "exactly one at a time."
- **DO NOT** use multiple booleans or integers to encode states that cannot coexist.

```cpp
// Avoid — 4 booleans allow 16 combinations, only 3 are valid
struct ConnectionState {
    bool isConnected;
    bool isConnecting;
    bool hasError;
    bool isRetrying;
};

// Good — exactly 4 valid states, enforced by the type system
struct Disconnected {};
struct Connecting { uint32_t attemptCount; };
struct Connected { int32_t socketFd; };
struct Failed { std::string reason; };

using ConnectionState = std::variant<Disconnected, Connecting, Connected, Failed>;

// Handle with exhaustive visitation:
auto description = std::visit(overloaded{
    [](const Disconnected&)  { return "idle"sv; },
    [](const Connecting& c)  { return std::format("connecting (attempt {})", c.attemptCount); },
    [](const Connected&)     { return "connected"sv; },
    [](const Failed& f)      { return std::format("failed: {}", f.reason); },
}, state);
```

#### Sum Types vs Product Types

| Use | When | C++ type |
|-|-|-|
| **Sum type** (variant) | States are mutually exclusive — "A or B or C, never two at once" | `std::variant<A, B, C>` |
| **Product type** (struct) | Attributes co-exist — "A and B and C, all present together" | `struct { A a; B b; C c; };` |
| **Tagged product** | Variant state + per-state data | `std::variant<State1Data, State2Data>` |

#### Strong Type Wrappers

When two parameters share the same underlying type but represent fundamentally different units, wrap them in zero-overhead phantom types:

```cpp
// Zero-cost wrapper — optimized away in release builds
template<typename Tag>
struct StrongFloat {
    float value;
    constexpr explicit StrongFloat(float v) : value(v) {}
};

struct PixelTag {};
struct PercentTag {};

using Pixels = StrongFloat<PixelTag>;
using Percent = StrongFloat<PercentTag>;

void SetSize(Pixels width, Pixels height);   // Cannot accidentally pass Percent
void SetOpacity(Percent alpha);              // Cannot accidentally pass Pixels
```

> For applying these type system principles specifically to function interfaces, see [Parameter Design](#parameter-design) in Member Design Guidelines below.

---

## Member Design Guidelines

### Member Overloading

- **DO** use default parameter values instead of overloading when appropriate.
- **DO** use consistent parameter ordering across overloaded members.

```cpp
// Good - consistent ordering
void Write(std::string_view message);
void Write(std::string_view message, int indent);
void Write(std::string_view message, int indent, bool newLine);

// Alternative - default parameters
void Write(std::string_view message, int indent = 0, bool newLine = true);

// Avoid - inconsistent ordering
void Write(std::string_view message);
void Write(int indent, std::string_view message);  // Wrong order
```

### Parameter Design

> **C++ Core Guidelines References:** [I.4](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i4-make-interfaces-precisely-and-strongly-typed) (Make interfaces precisely and strongly typed), [I.23](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i23-keep-the-number-of-function-arguments-low) (Keep the number of function arguments low), [I.24](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i24-avoid-adjacent-parameters-that-can-be-invoked-by-the-same-arguments-in-either-order-with-different-meaning) (Avoid adjacent same-type parameters). [MISRA C++ Rule 3-9-2](https://www.perforce.com/resources/qac/misra-c-cpp) (Use fixed-width typedefs). [Primitive Obsession](https://refactoring.guru/smells/primitive-obsession) anti-pattern.

#### Explicit-Width Integer Rule

- **DO** use `<cstdint>` fixed-width types (`int32_t`, `uint32_t`, `int16_t`, `uint8_t`, etc.) in function parameters, return types, and member variables.
- **DO NOT** use bare `int`, `short`, `long`, `unsigned`, or `unsigned int` in interfaces. These types have platform-dependent width (C++ standard only guarantees `int` is at least 16 bits).

```cpp
// Avoid — bare int, platform-dependent width
void SetTimeout(int milliseconds);
int GetPlayerCount();

// Good — explicit width, portable, self-documenting
void SetTimeout(int32_t milliseconds);
int32_t GetPlayerCount();
```

**The `int mode` double anti-pattern:**

`int mode` violates two rules simultaneously — (1) `int` has unspecified width and (2) `mode` is a domain concept that must be a strong type. The correct fix addresses both:

```cpp
// BAD: double anti-pattern
void SetRenderingMode(int mode);           // What width? What values are valid?

// GOOD: both issues resolved
enum class RenderingMode : uint8_t { Forward, Deferred, Wireframe };
void SetRenderingMode(RenderingMode mode); // Width explicit, values exhaustive
```

**Exceptions to the explicit-width rule:**
- `main(int argc, char* argv[])` — standard entry signature
- STL interface types (`size_t`, `ptrdiff_t`, `std::streamsize`) — standard library convention
- Third-party API bridges (Win32 `BOOL`/`DWORD`, engine hooks) — signature not modifiable
- Loop counters in local scope (`for (int i = 0; ...)`) — local variable, does not affect interfaces

#### Strong Typing Rule

- **DO** use `enum class` instead of `int`/`bool` for modes, states, options, and flags.
- **DO** specify the underlying type explicitly (`enum class Foo : uint8_t`).
- **DO NOT** use `bool` parameters — replace with a two-value `enum class`.
- **DO NOT** use `int` to represent a domain concept that has a finite set of valid values.

```cpp
// Avoid — boolean blindness
void SetVisible(bool visible, bool animated);
// Caller: SetVisible(true, false);  — which is which?

// Good — self-documenting
enum class Visibility : uint8_t { Hidden, Visible };
enum class Animation : uint8_t { None, Animated };
void SetVisible(Visibility visibility, Animation animation);
// Caller: SetVisible(Visibility::Visible, Animation::None);
```

#### Struct Parameter Rule

- **DO** use a named parameter struct when a function has more than 3 parameters.
- **DO** use a named parameter struct when 2 or more parameters share the same type.
- **DO** provide sensible defaults for optional fields in the struct.
- **DO** use C++20 designated initializers at call sites for clarity.

```cpp
// Avoid — 6 floats, easy to swap left/right or top/bottom
void SetViewport(float left, float right, float top, float bottom, float minDepth, float maxDepth);

// Good — named struct with designated initializers
struct Viewport {
    float left = 0.f;
    float right = 1.f;
    float top = 0.f;
    float bottom = 1.f;
    float minDepth = 0.f;
    float maxDepth = 1.f;
};

void SetViewport(const Viewport& vp);
// Caller: SetViewport({.left = 0.f, .right = 0.8f, .bottom = 0.1f});
```

#### Same-Type Adjacency Rule

- **DO NOT** place two or more parameters of the same type next to each other without structural distinction.
- **DO** use a struct, strong typedef, or distinct `enum class` types to differentiate.

```cpp
// Avoid — which is old, which is new?
void NotifyModeChanged(int32_t oldMode, int32_t newMode);
// Caller: NotifyModeChanged(2, 1);  — swapped? compiler won't catch it

// Good — Option A: Named struct
enum class GraphicsMode : uint8_t { Normal, Deferred, OpenGL };

struct ModeTransition {
    GraphicsMode from;
    GraphicsMode to;
};

void NotifyModeChanged(const ModeTransition& transition);
// Caller: NotifyModeChanged({.from = GraphicsMode::Normal, .to = GraphicsMode::OpenGL});

// Good — Option B: Distinct strong types (when struct is overkill)
void NotifyModeChanged(GraphicsMode from, GraphicsMode to);
// Now the enum class type prevents passing raw integers
```

#### Type-First Design Workflow

- **DO** define the domain type vocabulary before writing function signatures.
- **DO** follow this sequence: (1) identify domain concepts, (2) define `enum class` for finite options, (3) define value structs for grouped data, (4) write the function signature using those types.
- **CONSIDER** placing parameter structs in the same header as the function they serve, directly above it.

```cpp
// Step 1-3: Define vocabulary FIRST
enum class UnitFilter : uint8_t { All, Enemy, EnemyHero, Friendly };
enum class SortMode : uint8_t { Nearest, LowestHp, HighestLevel };

struct FindParams {
    float radius       = 0.f;
    UnitFilter filter  = UnitFilter::All;
    SortMode sort      = SortMode::Nearest;
    float minHpPercent = 0.f;
    int32_t maxCount   = 0;
};

// Step 4: Function reads like domain language
std::vector<CUnit*> FindUnits(float cx, float cy, const FindParams& params);

// Call site is self-documenting
auto enemies = FindUnits(heroX, heroY, {
    .radius = 800.f,
    .filter = UnitFilter::Enemy,
    .sort = SortMode::LowestHp,
    .maxCount = 5
});
```

#### Newtype Wrappers

- **CONSIDER** using a newtype wrapper when two parameters of the same primitive type represent fundamentally different units.
- **CONSIDER** using the phantom type pattern from [Type System Design](#type-system-design) above.

```cpp
struct Pixels { float value; };
struct Percent { float value; };

void SetSize(Pixels width, Pixels height);       // Cannot accidentally pass Percent
void SetOpacity(Percent alpha);                   // Cannot accidentally pass Pixels
```

#### Exceptions to the Struct Rule

These situations do NOT require a struct:
- **Coordinates**: `(float x, float y)` or `(float cx, float cy)` — universally understood convention.
- **Key-value pairs**: `(std::string_view key, T value)` — self-documenting by position.
- **Range bounds**: `(Iterator first, Iterator last)` — STL convention.
- **Third-party API bridges**: Wrappers that must match an external signature (e.g., `__fastcall` hooks).

> **C++ Adaptation Note:** C++20 designated initializers (`{.field = value}`) make struct parameters nearly as convenient as named parameters in languages that support them natively. Prefer this idiom over builder patterns when fields are independent.

### Implementing Interface Members Explicitly

> **C++ Adaptation:** Use `override` keyword for virtual function overrides.

```cpp
class MyClass : public IComparable, public IEquatable {
public:
    // Explicit override
    int CompareTo(const IComparable& other) const override;
    bool Equals(const IEquatable& other) const override;
    size_t GetHashCode() const override;
};
```

### Property Design (Getters/Setters in C++)

- **DO** provide getter-only properties for read-only data.
- **DO** preserve previous value if a setter throws an exception.
- **DO NOT** have setter-only properties.

```cpp
// Good
class Person {
public:
    std::string_view GetName() const { return name_; }
    void SetName(std::string_view value) { name_ = value; }

    int GetAge() const { return age_; }  // Read-only (no setter)

private:
    std::string name_;
    int age_;
};

// Avoid - setter only
class Bad {
public:
    void SetValue(int v) { value_ = v; }  // No getter - avoid
private:
    int value_;
};
```

### Constructor Design

- **DO** minimal work in constructors.
- **DO** use private constructor with public static factory returning `std::expected<T, Error>` [C++23] when construction may fail.
- **DO** use member initializer lists.

```cpp
// Good - factory function for fallible construction
class FileReader {
    FileReader(std::string path, std::ifstream stream)
        : path_(std::move(path)), stream_(std::move(stream)) {}
public:
    static auto Open(std::string_view path) -> std::expected<FileReader, Error> {
        try {
            std::ifstream stream{std::string{path}};
            if (!stream.is_open())
                return std::unexpected(Error::FileNotFound);
            return FileReader{std::string{path}, std::move(stream)};
        } catch (const std::exception& e) {
            return std::unexpected(Error::System{e.what()});
        }
    }
private:
    std::string path_;
    std::ifstream stream_;
};
```

### Operator Overloading

- **DO** define operators in a natural and expected way.
- **DO** define related operators together (e.g., `==` and `!=`, `<` and `>`).
- **CONSIDER** using `<=>` (spaceship operator) in C++20.

```cpp
// Good - C++20 style
class Version {
public:
    auto operator<=>(const Version&) const = default;
    bool operator==(const Version&) const = default;

private:
    int major_;
    int minor_;
    int patch_;
};

// Traditional style
class Point {
public:
    bool operator==(const Point& other) const {
        return x_ == other.x_ && y_ == other.y_;
    }
    bool operator!=(const Point& other) const {
        return !(*this == other);
    }

private:
    int x_;
    int y_;
};
```

---

## Designing for Extensibility

### Virtual Members
- **DO NOT** make members virtual unless necessary.
- **DO** prefer composition over inheritance.
- **DO** use `final` to prevent unwanted inheritance.

```cpp
// Good - limited virtual interface
class Stream {
public:
    virtual ~Stream() = default;

    // Non-virtual interface pattern
    size_t Read(std::span<char> buffer) {
        ValidateBuffer(buffer);
        return DoRead(buffer);
    }

protected:
    virtual size_t DoRead(std::span<char> buffer) = 0;

private:
    void ValidateBuffer(std::span<char> buffer);
};

// Good - prevent further inheritance
class FileStream final : public Stream {
protected:
    size_t DoRead(std::span<char> buffer) override;
};
```

### Sealing (final)
- **CONSIDER** using `final` on classes that are not designed for inheritance.
- **DO** mark virtual function overrides as `final` when no further override is expected.

---

## Error Handling Guidelines

### Return Value Strategy

- **DO** use `std::expected<T, E>` [C++23] for operations that can fail with error detail.
- **DO** use `std::optional<T>` for operations where "no value" is the only failure mode.
- **DO** use `bool` for simple success/fail with no payload.
- **DO NOT** use exceptions for error reporting in user code.

```cpp
// Good - expected for fallible operations with error detail
auto ParseConfig(std::string_view path) -> std::expected<Config, Error>;

// Good - optional for "not found" / "no value"
auto FindUser(int id) -> std::optional<User>;

// Good - bool for simple success/fail
bool TrySave(const Document& doc);
```

### No-Throw Policy

- **NEVER** throw from user code.
- **NEVER** define custom exception classes.
- **DO** use `std::expected<T, E>` [C++23] for operations with error detail.
- **DO** use `std::optional<T>` for "no value" without error detail.
- **DO** use `bool` for simple success/fail.

```cpp
// Good - value-based error handling
auto LoadTexture(std::string_view path) -> std::expected<Texture, Error> {
    auto data = ReadFile(path);
    if (!data)
        return std::unexpected(data.error());
    return DecodeImage(*data);
}

// Avoid - throwing from user code
Texture LoadTexture(std::string_view path) {
    auto data = ReadFile(path);
    if (!data)
        throw std::runtime_error("Failed to read file");  // NEVER do this
    return DecodeImage(*data);
}
```

### Boundary Try/Catch

- **PERMITTED ONLY** for wrapping: `std::filesystem` ops, JSON parsers, third-party APIs.
- **DO** catch and convert to `std::expected` [C++23] or `std::optional` -- NEVER rethrow.
- **DO NOT** allow exceptions to propagate beyond the boundary function.

```cpp
// Good - boundary function wrapping std::filesystem
auto GetFileSize(std::string_view path) -> std::expected<uintmax_t, Error> {
    try {
        return std::filesystem::file_size(path);
    } catch (const std::filesystem::filesystem_error& e) {
        return std::unexpected(Error::FileSystem{e.what()});
    }
}

// Good - boundary function wrapping JSON parser
auto ParseJson(std::string_view input) -> std::expected<JsonValue, Error> {
    try {
        return json::parse(input);
    } catch (const json::parse_error& e) {
        return std::unexpected(Error::Parse{e.what()});
    }
}

// Avoid - rethrowing from boundary
auto GetFileSize(std::string_view path) -> uintmax_t {
    try {
        return std::filesystem::file_size(path);
    } catch (...) {
        throw;  // NEVER rethrow -- convert to expected/optional instead
    }
}
```

### Error Type Design

- **DO** define domain-specific `enum class Error {}` or struct with code + message.
- **DO NOT** define exception class hierarchies.
- **DO** keep error types simple and composable.

```cpp
// Good - enum-based error type
enum class Error {
    InvalidArgument,
    OutOfRange,
    FileNotFound,
    PermissionDenied,
    OutOfMemory,
};

// Good - struct with code + message for richer errors
struct Error {
    enum Code {
        InvalidArgument,
        OutOfRange,
        Runtime,
        FileNotFound,
        OutOfMemory,
    };
    Code code;
    std::string message;

    static Error InvalidArgument(std::string msg) { return {Code::InvalidArgument, std::move(msg)}; }
    static Error OutOfRange(std::string msg) { return {Code::OutOfRange, std::move(msg)}; }
    static Error Runtime(std::string msg) { return {Code::Runtime, std::move(msg)}; }
    static Error FileNotFound(std::string msg) { return {Code::FileNotFound, std::move(msg)}; }
    static Error OutOfMemory(std::string msg) { return {Code::OutOfMemory, std::move(msg)}; }
};

// Avoid - exception class hierarchy
class AppException : public std::runtime_error { /* ... */ };         // NEVER
class FileException : public AppException { /* ... */ };              // NEVER
class PermissionException : public FileException { /* ... */ };      // NEVER
```

### Standard Error Type Mapping

| Error Situation | C++ Error Type |
|-----------------|----------------|
| Invalid parameter | Return `std::unexpected(Error::InvalidArgument)` |
| Value out of range | Return `std::unexpected(Error::OutOfRange)` |
| Precondition violation | `static_assert` or return `std::unexpected` |
| Runtime failure | Return `std::unexpected(Error::Runtime{msg})` |
| Resource exhaustion | Return `std::unexpected(Error::OutOfMemory)` |

### Factory Function Pattern

- **DO** use private constructor + public static factory returning `std::expected<T, Error>` [C++23] when construction may fail.
- **DO** keep the constructor simple and infallible; move all fallible logic into the factory.

```cpp
class Connection {
    Connection(Socket socket, Config config)
        : socket_(std::move(socket)), config_(std::move(config)) {}
public:
    static auto Create(std::string_view host, uint16_t port)
        -> std::expected<Connection, Error>
    {
        auto socket = Socket::Connect(host, port);
        if (!socket)
            return std::unexpected(socket.error());

        auto config = NegotiateConfig(*socket);
        if (!config)
            return std::unexpected(config.error());

        return Connection{std::move(*socket), std::move(*config)};
    }

private:
    Socket socket_;
    Config config_;
};
```

### Monadic Chaining

- **DO** use `and_then`, `transform`, and `or_else` for composing fallible operations.
- **DO** prefer chaining over nested `if` checks for multi-step pipelines.

```cpp
// Good - monadic chaining with and_then / transform
auto result = ReadFile(path)
    .and_then(ParseJson)
    .and_then(ValidateSchema)
    .transform([](const JsonValue& v) { return v.as<Config>(); });

// Good - or_else for recovery / error transformation
auto config = LoadConfig("user.toml")
    .or_else([](Error) { return LoadConfig("default.toml"); });

// Equivalent imperative style (more verbose, less composable)
auto file = ReadFile(path);
if (!file) return std::unexpected(file.error());
auto json = ParseJson(*file);
if (!json) return std::unexpected(json.error());
auto valid = ValidateSchema(*json);
if (!valid) return std::unexpected(valid.error());
return valid->as<Config>();
```

---

## Usage Guidelines

### Array Usage
- **DO** prefer `std::array`, `std::vector`, or `std::span` over raw arrays.
- **DO** use `std::span` for function parameters that accept arrays.

```cpp
// Good
void Process(std::span<const int> values);
std::vector<int> GetItems();

// Avoid
void Process(int* values, size_t count);
int* GetItems(size_t& count);
```

### String Usage
- **DO** use `std::string_view` for read-only string parameters.
- **DO** return `std::string` for string data ownership.

```cpp
// Good
void Log(std::string_view message);
std::string GetFullPath(std::string_view relativePath);

// Avoid
void Log(const char* message);
void Log(const std::string& message);  // Forces allocation
```

### Smart Pointer Usage
- **DO** use `std::unique_ptr` for exclusive ownership.
- **DO** use `std::shared_ptr` only when ownership is truly shared.
- **DO NOT** pass smart pointers when the function does not participate in ownership.

```cpp
// Good
class ResourceManager {
public:
    // Transfer ownership
    void AddResource(std::unique_ptr<Resource> resource);

    // Access without ownership
    Resource* GetResource(int id);
};

// Avoid
void Process(std::shared_ptr<Data> data);  // If not storing
// Better
void Process(const Data& data);
```

---

## Quick Reference Card

### Naming at a Glance

| Element | Convention | Example |
|---------|------------|---------|
| Namespace | PascalCase | `Company::Module` |
| Class | PascalCase | `HttpClient` |
| Interface | IPascalCase | `IDisposable` |
| Method | PascalCase | `GetHashCode()` |
| Property (getter) | GetPascalCase | `GetLength()` |
| Property (bool) | IsPascalCase | `IsEnabled()` |
| Private field | camelCase_ | `value_`, `m_value` |
| Local variable | camelCase | `itemCount` |
| Parameter | camelCase | `bufferSize` |
| Constant | UPPER_SNAKE | `MAX_SIZE` |
| Enum type | PascalCase | `FileAccess` |
| Enum value | PascalCase | `FileAccess::Read` |

### DO / DO NOT Summary

| ✓ DO | ✗ DO NOT |
|------|----------|
| Use descriptive names | Use abbreviations |
| Use `enum class` | Use unscoped `enum` |
| Use `std::string_view` for params | Force `std::string` copy |
| Use RAII | Use raw new/delete |
| Return `expected`/`optional` [C++23] | Throw exceptions |
| Use `override` and `final` | Forget virtual destructor |
| Prefer composition | Deep inheritance hierarchies |
