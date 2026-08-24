# Chapter 12 — Error Handling

Brave separates two kinds of trouble and gives each its own machinery:

| Kind | Meaning | Mechanism |
|---|---|---|
| **Expected failure** | a foreseen outcome of a correct program (file missing, parse error, timeout) | `Outcome(Of T, E)` values + `Try` (Rust lineage) |
| **Exceptional failure** | a broken promise: contract violation, overflow, exhausted resource | failures + `Rescue`/`Retry` (Eiffel) |

`On Error GoTo` and `On Error Resume Next` do not exist.

## 12.1 Expected failures — `Outcome` and `Try`

Routines whose job can foreseeably not succeed return an `Outcome`:

```vb
Choice Outcome(Of T, E)
    Ok(value Type T)
    Err(reason Type E)
End Choice

Function ReadConfig(path Type String) Type Outcome(Of Config, IoError)
```

Consumption is by pattern matching, or by the **`Try` operator**, which
unwraps `Ok` and propagates `Err` to the caller (whose return type must be a
compatible `Outcome`):

```vb
Function LoadApp(dir Type String) Type Outcome(Of App, IoError)
    Variable cfg = Try ReadConfig(dir & '/app.toml')   -- Err returns immediately
    Variable theme = Try ReadConfig(dir & '/theme.toml')
    Result = Ok(App.Assemble(cfg, theme))
End Function
```

`Try` on a `T?` similarly propagates `Nothing` in a routine returning an
optional. Library combinators (`MapOk`, `OrDefault`, `OkOrFail`) round out the
vocabulary; `OkOrFail(outcome)` is the deliberate bridge that turns an expected
failure into an exceptional one.

## 12.2 Exceptional failures

A **failure** interrupts execution and unwinds until rescued. Failures arise
from:

- contract violations (Chapter 7) — with the caveat of §7.6 that the violating
  component itself cannot rescue them;
- runtime faults: integer overflow, invalid `CType`, exhausted memory,
  `OkOrFail` on an `Err`;
- the `Fail` statement: `Fail 'unreachable state ', s` — variadic like
  `PrintLine` (§4.5).

Failures are values of class `Failure` (with subclasses `PreconditionViolation`,
`ArithmeticFault`, …) but they are **not** part of routine signatures: Brave has
no checked-exception lists. The signature-level promise is the contract.

## 12.3 `Rescue` and `Retry`

A routine may end with a `Rescue` clause — Eiffel's discipline: the rescue code
either restores a stable state and **fails onward** (the default when the clause
ends), or repairs the situation and **retries the whole body**:

```vb
Function FetchQuote(symbol Type String) Type Quote
    Variable attempts Type Integer = 0
    Result = marketFeed.Request(symbol)          -- may fail
    Ensure
        Fresh: Result.Age < Seconds(5)
    Rescue
        attempts += 1
        If attempts <= 3 Then
            SleepFor Milliseconds(100 * attempts)
            Retry                                 -- re-run the body from the top
        End If
        -- falling off the end re-raises the failure to the caller
    End Function
```

Rules:

- `Rescue` runs with the failure bound to the implicit read-only variable
  `Reason Type Failure` (its class, message, and origin are inspectable).
- **`Retry`** restarts the body from its first statement. Local declarations
  are elaborated **once per call**: on `Retry`, existing bindings keep their
  current values and declaration initializers are not re-executed — that is
  how `attempts` counts across retries (Eiffel's rule, adapted to inline
  declarations). Without `Retry`, the routine fails and the same `Rescue`
  discipline applies to its caller.
- A routine that fails does **not** satisfy its postcondition, but its `Rescue`
  must leave the object's invariant true — the invariant is checked when a
  rescue clause completes without `Retry`. "Clean up or don't be seen."
- There is no `Catch`-and-continue inside a body: failure handling lives at
  routine granularity, keeping bodies linear and readable.

## 12.4 Choosing a lane

Guidance (normative for the standard library):

- If a caller could reasonably branch on it, return an `Outcome` (or `T?`).
- If it means the program is wrong or the world is broken, fail; let a
  supervisor (Chapter 13) or an outer `Rescue` decide policy.
- Never encode failures as magic values (`-1`, `''`); void safety and
  `Outcome` exist so that absence and failure are typed.

## 12.5 Failures crossing actors

A failure that unwinds past the top of an actor's message handler kills the
actor and notifies its supervisor (Chapter 13). Failures never silently cross
actor boundaries into unrelated call stacks.
