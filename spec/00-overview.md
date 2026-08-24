# Chapter 0 — Overview

**Brave Language Specification, version 0.2 (draft)**

Brave is a statically typed, compiled, garbage-collected programming language for
building reliable interactive applications quickly. It is *contract-first*: every
routine can state what it demands and what it promises, and the compiler and runtime
hold the program to its word. It is *event-driven*: events and actors are language
constructs, not library conventions. And it is *approachable*: the syntax is the
friendly keyword syntax of classic Visual Basic, readable aloud by a beginner.

## 0.1 Design goals

1. **Readable by newcomers, precise for experts.** Programs read as structured
   English (`If`, `Then`, `End Sub`), yet carry machine-checkable specifications.
2. **Correctness as a first-class activity.** Contracts, void safety, exhaustive
   pattern matching, and command–query separation catch whole classes of defects
   at compile time or at the moment of violation — not three stack frames later.
3. **Rapid application development, revisited.** The edit-run loop, event wiring,
   and property model that made VB 5/6 productive, rebuilt on a modern type system.
4. **No hidden costs to safety.** Safety features (contracts, checks) can be tuned
   per build configuration without changing source code.

## 0.2 The three thirds

Brave's feature set is drawn one third each from Visual Basic 5/6, from Eiffel, and
from modern languages other than Python, C, and Java. The provenance of every major
feature:

### From Visual Basic 5/6

| Feature | Spec |
|---|---|
| Keyword block syntax (`Sub … End Sub`, `If … End If`), case-insensitive identifiers | Ch. 1 |
| `:` statement separator, `Rem`, `#…#` date literals | Ch. 1 |
| `Variable x Type T` declarations (VB's `Dim … As …`, both renamed), `Const`, `Option`-style strictness (always on) | Ch. 3 |
| `Copy`/`Alias` parameter modes (VB's `ByVal`/`ByRef`, renamed), `Optional` parameters with defaults, `ParamArray`, named arguments `name:=value` | Ch. 6 |
| Operators `&` (concat), `\` (integer div), `Mod`, `^`, `<>`, `Like` | Ch. 4 |
| `Select Case` with ranges and `Case Is`, `With` blocks, `For…Next`, `Do…Loop`, `Exit` | Ch. 5 |
| Command-style calls: `PrintLine 'hi'` — no parentheses in statement position | Ch. 5 |
| Variadic `Print`/`Fail` argument lists (BASIC's `PRINT` list) and the coercing `&` | Ch. 4, 5 |
| `Property Get`/`Set` accessors | Ch. 8 |
| `Event`, `RaiseEvent`, `WithEvents`, `object_Event` handler convention | Ch. 11 |
| `Me`, `New`, `Nothing`, conversion functions (`CInt`, `CStr`, …) | Ch. 2, 8 |
| `Currency` and `Date` as built-in types | Ch. 2 |
| `Static` locals, `Friend` visibility, code containers (`Toolbox` — VB's `Module`, renamed) | Ch. 6, 8, 14 |
| Project file with a designated Startup Object; conditional compilation `#If` | Ch. 14 |

### From Eiffel

| Feature | Spec |
|---|---|
| Design by Contract: `Require`, `Ensure`, `Invariant`, `Check`, `Old` | Ch. 7 |
| Contract inheritance: `Require Else` / `Ensure Then` | Ch. 7 |
| Assertion monitoring levels per build configuration | Ch. 7 |
| Command–Query Separation, compiler-enforced | Ch. 6 |
| The implicit `Result` variable in functions | Ch. 6 |
| `Once` routines (per process / per thread) | Ch. 6 |
| Multiple inheritance with `Rename`, `Redefine`, `Prefer` | Ch. 8 |
| `Deferred` (abstract) and `Frozen` (final) classes and features | Ch. 8 |
| Named creation procedures (`Creates` clause) | Ch. 8 |
| Selective export: `Public To C1, C2` | Ch. 8 |
| `Precursor` calls to the overridden feature | Ch. 8 |
| Void safety as a principle (attached by default) | Ch. 2 |
| `Rescue` / `Retry` exception discipline | Ch. 12 |
| Loop `Invariant` and `Decreases` (loop variant) clauses | Ch. 5 |
| `Implies`, `AndAlso`/`OrElse` (Eiffel's `and then`/`or else`) | Ch. 4 |
| Uniform access principle — attribute, property, and parameterless function are indistinguishable at use sites | Ch. 6, 8 |
| Constrained genericity | Ch. 9 |

### The modern third (sources noted; never Python, C, or Java)

| Feature | Inspired by | Spec |
|---|---|---|
| Non-nullable types by default; `T?` optionals, `?.`, `??` | Kotlin, Swift, Rust | Ch. 2, 4 |
| `Choice` algebraic data types with payloads | Rust, F#, Haskell, Swift | Ch. 10 |
| `Select Match` pattern matching: destructuring, guards, exhaustiveness | Rust, F#, Swift | Ch. 10 |
| Pipeline operator `\|>` | F#, Elixir | Ch. 4 |
| Local type inference (`Variable x = …`) | Kotlin, Swift, F# | Ch. 3 |
| `--` line comments and `---` doc comments | Lua | Ch. 1 |
| Implicit line continuation (no continuation character) | Swift, Kotlin, Go | Ch. 1 |
| `=>` expression bodies for routines and getters | Dart | Ch. 6, 8 |
| `Late` deferred initialization of attached variables | Dart | Ch. 3 |
| `<Close>` scope-bound resource cleanup | Lua 5.4 | Ch. 3 |
| `Program` entry block | Pascal | Ch. 14 |
| `Let` immutable bindings | F#, Rust | Ch. 3 |
| Lightweight actors, `Spawn`/`Send`/`Ask`/`Await`, supervision trees | Erlang, Elixir | Ch. 13 |
| `Outcome(Of T, E)` and the `Try` propagation operator | Rust | Ch. 12 |
| Units of measure on numeric types | F#, Ada | Ch. 2 |
| Tuples with optional element names | C#, F#, Swift | Ch. 2 |
| Extension toolboxes (`Toolbox … Extends T`) | Kotlin, C# | Ch. 8 |
| Declaration-site generic variance (`In`/`Out`) | Kotlin, C# | Ch. 9 |
| Contract-backed property testing (`Example`, `brave prove`) | Haskell QuickCheck × Eiffel AutoTest (novel synthesis) | Ch. 7 |
| First-class REPL and `brave` toolchain | F#, Elixir | Ch. 14 |

## 0.3 A guided tour

```vb
-- hello.brv — the canonical first program
Program Hello
    Sub Greet
        Variable name = 'world'                 -- inferred type: String
        PrintLine 'Hello, ', name, '!'    -- comma list: pieces joined
    End Sub
End Program
```

A routine with a full contract, in the Brave house style — `Require` before the
body, `Do` introducing it, `Ensure` after:

```vb
Function Sqrt(x Type Double) Type Double
    Require
        NonNegative: x >= 0
    Do
        Variable guess = If(x > 1, x / 2, 1.0)
        Do Until Abs(guess * guess - x) < 0.000001
            Invariant guess > 0
            guess = (guess + x / guess) / 2
        Loop
        Result = guess
    Ensure
        RootIsNonNegative: Result >= 0
        Squares: Abs(Result * Result - x) < 0.001
    End Function
```

A `Choice` type consumed by pattern matching, then folded through a pipeline:

```vb
Choice Shape
    Circle(radius Type Double)
    Rect(width Type Double, height Type Double)
End Choice

Function AreaOf(s Type Shape) Type Double
    Select Match s
        Case Circle(r)
            Result = 3.141592653589793 * r ^ 2
        Case Rect(w, h)
            Result = w * h
    End Select
End Function

Variable total = shapes |> Map(AddressOf AreaOf) |> Sum
```

Events, exactly the way a VB 5/6 programmer remembers them:

```vb
Private WithEvents okButton Type Button

Private Sub okButton_Click(at Type Point)
    PrintLine 'Clicked at ', at.X, ', ', at.Y
End Sub
```

## 0.4 Deliberate departures from the ancestors

Brave is not backward compatible with either parent. The notable removals:

- **No `Variant`.** Every expression has a static type. Dynamic needs are met by
  `Choice` types, generics, and interfaces.
- **No `On Error GoTo` / `On Error Resume Next`.** Failure handling uses
  `Outcome` values for expected failures and `Rescue`/`Retry` for exceptional
  ones (Chapter 12).
- **No `GoTo`, `GoSub`, or line numbers.**
- **No default properties.** `a = b` always means what it says; consequently the
  VB6 `Set`/`Let` assignment keywords are gone, and `Set` is free to name
  property setters.
- **`Wend` is retired**; all condition loops are `Do … Loop`.
- **Comments are `--`, not `'`** (Lua's marker; `Rem` survives as a nod), and
  doc comments are `---`.
- **The `_` continuation character is retired.** Continuation is implicit
  after commas, operators, open brackets, `|>`, `:=`, and `=>`.
- **`ByVal`/`ByRef` are renamed `Copy`/`Alias`.** `Copy` is the default and is
  normally omitted; `Alias` marks the caller-visible exception.
- **`Dim` is renamed `Variable`** — the declaration keyword says plainly what
  it introduces (contrast `Let` bindings and `Const`). `ReDim` keeps its
  historical name.
- **`As` is renamed `Type`** in every annotation position: declarations,
  parameters, return types, generic constraints, tuple elements, and type-test
  patterns. The one non-annotation use of `As` — the inheritance adaptation
  clause — becomes `Rename Old To New`.
- **No string interpolation.** Strings are inert literal text. Values are
  printed with the variadic `Print` family (`PrintLine 'Total: ', total` —
  BASIC's `PRINT` list, joined with no separator) and built with the coercing
  `&` operator (`'only ' & n & ' left'`, VB6 semantics); formatting goes
  through `Format(value, 'F2')`.
- **Strings are single-quoted.** Moving comments to `--` freed the apostrophe,
  and `'…'` is now the string delimiter: `'Hello, world'`, with `''`
  doubling for a literal apostrophe (`'it''s here'`) and `'''…'''` for raw
  strings. The double quote `"` is unused and reserved.
- **No reserved `Main`, no empty parentheses.** The entry point is the sole
  qualifying `Sub` of the project's `Program` block — any name — or any public
  parameterless `Sub` (or a startup `Form`) designated in the project file.
  Parameterless routines are declared and called bare; parentheses are written
  only when there are arguments.
- **`Module` is renamed `Toolbox`**, and the executable entry point lives in a
  `Program` block (Pascal's `program` heading). A project has many toolboxes
  and at most one `Program`.
- **`Integer` is 64-bit** (VB6's was 16-bit). Fixed-width types exist in the
  library for interop.
- **Nulls are opt-in.** `Nothing` inhabits only optional types (`T?`).

## 0.5 Conformance and notation

- Source files use the extension `.brv` and are UTF-8 encoded.
- The word **must** marks a requirement on programs; violating it is a
  **compile-time error** unless stated to be a **runtime failure**.
- The word **should** marks a stylistic convention that tooling may enforce as a
  warning.
- Grammar excerpts use EBNF as defined in Appendix A; excerpts within chapters
  are informative, Appendix A is the collected reference (also informative in
  this draft).
- Code in this specification is written with keywords in `PascalCase`; this is
  the canonical formatting style, though the language is case-insensitive
  (Chapter 1).
