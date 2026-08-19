# Chapter 3 — Declarations and Scope

## 3.1 Variable declarations

```vb
Dynamic count As Integer            -- mutable, default-initialized (0)
Dynamic total As Double = 0.0       -- mutable, initialized
Dynamic name = "Ada"                -- mutable, type inferred: String
Let limit = 100                 -- immutable binding, type inferred
Let origin As Point = (X:=0.0, Y:=0.0)
Const MaxRetries As Integer = 3 -- compile-time constant
```

- **`Dynamic`** declares a mutable variable (VB's `Dim`, renamed to say what
  it means: the value may change over time, in contrast to `Let`). The word
  never refers to typing — every `Dynamic` variable has one static type. If no initializer is
  given, the type annotation is required and the variable receives the type's
  default value (`0`, `False`, `""`, zeroed structure). Class-typed variables
  without initializer must be `T?` or `Late` (§3.7) — an attached class type
  cannot be default-initialized (void safety).
- **`Let`** declares an immutable binding (modern third). It must be
  initialized. Re-assignment is a compile-time error. `Let` does not make the
  referenced *object* immutable, only the binding.
- **`Const`** declares a compile-time constant of scalar, `String`, or enum
  type; the initializer must be a constant expression.

Multiple declarators are allowed, VB-style, and every declarator has its own
type (Brave drops VB6's foot-gun where only the last name got the type):

```vb
Dynamic i, j As Integer      -- BOTH are Integer
```

## 3.2 Strictness

Brave behaves as if VB's `Option Explicit` and `Option Strict` are always on:
every name must be declared, and no implicit narrowing occurs. There are no
`Option` statements.

## 3.3 Scope and shadowing

Scopes nest: namespace → module/class → routine → block. A block is the body of
an `If` arm, loop, `Select` case, `With`, or lambda.

- A local is visible from its declaration to the end of its enclosing block.
- Shadowing an outer *local* is a compile-time error.
- Shadowing a class attribute by a local is legal but warned; use `Me.name` to
  reach the attribute.
- `For` loop variables may be declared in the header (`For Each item In xs`) and
  scope to the loop body.

## 3.4 Module-level state

`Module` declarations (Chapter 14) may contain `Dynamic`, `Let`, and `Const` at
module level. Module-level `Dynamic` is process-global mutable state and requires
the annotation `Shared Dynamic` to make the choice visible:

```vb
Module Telemetry
    Shared Dynamic eventsLogged As Integer   -- deliberate global
    Const Version = "0.1"
End Module
```

Prefer `Once` functions (Chapter 6) over shared state for lazily created
singletons.

## 3.5 Definite assignment

A local declared without initializer must be definitely assigned on every path
before first use; the compiler enforces this (`Late` variables excepted —
their check moves to runtime, §3.7). `Result` in a function must be
definitely assigned on every path that reaches the function's end (or the path
must `Return` a value / fail).

## 3.6 Attributes of objects

Attribute (field) declarations appear inside classes and structures with a
visibility modifier:

```vb
Class Account
    Private balance_ As Currency
    Private Let openedOn As Date = Today()
End Class
```

`Let` attributes are assignable only inside creation procedures (Chapter 8) and
are immutable afterward.

## 3.7 `Late` — deferred initialization

A `Dynamic` or attribute of attached type may be marked `Late` (Dart lineage) when
it must be initialized after its declaration — the two-phase-setup cases: forms
wiring controls, actors wiring handles, cyclic object graphs.

```vb
Class OrderForm
    Private Late WithEvents quantityBox As TextBox   -- wired in Make

    Public Sub Make()
        quantityBox = New TextBox()
    End Sub
End Class
```

- A `Late` variable is attached: its type is `T`, not `T?`, and no unwrapping
  is needed at use sites.
- The static definite-assignment rule (§3.5) is replaced by a **runtime
  check**: reading a `Late` variable before its first assignment is a runtime
  failure (`LateUnassigned`, naming the variable).
- `Late Let` allows exactly one assignment, enforced at runtime.
- `Late` is a checked escape hatch, not an unsafe one; prefer initializers and
  creation procedures where they suffice.

## 3.8 `<Close>` — scope-bound cleanup

A binding may carry the attribute `<Close>` after its name (Lua 5.4 lineage).
When the binding's scope exits — normally or by failure unwind — the runtime
calls `Close()` on the bound object. Multiple `<Close>` bindings close in
reverse declaration order.

```vb
Sub Export(path As String)
    Dynamic out <Close> = OpenWrite(path)
    out.WriteLine("id,total")
    ...
End Sub                                  -- out.Close() runs here, even on failure
```

- The object's type must conform to `Closeable` (a `Brave.Core` deferred class
  declaring `Sub Close()`).
- A `<Close>` binding is implicitly immutable (re-assignment is a compile-time
  error), so exactly the object it received is the object cleaned up.
- During failure unwind, `<Close>` cleanups run as their scope exits — before
  the enclosing routine's `Rescue` clause (Chapter 12), so a `Retry` re-enters
  the body with the resource released.
- A failure raised by `Close()` during unwind is recorded on the failure chain
  rather than replacing the original failure.
- `<Close>` is valid on locals (`Dynamic`/`Let`); attributes tie cleanup to object
  lifetime instead and are out of scope for this draft.
