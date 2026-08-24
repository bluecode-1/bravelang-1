# Chapter 2 — Types

Brave is statically and nominally typed. Every expression has a type known at
compile time. There is no `Variant` and no implicit narrowing conversion.

## 2.1 Scalar types

| Type | Description | Literal examples |
|---|---|---|
| `Boolean` | `True` / `False` | `True` |
| `Byte` | 8-bit unsigned | `255` |
| `Integer` | **64-bit** signed integer (departure from VB6's 16-bit) | `42`, `&HFF` |
| `Single` | IEEE 754 binary32 | `1.5F` |
| `Double` | IEEE 754 binary64 | `3.14`, `6.02E23` |
| `Currency` | 128-bit decimal fixed point, 4 fractional digits, exact arithmetic (VB6 heritage, widened) | `19.99@` |
| `Char` | one Unicode scalar value | `'A'c` |
| `Date` | calendar date-time with time zone offset | `#2026-08-19#` |

Fixed-width interop types (`Int16`, `Int32`, `UInt64`, …) live in the standard
library namespace `Brave.Core.Interop`; they are ordinary structures.

Integer overflow is a **runtime failure** (it raises, it does not wrap); wrapping
arithmetic is provided by library routines (`WrapAdd`, …).

## 2.2 Strings

`String` is an immutable sequence of Unicode scalar values. String literals
are literal text — Brave has no interpolation (§4.5). Concatenation uses `&`,
which converts non-`String` operands with `CStr`; the `Print` family accepts
comma-separated parts (§4.5). Comparison with `=` / `<>` is ordinal; the `Like` operator performs VB-style
wildcard matching (`*`, `?`, `#`, `[a-z]`, `[!a-z]`):

```vb
If fileName Like 'report_####.pdf' Then ...
```

## 2.3 Void safety and optional types

Every type is **attached** by default: a value of type `String` is always a real
string, never `Nothing`. This is Eiffel's void-safety principle carried through
the whole language, with the surface syntax of modern optionals:

- `T?` is shorthand for the library type `Maybe(Of T)`; it holds either a value
  of `T` or `Nothing`.
- `Nothing` is assignable only to optional types.
- A `T?` cannot be used where `T` is expected. It must be unwrapped by:
  - pattern matching: `Select Match m … Case Some(v) … Case Nothing`;
  - the coalescing operator: `m ?? fallback`;
  - safe navigation: `m?.Length` (yields `Integer?`);
  - a **certified scope**: inside `If m IsNot Nothing Then`, the name `m`
    is re-typed as `T` when `m` is a local or `Let` binding (flow typing).

```vb
Function FindUser(id Type Integer) Type User?
Variable u = FindUser(7)
PrintLine u?.Name ?? '<unknown>'
If u IsNot Nothing Then
    u.Promote          -- u : User here, no unwrap needed
End If
```

`Is Nothing` / `IsNot Nothing` are the only tests; there is no null-permissive
mode. When an attached variable genuinely cannot be initialized at its
declaration (two-phase setup), mark it `Late` (§3.7): attachment is then
enforced by a runtime first-read check instead of the static rule.

## 2.4 Tuples

Tuples are anonymous structural types with optional element names:

```vb
Variable pair Type (Integer, String) = (42, 'answer')
Variable pt = (X:=3.0, Y:=4.0)          -- type (X Type Double, Y Type Double)
PrintLine pt.X
Variable (a, b) = pair                   -- destructuring declaration
```

Tuples are expanded (value) types, compared element-wise by `=`.

## 2.5 Structures (expanded types)

`Structure` declares an **expanded type** in the Eiffel sense: variables hold the
value itself, assignment copies, and identity comparison is not applicable.

```vb
Structure Point
    Public X Type Double
    Public Y Type Double

    Public Function DistanceTo(other Type Point) Type Double
        Result = Sqrt((X - other.X) ^ 2 + (Y - other.Y) ^ 2)
    End Function

    Invariant
        Finite: Not (IsNaN(X) Or IsNaN(Y))
End Structure
```

Structures may declare routines, properties, contracts, and invariants; they may
implement deferred classes (interfaces) but may not inherit classes and are
implicitly `Frozen`. Structures are immutable unless a field is declared
`Public Variable`; the convention is immutability.

## 2.6 Classes and reference semantics

`Class` types have reference semantics: variables hold references to objects,
`=` on class types is **identity** unless the class redefines `Equals`. `Is` /
`IsNot` always compare identity. Classes are specified in Chapter 8.

## 2.7 Enum types

Simple enumerations follow VB syntax; for variants with payloads see `Choice`
(Chapter 10).

```vb
Enum Color
    Red
    Green = 5
    Blue
End Enum
```

Enums are exhaustive in `Select Match` and do not implicitly convert to
`Integer` (use `CInt`).

## 2.8 Units of measure

Numeric types may be annotated with **units of measure** (F#/Ada lineage).
Units are erased at runtime; the checking is entirely static.

```vb
Unit Meter Symbol 'm'
Unit Second Symbol 's'
Unit Kilogram Symbol 'kg'
Unit Newton = Kilogram * Meter / Second ^ 2

Variable distance Type Double(Of Meter) = 100.0(Of Meter)
Variable elapsed Type Double(Of Second) = 9.58(Of Second)
Variable speed = distance / elapsed          -- Double(Of Meter/Second)

Variable wrong = distance + elapsed          -- compile-time error: unit mismatch
```

Rules:

- `*` and `/` combine units; `+`, `-`, comparisons require identical units.
- `^` with an integer literal exponent scales the unit.
- Unit-less literals combine with united values only via `*` and `/`.
- Conversion between units is explicit, through library-declared conversion
  factors: `Unit Mile = 1609.344 * Meter` enables `CUnit(Of Meter)(3.0(Of Mile))`.

## 2.9 Conversions

Implicit conversions exist only where value-preserving and total:
`Byte → Integer`, `Integer → Double` (with precision caveat diagnostics),
`Single → Double`, `T → T?`, and widening of tuples element-wise.

All other conversions are explicit, via the VB conversion functions:
`CInt`, `CByte`, `CDbl`, `CSng`, `CCur`, `CStr`, `CChar`, `CDate`, `CBool`, and
the checked downcast `CType(expr, T)`. Downcasts on class types yield `T?` via
`TryCast(expr, T)`; `CType` fails at runtime if the cast is invalid.

## 2.10 Type inference

Local declarations may omit the type when an initializer is present; the type is
inferred (Chapter 3). Inference never crosses routine boundaries: parameter and
return types must be written. This keeps signatures — and contracts — explicit.
