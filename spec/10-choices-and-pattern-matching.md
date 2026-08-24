# Chapter 10 — Choice Types and Pattern Matching

## 10.1 `Choice` declarations

A `Choice` is an algebraic data type (Rust/F#/Haskell/Swift lineage): a closed
set of named variants, each with an optional payload, wearing VB block syntax:

```vb
Choice Shape
    Circle(radius Type Double)
    Rect(width Type Double, height Type Double)
    Point
End Choice

Choice Json
    JNull
    JBool(value Type Boolean)
    JNumber(value Type Double)
    JString(value Type String)
    JArray(items Type List(Of Json))
    JObject(fields Type Map(Of String, Json))
End Choice
```

- Variants are constructed by name: `Circle(2.0)`, `Shape.Point` (the type
  prefix is required only when ambiguous).
- A `Choice` is an expanded (value) type; payloads are stored inline where
  possible.
- Choices may be generic (`Choice Outcome(Of T, E)` — Chapter 12) and may
  declare functions (not subs — choices are immutable), properties, and an
  `Invariant` ranging over all variants.
- The variant set is closed: it cannot be extended outside the declaration.
  Open extension is what classes are for.

Two library choices are woven into the language:

```vb
Choice Maybe(Of T)      -- the type behind T?
    Some(value Type T)
    None                -- the value of the literal `Nothing`
End Choice

Choice Outcome(Of T, E) -- expected-failure results, Chapter 12
    Ok(value Type T)
    Err(reason Type E)
End Choice
```

## 10.2 `Select Match`

`Select Match` is `Select Case`'s structural sibling — same block shape, full
patterns:

```vb
Function Describe(s Type Shape) Type String
    Select Match s
        Case Circle(r) When r > 100
            Result = 'a huge circle'
        Case Circle(r)
            Result = 'a circle of radius ' & r
        Case Rect(w, h) When w = h
            Result = 'a ' & w & '×' & w & ' square'
        Case Rect(w, h)
            Result = 'a ' & w & '×' & h & ' rectangle'
        Case Point
            Result = 'a point'
    End Select
End Function
```

Arms are tested top to bottom; the first matching arm runs; there is no fall
through.

### Exhaustiveness

When the scrutinee is a `Choice`, an `Enum`, a `Boolean`, or an optional, the
compiler requires the arms to cover every case or include `Case Else`. Covering
all cases *without* `Case Else` is idiomatic: adding a variant then breaks every
match that must now decide, which is the point.

## 10.3 Patterns

| Pattern | Example | Matches |
|---|---|---|
| Literal | `Case 0`, `Case 'yes'`, `Case True` | equal values |
| Several | `Case 1, 2, 3` | any listed pattern |
| Range | `Case 1 To 9` | inclusive range (VB) |
| Comparison | `Case Is >= 10` | relational test (VB) |
| Wildcard | `Case Else` / `_` inside payloads | anything |
| Binding | `Case Circle(r)` | variant, binding payload fields positionally |
| Named-field | `Case Rect(width:=w, height:=0)` | payload by name |
| Nested | `Case JArray(List(JNumber(n)))` | patterns nest arbitrarily |
| Tuple | `Case (0, y)` | tuple destructuring |
| Type test | `Case c Type Circle` | runtime type test, binds typed name (for class hierarchies) |
| Nothing | `Case Nothing` / `Case Some(v)` | optionals |
| Guard | `… When cond` | additional boolean test over bound names |

Bindings are immutable (`Let` semantics) and scoped to their arm. A pattern
variable used twice in one pattern is a compile-time error (no implicit
equality joins); use a guard: `Case Rect(w, h) When w = h`.

## 10.4 `Select Match` as an expression

Where a value is expected, `Select Match` may be used in expression position
with `Into`-less arrow arms — each arm yields one expression and all arms must
unify:

```vb
Let label = Select Match code
                Case 200 : 'ok'
                Case 404 : 'missing'
                Case Is >= 500 : 'server error'
                Case Else : 'other'
            End Select
```

## 10.5 Destructuring statements

Irrefutable patterns may be used directly in declarations:

```vb
Variable (quotient, remainder) = DivMod(17, 5)
Let Rect(w, h) = boundingBox     -- compile-time error unless Rect is the only variant
```

Refutable destructuring must go through `Select Match` — Brave has no `if-let`;
the match block keeps the failure arm visible.
