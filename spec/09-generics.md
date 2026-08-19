# Chapter 9 — Generics

## 9.1 Declaring type parameters

Generic classes, structures, choices, and routines take type parameters with
the VB `Of` syntax:

```vb
Class Stack(Of T)
    Private items_ Type List(Of T)

    Public Sub Push(item Type T)
        Ensure Grew: Count = Old Count + 1
        ...
    End Sub

    Public Function Peek() Type T
        Require NotEmpty: Count > 0
        Do
            Result = items_(Count - 1)
        End Function
End Class

Function FirstOf(Of T)(xs Type Iterable(Of T)) Type T?
```

Instantiation: `Variable s Type New Stack(Of Integer)`. Routine type arguments are
inferred from the arguments where possible; explicit form is
`FirstOf(Of String)(names)`.

## 9.2 Constrained genericity

Constraints follow Eiffel's constrained genericity, written with `Type`:

```vb
Class SortedList(Of T Type Comparable(Of T))
Class Cache(Of K Type {Hashable, Equatable(Of K)}, V)
Function Sum(Of T Type Numeric)(xs Type Iterable(Of T)) Type T
```

A constraint is a class (usually deferred); the parameter may be used at that
type inside the body — including calling its contracted features, whose
contracts are monitored as usual. Multiple constraints are braced. A `New`
constraint (`T Type {Shape, New}`) permits `New T.Make()`.

Unconstrained parameters conform only to `Any` (the root class) and support
`=` (identity/value per kind), `CStr`, and `HashCode`.

## 9.3 Variance

Declaration-site variance (Kotlin/C# lineage) on deferred classes and function
types:

```vb
Deferred Class Source(Of Out T)      -- covariant: Source(Of Circle) → Source(Of Shape)
    Deferred Function Next() Type T?
End Class

Deferred Class Sink(Of In T)         -- contravariant: Sink(Of Shape) → Sink(Of Circle)
    Deferred Sub Put(item Type T)
End Class
```

`Out` parameters may appear only in return/`Get` positions, `In` parameters
only in parameter positions; the compiler enforces this. Effective (creatable)
classes are invariant in their parameters.

## 9.4 Generics and contracts

Contracts in generic code are checked at the *instantiated* types, so a
`SortedList(Of T Type Comparable(Of T))` inherits meaningful ordering guarantees
from `Comparable`'s own contract:

```vb
Deferred Class Comparable(Of T)
    Deferred Function CompareTo(other Type T) Type Integer
        Ensure
            Reflexive: (Me Is other) Implies Result = 0
        End Function
End Class
```

Deferred features may carry full contracts even without bodies — the contract
*is* the specification the effecting class must live up to (§7.5).
