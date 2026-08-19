# Chapter 6 — Procedures

Brave has two kinds of routines, and the distinction carries meaning
(Eiffel's Command–Query Separation, §6.6):

- **`Sub`** — a *command*: performs an effect, returns nothing.
- **`Function`** — a *query*: computes a value, observably effect-free.

## 6.1 Declaration shape

```vb
[visibility] [modifiers] Sub Name[(parameters)]
    [Require ...]
    [Do]
    body
    [Ensure ...]
    [Rescue ...]
End Sub

[visibility] [modifiers] Function Name[(parameters)] Type ReturnType
    ...same clause order...
End Function
```

Clause order is fixed: `Require`, body, `Ensure`, `Rescue`. If a `Require`
clause is present, the body **must** be introduced by the keyword `Do` on its
own line (so the contract reads as a distinct block, Eiffel-style). Without
`Require`, the body follows the header directly, as in VB.

Modifiers: `Deferred`, `Frozen`, `Overrides`, `Once`, `Impure` (§6.6),
`Receive` (actors, Chapter 13).

### Parameterless routines

A routine with no parameters is declared **without parentheses** and called
without them too:

```vb
Public Function Balance Type Currency => balance_
Once Function AppConfig Type Configuration
    Result = Configuration.LoadFrom("app.toml")
End Function

Variable b = account.Balance        -- call — indistinguishable from an attribute
Refresh                             -- parameterless Sub call
```

Empty parentheses remain legal and mean the same thing; `brave fmt` removes
them. For queries this completes Eiffel's uniform access principle (§8.5):
attribute, property, and parameterless function cannot be told apart at use
sites, so a library may move between them freely. A routine *value* (as
opposed to a call) still requires `AddressOf` (§4.4), so bare names are never
ambiguous.

### Expression bodies

A routine whose body is a single expression may use the `=>` form (Dart
lineage) instead of a block:

```vb
Function Twice(x Type Integer) Type Integer => x * 2
Sub Log(msg Type String) => PrintLine("[app] " & msg)
```

For a function, the expression is `Result`; for a sub, it must be a single
call. The `=>` form admits no `Require`/`Ensure`/`Rescue`/`Example` clauses —
a routine that carries contracts uses the block form. Property getters have a
matching short form (§8.5).

## 6.2 Parameters

```vb
Sub Draw(shape Type Shape,
         Alias surface Type Canvas,
         Optional thickness Type Integer = 1,
         ParamArray layers Type Array(Of Layer))
```

- **`Copy`** (the default — VB's `ByVal`, renamed) passes a copy of the
  reference or value. Parameters are **read-only** inside the body — Brave
  drops VB6's mutable value parameters; declare a local to modify a copy.
  Since `Copy` is the default, it is normally omitted; write it only where the
  contrast with a neighboring `Alias` aids readability.
- **`Alias`** (VB's `ByRef`, renamed to say what it does) passes an alias;
  assignment to the parameter is visible to the caller. `Alias` is disallowed
  on functions (a query must not mutate its arguments) and disallowed for
  properties and event arguments.
- **`Optional`** parameters carry a compile-time-evaluable default and must
  trail required ones. There is no `IsMissing`.
- **`ParamArray`** collects trailing arguments into an `Array(Of T)`; it must be
  last and cannot be `Alias` or `Optional`.

## 6.3 `Result` and `Return`

Inside a function, the implicit variable `Result` has the return type,
starts definitely-unassigned, and holds the value returned when control reaches
`End Function` (Eiffel). `Return expr` assigns `Result` and exits. VB6's
assign-to-function-name form is **not** supported.

```vb
Function Max3(a Type Integer, b Type Integer, c Type Integer) Type Integer
    Result = a
    If b > Result Then Result = b
    If c > Result Then Result = c
End Function
```

## 6.4 `Once` routines

A routine marked `Once` executes its body at most once per process; subsequent
calls return the recorded `Result` (functions) or do nothing (subs). This is
Eiffel's initialization idiom, replacing most global state:

```vb
Once Function AppConfig Type Configuration
    Result = Configuration.LoadFrom("app.toml")
End Function
```

`Once(Thread)` scopes the "once" per thread; `Once(Object)` per instance.
A `Once` function must not depend on its arguments (taking parameters is a
compile-time error). Recursive re-entry during first execution is a runtime
failure.

## 6.5 `Static` locals

A `Sub` may declare `Static` locals that persist across calls (VB heritage):

```vb
Sub Tick
    Static calls Type Integer
    calls += 1
    If calls Mod 100 = 0 Then PrintLine("&(calls) ticks")
End Sub
```

`Static` is disallowed in functions (it would hide state behind a query) and in
`Receive` handlers (actors own their state explicitly).

## 6.6 Command–Query Separation (CQS)

The compiler enforces that a **function** produces no observable effect:

- it may not assign to attributes of any object, toolbox-level state, or
  `Alias` parameters (it has none);
- it may call other functions freely, and `Sub`s only on objects it created
  itself during this call (local novelty rule — building a list with `.Add` is
  fine);
- it may not `RaiseEvent`, `Send`, or perform I/O through effectful library
  routines.

Functions marked **`Impure`** opt out (for caching, logging, instrumentation);
`Impure` is contagious in signatures and visible in documentation, so the escape
hatch is honest. Contract expressions (Chapter 7) may call only pure functions —
`Impure` functions are banned from `Require`/`Ensure`/`Invariant`/`Check`.

The payoff: any query can be called while debugging, in a contract, or in a
`brave prove` run without changing program behavior.

## 6.7 Overloading

Routines may be overloaded on arity and parameter types within a scope.
Overloads must not differ only in `Copy`/`Alias`, only in return type, or only
in optional-parameter defaults. Resolution prefers exact type matches, then
widening; ambiguity is a compile-time error.

## 6.8 The `Purpose` clause

Any routine may carry a one-line machine-readable summary that tooling surfaces
in completion lists and that `brave prove` prints in reports:

```vb
Function Median(xs Type List(Of Double)) Type Double
    Purpose "The middle value of a sorted copy of xs."
    Require NotEmpty: xs.Count > 0
    Do
        ...
    End Function
```

`Purpose` is Brave-original: a contract for humans, positioned with the
contracts for machines.
