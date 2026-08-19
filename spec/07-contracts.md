# Chapter 7 — Contracts

Design by Contract is Brave's central inheritance from Eiffel: a routine's
signature says *how* to call it; its contract says *when* a call is legitimate
and *what* the caller may rely on afterward. Contracts are executable
documentation, runtime checks, and test oracles at once.

## 7.1 Assertion clauses

An **assertion clause** is an optional `Tag:` followed by a `Boolean`
expression. Tags name the obligation and appear in failure messages and
documentation; they should always be written.

```vb
Require
    NonEmpty: Not queue.IsEmpty
    Acceptable: priority >= 0 AndAlso priority <= 9
```

Multiple clauses are conjoined; they are evaluated in order, and evaluation
stops at the first false clause (so later clauses may rely on earlier ones:
`Attached: item IsNot Nothing` then `Named: item.Name <> ""`).

Contract expressions must be **pure**: they may call only non-`Impure`
functions (§6.6). This guarantees that enabling or disabling monitoring cannot
change program behavior.

## 7.2 Preconditions — `Require`

`Require` states the caller's obligations. A false precondition is a bug **in
the caller**; the runtime raises a `PreconditionViolation` naming the tag.

```vb
Public Sub Withdraw(ByVal amount As Currency)
    Require
        Positive: amount > 0@
        Sufficient: amount <= balance_
    Do
        balance_ -= amount
    End Sub
```

## 7.3 Postconditions — `Ensure` and `Old`

`Ensure` states the routine's promise, checked when the body completes
normally. A false postcondition is a bug **in the routine**
(`PostconditionViolation`).

Inside `Ensure`, the operator **`Old expr`** denotes the value `expr` had on
entry (captured before the body runs; `Old` may only appear in `Ensure`):

```vb
    Ensure
        Debited: balance_ = Old balance_ - amount
        OthersUntouched: owner_ = Old owner_
```

In a function's `Ensure`, `Result` names the value being returned.

## 7.4 Class invariants — `Invariant`

A class or structure may declare one `Invariant` block, conventionally last in
the class body. The invariant must hold whenever an object is **externally
observable**: after every creation procedure and before and after every
qualified public call. It may be temporarily violated inside a routine or
during unqualified (self) calls.

```vb
Class Account
    ...
    Invariant
        NeverOverdrawn: balance_ >= 0@
        OwnerNamed: owner_ <> ""
End Class
```

Loops carry their own `Invariant` / `Decreases` clauses (Chapter 5, §5.4);
`Check` asserts mid-body (Chapter 5, §5.7).

## 7.5 Contracts and inheritance

A redefined routine may only **weaken the precondition** and **strengthen the
postcondition** (behavioral subtyping). Brave uses Eiffel's mechanism with
Brave spelling:

```vb
Overrides Function Parse(ByVal s As String) As Ast
    Require Else                      ' OR-ed with the inherited Require
        AlsoAcceptsEmpty: s = ""
    Do
        ...
    Ensure Then                       ' AND-ed with the inherited Ensure
        Positioned: Result.Span.Start = 0
    End Function
```

A plain `Require` on an overriding routine is a compile-time error — the
redefinition must acknowledge the inherited contract with `Require Else` /
`Ensure Then` (or state no clause and inherit it unchanged). Invariants
accumulate down the inheritance chain.

## 7.6 Assertion monitoring

Monitoring is configured per build configuration (Chapter 14), never in source:

| Level | Checks |
|---|---|
| `none` | nothing (contracts remain documentation) |
| `require` | preconditions only — the recommended release floor |
| `ensure` | + postconditions |
| `invariant` | + class invariants |
| `all` | + `Check`, loop invariants, `Decreases` |

Defaults: `debug` builds use `all`; `release` builds use `require`. While a
contract expression is being evaluated, monitoring is suspended (no recursive
checking).

A violated assertion raises a failure (Chapter 12) carrying the tag, the clause
source text, the routine, and — for `Ensure` — the `Old` values involved. Unlike
ordinary failures, contract violations are not catchable by the violating
component: only an outer supervisor or the runtime may observe them
(you fix bugs, you don't handle them).

## 7.7 Contract-backed testing — `Example` and `brave prove`

*The novel synthesis of this chapter (QuickCheck lineage × Eiffel AutoTest).*

Any routine may carry `Example` clauses between the contract and `Do` — concrete,
named sample calls with expected results:

```vb
Function Clamp(ByVal x As Double, ByVal lo As Double, ByVal hi As Double) As Double
    Require Ordered: lo <= hi
    Example Inside: Clamp(5, 0, 10) = 5
    Example Below: Clamp(-1, 0, 10) = 0
    Do
        Result = Max(lo, Min(x, hi))
    Ensure
        Bounded: Result >= lo AndAlso Result <= hi
        Stable: (x >= lo AndAlso x <= hi) Implies Result = x
    End Function
```

- `brave test` runs every `Example` as a unit test.
- `brave prove` additionally **generates inputs**: for each public routine it
  synthesizes arguments satisfying `Require` (using type information, ranges in
  the precondition, and shrinking on failure) and checks `Ensure` and the class
  invariant. A counterexample is reported as a ready-to-paste `Example` clause.

`Example` clauses are compiled out of normal builds; they are contracts aimed at
the test runner. Routines whose contracts mention `Impure` state cannot be
proved and are reported as *unprovable* rather than silently skipped.
