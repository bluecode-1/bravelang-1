# Chapter 8 — Classes and Inheritance

## 8.1 Class declarations

```vb
[visibility] [Deferred | Frozen] Class Name [(Of TypeParams)]
    [Inherits clauses]
    [Creates clause]
    members...
    [Invariant block]
End Class
```

Members are attributes (Chapter 3, §3.6), routines (Chapter 6), properties
(§8.5), events (Chapter 11), and nested `Enum`/`Structure`/`Choice` types.

- **`Deferred Class`** — cannot be instantiated; may declare `Deferred`
  routines (signature and contract, no body). This is Eiffel's abstraction
  mechanism; a fully deferred class plays the role other languages give
  interfaces.
- **`Frozen Class`** — cannot be inherited.

## 8.2 Creation — the `Creates` clause

Objects are created by **named creation procedures** (Eiffel), which are
ordinary `Sub`s listed in the `Creates` clause:

```vb
Class Account
    Creates Make, MakeWithBalance

    Private balance_ Type Currency
    Private Let owner_ Type String

    Public Sub Make(owner Type String)
        Require Named: owner <> ""
        Do
            owner_ = owner
            balance_ = 0@
        End Sub

    Public Sub MakeWithBalance(owner Type String, opening Type Currency)
        Require NonNegative: opening >= 0@
        Do
            Make(owner)
            balance_ = opening
        End Sub
End Class

Variable a = New Account.MakeWithBalance("Ada", 100@)
Variable b = New Account("Grace")        -- sugar for New Account.Make("Grace")
Variable c Type New Account("Linus")       -- VB declare-and-create form
```

- If a class has no `Creates` clause, it gets an implicit public `Make()` with
  empty body, provided every attribute has a default or initializer.
- The class invariant is checked at the end of every creation procedure.
- A creation procedure must definitely assign every `Let` attribute.
- Creation procedures are callable later as ordinary routines **only** if also
  exported normally; by default they are creation-only.

## 8.3 Multiple inheritance

A class may inherit from **several** classes (Eiffel). Each parent gets its own
`Inherits` clause with optional adaptation subclauses:

```vb
Class Amphibian
    Inherits Car
        Rename Drive To DriveOnLand
        Redefine Describe
    Inherits Boat
        Rename Drive To DriveOnWater
        Prefer Hull                       -- resolve repeated-inheritance clash
    Creates Make

    Overrides Function Describe() Type String
        Result = Precursor(Car) & " / " & Precursor(Boat)
    End Function
End Class
```

- **`Rename Old To New`** gives an inherited feature a new name in this class,
  eliminating a clash or improving vocabulary. Clients of the parent type still
  call the parent name; dynamic binding maps it to the renamed feature.
- **`Redefine Name`** declares intent to override; the class must then provide
  the feature with the `Overrides` modifier. Overriding without `Redefine`
  listed is a compile-time error when multiple parents are involved (it keeps
  diamond resolution explicit); with a single parent, `Overrides` alone
  suffices.
- **`Prefer Name`** — under repeated inheritance (the same feature reaching the
  class along two paths), selects which parent's version this class exposes.
  Unresolved clashes are compile-time errors; there is no silent
  linearization.
- **`Precursor`** calls the parent version from an override; with multiple
  parents the parent is named: `Precursor(Car)(args)`.

Name clashes between *distinct* inherited features must be resolved by
`Rename`; identical features inherited twice along a diamond merge
automatically.

Attributes and state: each parent's attributes appear once per `Inherits`
clause; a diamond-shared ancestor's attributes are shared (virtual/repeated
inheritance is the only mode).

## 8.4 Overriding

- `Overridable` is **not** a keyword: every non-`Frozen` routine of a
  non-`Frozen` class may be redefined (Eiffel's open-by-default polymorphism).
  Mark routines `Frozen` to forbid redefinition.
- Overrides carry the `Overrides` modifier, must match signatures exactly
  (return type may covary), and interact with contracts per §7.5.
- `Deferred` routines must be effected (given bodies) before a class is
  creatable; otherwise the class must itself be `Deferred`.

## 8.5 Properties and uniform access

Properties look like VB, act like Eiffel: a client cannot tell whether `x.Total`
is an attribute or a computed property, and a library may change one into the
other without breaking source compatibility (**uniform access principle**).

```vb
Public Property Radius Type Double
    Get
        Result = radius_
    End Get
    Set(value Type Double)
        Require Positive: value > 0
        Do
            radius_ = value
        End Set
End Property

Public Property Name Type String = "unnamed"    -- auto-property with default
Public ReadOnly Property Area Type Double
    Get => 3.141592653589793 * radius_ ^ 2       -- expression-bodied getter
End Property
```

A `ReadOnly` computed property may collapse further to one line:

```vb
Public ReadOnly Property Area Type Double => 3.141592653589793 * radius_ ^ 2
```

- `Get` bodies are queries (CQS applies); `Set` bodies are commands and may
  carry `Require`/`Ensure`.
- Auto-properties generate a hidden backing attribute; `ReadOnly`
  auto-properties are settable only in creation procedures.
- Indexed properties are allowed: `Property Item(i Type Integer) Type T` with
  use-site `xs(i)`; a class may mark one indexed property `Default`ing is not
  supported (Chapter 0, §0.4) — indexing always goes through `Item`.

## 8.6 Visibility and selective export

| Modifier | Visible to |
|---|---|
| `Public` | everyone |
| `Friend` | the current project (VB) |
| `Private` | the declaring class only — **not** other instances' internals except via features exported to the class itself |
| `Public To A, B` | exactly the listed classes (and their descendants) — Eiffel selective export |

```vb
Public To AuditLog, Regulator Function LedgerLines() Type List(Of LedgerLine)
```

Selective export declares *architecture* in the code: the compiler enforces who
may couple to whom.

## 8.7 Extension modules

A `Module … Extends T` adds callable features to an existing type without
modifying it (Kotlin/C# lineage). Inside, `Me` denotes the receiver; extensions
may access only the public interface of `T`:

```vb
Module StringShouting Extends String
    Public Function Shouted() Type String
        Result = Me.ToUpper() & "!"
    End Function
End Module

PrintLine("brave".Shouted())    -- BRAVE!
```

Extensions are resolved statically, only when the defining module is imported;
they never override real members.

## 8.8 Equality

`=` / `<>` on class types defaults to identity, but a class may redefine
`Equals(other Type Same) Type Boolean` (with `Same` denoting the current class —
Eiffel's anchored typing in miniature); redefining `Equals` obliges redefining
`HashCode`. `Is` / `IsNot` remain identity always.
