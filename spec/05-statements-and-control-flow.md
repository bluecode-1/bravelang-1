# Chapter 5 — Statements and Control Flow

## 5.1 Assignment and calls

```vb
x = expr            -- assignment
x += 1              -- compound assignment: += -= *= /= &=
DoWork a, b:=2      -- command-style Sub call (idiomatic in statement position)
DoWork(a, b:=2)     -- parenthesized form: the same call
Refresh             -- parameterless call: bare name
```

**Command style** (VB 5/6 heritage — `MsgBox "Hello", vbOKOnly`): in statement
position, a `Sub` call takes its arguments without parentheses; a bare name
calls a parameterless `Sub`. `RaiseEvent` and `Send` statements share the
form. Command style exists only in statement position — a call whose value is
used (function calls, pipeline stages, arguments inside another call) always
parenthesizes. The parenthesized statement form remains legal and means
exactly the same thing: unlike VB6, parentheses never change passing
semantics, because `Copy` parameters are read-only either way. `brave fmt`
prefers command style for statement calls.

`Call` is accepted before a call statement for VB nostalgia and does nothing.

## 5.2 `If` statements

```vb
If score >= 90 Then
    grade = 'A'
ElseIf score >= 80 Then
    grade = 'B'
Else
    grade = 'C'
End If

If ready Then Start                    -- single-line form
If ready Then Start Else Warn        -- single-line with Else
```

## 5.3 `Select Case`

Classic VB dispatch on a value, with ranges and comparisons:

```vb
Select Case httpStatus
    Case 200, 201, 204
        Proceed
    Case 300 To 399
        FollowRedirect
    Case Is >= 500
        RetryLater
    Case Else
        Fail
End Select
```

`Select Case` arms do not fall through. For destructuring and type patterns, use
`Select Match` (Chapter 10) — `Select Case` is its value-only subset and shares
its semantics.

## 5.4 Loops

### `For … Next`

```vb
For i = 1 To 10 Step 2
    PrintLine i
Next
```

The loop variable is implicitly declared, scoped to the loop, and immutable
inside the body. `Step` may be negative; bounds are evaluated once.

### `For Each … Next`

```vb
For Each order In orders
    Process order
Next
```

Iterates anything conforming to `Iterable(Of T)` (Chapter 15).

### `Do … Loop`

All four VB forms are kept:

```vb
Do While HasWork : ... : Loop
Do Until queue.IsEmpty : ... : Loop
Do : ... : Loop While Retryable
Do : ... : Loop Until done
```

An unconditional `Do : … : Loop` must contain a reachable `Exit Do` or the
compiler warns of a non-terminating loop.

### Loop contracts (Eiffel)

Any loop body may open with `Invariant` and `Decreases` clauses. The invariant
is checked before each iteration and after the last; `Decreases` names an
integer expression that must be non-negative and strictly decrease every
iteration — a machine-checked termination argument.

```vb
Do Until lo > hi
    Invariant Bounded: lo >= 0 AndAlso hi < items.Count
    Invariant Ordered: target >= items(lo) Implies found = False
    Decreases hi - lo
    Variable mid = (lo + hi) \ 2
    ...
Loop
```

Monitoring of loop contracts follows the assertion levels of Chapter 7.

## 5.5 `Exit`, `Continue`, `Return`

- `Exit For`, `Exit Do`, `Exit Select` leave the nearest enclosing construct.
- `Exit Sub`, `Exit Function` leave the routine (`Exit Function` requires
  `Result` already assigned).
- `Continue For`, `Continue Do` start the next iteration.
- `Return` leaves a `Sub`; `Return expr` in a function assigns `Result` and
  leaves. `Return` and `Result =` may be mixed freely.

## 5.6 `With` blocks

VB's `With` abbreviates repeated access to one target; the target is evaluated
once:

```vb
With invoice.Header
    .Number = NextNumber
    .IssuedOn = Today
    .Currency = 'EUR'
End With
```

`With` targets must be attached (not `T?`). Nested `With` blocks shadow the
leading-dot meaning; the inner target wins.

## 5.7 `Check` statements

`Check` asserts a condition mid-body (Eiffel). It participates in assertion
monitoring (Chapter 7) and in flow typing (a checked `IsNot Nothing` certifies
attachment):

```vb
Check StillSorted: IsSorted(items)
```

## 5.8 Failure statements

`Fail` raises a failure (Chapter 12); its comma-separated arguments are
joined like `PrintLine`'s (§4.5). `Check False` is equivalent but `Fail`
carries a message and is never compiled out.
