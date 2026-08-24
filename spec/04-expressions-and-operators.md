# Chapter 4 — Expressions and Operators

## 4.1 Operator table

From highest to lowest precedence:

| Level | Operators | Notes |
|---|---|---|
| 1 | `.` `?.` `(…)` call/index | postfix |
| 2 | `New` `AddressOf` `Try` `Await` | prefix |
| 3 | `^` | exponentiation, right-associative (VB) |
| 4 | unary `-` `+` | |
| 5 | `*` `/` | |
| 6 | `\` | integer division (VB) |
| 7 | `Mod` | remainder (VB) |
| 8 | `+` `-` | |
| 9 | `&` | string concatenation; converts non-`String` operands via `CStr` (VB6) — never numeric |
| 10 | `|>` | pipeline, left-associative |
| 11 | `To` | range construction (`1 To 10`) |
| 12 | `=` `<>` `<` `<=` `>` `>=` `Like` `Is` `IsNot` | comparison; non-associative |
| 13 | `Not` | |
| 14 | `And` `AndAlso` | `AndAlso` short-circuits (Eiffel `and then`) |
| 15 | `Or` `OrElse` `Xor` | `OrElse` short-circuits (Eiffel `or else`) |
| 16 | `??` | nothing-coalescing, right-associative |
| 17 | `Implies` | boolean implication (Eiffel), right-associative |

`a Implies b` equals `(Not a) OrElse b` and exists chiefly for contracts:

```vb
Ensure Registered: wasNew Implies Contains(item)
```

`And`/`Or` on `Boolean` always evaluate both operands (useful when both sides
have contracts worth checking in debug builds); `AndAlso`/`OrElse` short-circuit
and are required when the right operand is only defined under the left
(`x <> 0 AndAlso 1 / x > limit`).

## 4.2 The conditional expression

`If(condition, thenValue, elseValue)` is an expression; only the selected branch
is evaluated. Both branches must unify to one type.

## 4.3 The pipeline operator

`x |> F(a, b)` rewrites to `F(x, a, b)`: the left operand is passed as the
**first argument** (F#/Elixir lineage). `x |> F` with no argument list rewrites
to `F(x)`.

```vb
Variable report = LoadOrders('2026-08')
    |> Filter(Function(o) o.Total > 100@)
    |> SortBy(Function(o) o.Total)
    |> Map(Function(o) o.Id & ': ' & o.Total)
    |> JoinLines
```

Pipelines read top-to-bottom and are the idiomatic alternative to nested calls.
A pipeline stage may be a routine reference (`|> AddressOf Normalize`), which is
equivalent to naming the routine directly.

## 4.4 Lambdas and routine references

Lambda expressions use VB.NET-flavored syntax:

```vb
Variable double_ = Function(x Type Integer) x * 2          -- expression lambda
Variable log = Sub(msg Type String) PrintLine '[log] ' & msg

Variable clamp = Function(x Type Double) Type Double          -- block lambda
                If x < 0 Then Return 0
                Result = Min(x, 1.0)
            End Function
```

Parameter types may be omitted when the target type determines them. Lambdas
close over variables by reference; capturing a `Variable` loop variable captures the
per-iteration instance.

`AddressOf RoutineName` yields a routine value (VB heritage); its type is a
`Function(…) Type …` or `Sub(…)` signature type.

Note that `=>` is not a lambda arrow: it introduces expression bodies of
*declared* routines and getters (§6.1, §8.5). Lambdas always use the
`Function(…)` / `Sub(…)` forms above.

Function types are written `Function(Of Integer, Integer) Type Boolean` and
`Sub(Of String)` in type position.

## 4.5 Building strings: the `Print` family, `&`, and `Format`

Brave has **no string interpolation**. Strings are literal text; values meet
text in two ways.

**Comma lists.** The console family — `Print`, `PrintLine`, and `Fail` (plus
`Write`/`WriteLine` in `Brave.Io`) — is variadic: each argument is converted
with `CStr` and the pieces are joined with **no inserted separator** (a
deliberate departure from classic BASIC's comma-means-print-zones):

```vb
PrintLine 'Total: ', Format(balance, 'F2'), ' as of ', Today
Fail 'unreachable state ', s
```

**The coercing `&`.** For string *values*, the concatenation operator converts
non-`String` operands with `CStr` — exactly VB6's `&`:

```vb
Variable msg = 'only ' & remaining_ & ' left'     -- & coerces, VB6-style
```

Because `&` never means numeric addition (that is `+`), the coercion is
unambiguous. It also stops at void safety: an optional (`T?`) operand is a
compile-time error — `Nothing` has no honest string form — so unwrap first,
e.g. `'user: ' & (name ?? '<none>')`. The same rule applies to the `Print`
family's comma lists.

**Formatting** goes through the library: `Format(value, spec)` with the
standard specifiers (`F2`, `N0`, `yyyy-MM-dd`, …):

```vb
Variable line = Format(Today, 'yyyy-MM-dd') & ': ' & Format(total, 'N0')
```

## 4.6 Safe navigation and coalescing

- `a?.B` — if `a` is `Nothing`, the whole expression is `Nothing`; otherwise it
  is `a.B` lifted into an optional. Chains short-circuit: `a?.B?.C`.
- `a ?? b` — `a` if it is not `Nothing`, else `b`. If `b : T`, the result is `T`
  (the unwrap point); if `b : T?`, the result stays optional.
- `a?.M(x)` invokes only when attached; if `M` is a `Sub`, the expression is a
  statement and does nothing when `a` is `Nothing`.

## 4.7 Object construction

`New` invokes a creation procedure (Chapter 8):

```vb
Variable a = New Account.MakeWithBalance(100@)   -- named creator
Variable b = New Account(100@)                   -- sugar: creator named Make
Variable p = New Point With {.X = 1.0, .Y = 2.0} -- member-init on structures
```

## 4.8 Named and omitted arguments

Arguments may be passed by name with `:=` (VB heritage); named arguments may
follow positional ones and may appear in any order among themselves:

```vb
Draw shape, color:=Color.Red, thickness:=2
```

`Optional` parameters (Chapter 6) may be omitted; there is no `IsMissing` — an
omitted optional takes its declared default.

## 4.9 Range expressions

`lo To hi` constructs an inclusive `Range` value usable in `For Each`, slicing,
and `Case` patterns:

```vb
For Each i In 1 To 10
Variable head = items(0 To 4)
```

## 4.10 Query nothing: expression-oriented notes

`Select Match` (Chapter 10) and `If(...)` are the expression forms of branching;
Brave has no statement-as-expression rule beyond these. Assignment is a
statement, never an expression, so `If a = b Then` is unambiguous (VB heritage).
