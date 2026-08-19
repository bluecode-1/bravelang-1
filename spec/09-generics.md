# Chapter 9 — Generics

## 9.1 Declaring type parameters

Generic classes, structures, choices, and routines take type parameters with
the VB `Of` syntax:

```vb
Class Stack(Of T)
    Private items_ As List(Of T)

    Public Sub Push(ByVal item As T)
        Ensure Grew: Count = Old Count + 1
        ...
    End Sub

    Public Function Peek() As T
        Require NotEmpty: Count > 0
        Do
            Result = items_(Count - 1)
        End Function
End Class

Function FirstOf(Of T)(ByVal xs As Iterable(Of T)) As T?
```

Instantiation: `Dim s As New Stack(Of Integer)`. Routine type arguments are
inferred from the arguments where possible; explicit form is
`FirstOf(Of String)(names)`.

## 9.2 Constrained genericity

Constraints follow Eiffel's constrained genericity, written with `As`:

```vb
Class SortedList(Of T As Comparable(Of T))
Class Cache(Of K As {Hashable, Equatable(Of K)}, V)
Function Sum(Of T As Numeric)(ByVal xs As Iterable(Of T)) As T
```

A constraint is a class (usually deferred); the parameter may be used at that
type inside the body — including calling its contracted features, whose
contracts are monitored as usual. Multiple constraints are braced. A `New`
constraint (`T As {Shape, New}`) permits `New T.Make()`.

Unconstrained parameters conform only to `Any` (the root class) and support
`=` (identity/value per kind), `CStr`, and `HashCode`.

## 9.3 Variance

Declaration-site variance (Kotlin/C# lineage) on deferred classes and function
types:

```vb
Deferred Class Source(Of Out T)      ' covariant: Source(Of Circle) → Source(Of Shape)
    Deferred Function Next() As T?
End Class

Deferred Class Sink(Of In T)         ' contravariant: Sink(Of Shape) → Sink(Of Circle)
    Deferred Sub Put(ByVal item As T)
End Class
```

`Out` parameters may appear only in return/`Get` positions, `In` parameters
only in parameter positions; the compiler enforces this. Effective (creatable)
classes are invariant in their parameters.

## 9.4 Generics and contracts

Contracts in generic code are checked at the *instantiated* types, so a
`SortedList(Of T As Comparable(Of T))` inherits meaningful ordering guarantees
from `Comparable`'s own contract:

```vb
Deferred Class Comparable(Of T)
    Deferred Function CompareTo(ByVal other As T) As Integer
        Ensure
            Reflexive: (Me Is other) Implies Result = 0
        End Function
End Class
```

Deferred features may carry full contracts even without bodies — the contract
*is* the specification the effecting class must live up to (§7.5).
