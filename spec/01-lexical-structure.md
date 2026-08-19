# Chapter 1 — Lexical Structure

## 1.1 Source text

A Brave source file is a sequence of Unicode characters encoded as UTF-8. A file
contains a sequence of **logical lines**; a logical line holds one statement,
unless statements are joined with `:` or a statement spans physical lines via
continuation (§1.3).

## 1.2 Case insensitivity

Keywords and identifiers are **case-insensitive**: `PrintLine`, `printline`, and
`PRINTLINE` name the same entity. Tooling must preserve the case used at the
*declaration* site and should automatically re-case all uses to match it (as the
VB 5/6 editor did). Two declarations in the same scope whose names differ only in
case are a compile-time error.

## 1.3 Line joining and splitting

- Continuation is **implicit** after a comma, an opening bracket, a binary
  operator, `|>`, `:=`, or `=>`. There is no continuation character: VB6's
  trailing `_` is retired (Chapter 0, §0.4), and `_` is simply an identifier
  and digit-grouping character. A statement ends at the first line break where
  the construct is grammatically complete:

  ```vb
  Variable total = orders
      |> Filter(Function(o) o.Paid)
      |> Map(Function(o) o.Amount)
      |> Sum
  ```

- The colon `:` separates multiple statements on one line: `count = 0 : done = False`.

## 1.4 Comments

- `--` begins a comment that runs to end of line (Lua's marker, equally at home
  in Ada and Haskell). `Rem` is accepted as a synonym at the start of a
  statement (VB heritage).
- `---` begins a **documentation comment** attached to the following
  declaration (the LuaDoc convention). Doc comments use Markdown; the first
  paragraph is the summary.

```vb
--- Withdraws `amount` from the account.
--- Fails the `Sufficient` precondition when funds are lacking.
Public Sub Withdraw(amount Type Currency)
```

There are no block comments. Note one spacing rule: `a - -b` negates twice,
while `a --b` starts a comment — the formatter keeps the space. (Brave has no
`--` decrement operator, so no other ambiguity exists.)

## 1.5 Identifiers

```
Identifier ::= (Letter | "_") { Letter | Digit | "_" }
```

Letters include Unicode letters. Identifiers must not be keywords; a keyword may
be used as an identifier by escaping it in square brackets: `[Choice]`, `[End]`
(useful for interop). VB6-style type-declaration sigils (`%`, `&`, `!`, `#`, `$`)
are **not** part of identifiers.

Conventions (warnings, not errors): types, routines, properties, and events in
`PascalCase`; locals and parameters in `camelCase`; private attributes with a
trailing underscore (`balance_`); contract tags in `PascalCase`.

## 1.6 Keywords

The reserved words of Brave 0.1:

```
Actor      AddressOf  Alias      And        AndAlso    Attach     Await
Case       Check      Child      Choice     Class      Const      Copy
Creates    Currency   Decreases  Deferred   Detach     Do         Each
Else       ElseIf     End        Ensure     Enum       Event      Exit
Extends    Fail       False      For        Friend     Frozen     Function
Get        Handles    If         Implies    Imports    Impure     In
Inherits   Into       Invariant  Is         IsNot      Late       Let
Like       Loop       Match      Me         Mod        Namespace  New
Next       Not        Nothing    Of         Old        Once       Optional
Or         OrElse     Out        Overrides  ParamArray Precursor  Prefer
Private    Program    Property   Public     Purpose    RaiseEvent ReadOnly
Receive    Redefine   Rem        Rename     Require    Rescue     Result
Retry      Return     Select     Send       Set        Shared     Spawn
Static     Step       Strategy   Structure  Sub        Supervisor Then
To         Toolbox    True       Try        Type       Unit       Until
Variable   When       While      With       WithEvents Xor
```

`Result`, `Me`, `Old`, and `Precursor` are context-sensitive: they are reserved
only inside routine bodies and contract clauses. `Close` is not a keyword at
all — it is recognized only inside a `<…>` binding attribute (§3.8).

## 1.7 Literals

| Kind | Examples | Notes |
|---|---|---|
| Integer | `42`, `1_000_000`, `&HFF`, `&O17`, `&B1010` | `_` grouping allowed; `&H`/`&O`/`&B` prefixes (hex/octal/binary, VB heritage) |
| Floating | `3.14`, `6.02E23`, `1.5F` | `F` suffix for `Single`, default `Double` |
| Currency | `19.99@`, `0@` | `@` suffix (VB6's currency sigil, kept as a literal suffix) |
| Boolean | `True`, `False` | |
| Char | `'A'c` | `c` suffix on a one-character string |
| String | `'total: &(n * price:F2)'` | **interpolating**: `&(expr[:format])` holes; `&&(` for a literal `&(`; doubled `''` escapes an apostrophe (`'it''s'`); no backslash escapes |
| Raw string | `'''multi-line, verbatim'''` | triple-quoted, may span lines; **not** interpolating — `&(` stays literal |
| Date | `#2026-08-19#`, `#2026-08-19 14:30:00#` | VB `#…#` brackets with ISO 8601 content |
| Nothing | `Nothing` | typed only as `T?` (Chapter 2) |

Numeric literals may carry a **unit annotation**: `9.81(Of Meter/Second^2)`
(Chapter 2, §2.8).

## 1.8 Operators and punctuation

```
+  -  *  /  \  Mod  ^  &  =  <>  <  <=  >  >=  Like
And Or Not Xor AndAlso OrElse Implies Is IsNot
|>  ?.  ??  ?  .  ,  :  :=  =>  (  )  {  }
```

`=` is assignment in statement position and equality in expression position;
there is no separate `==` (VB heritage). Compound assignment `+=`, `-=`, `*=`,
`/=`, `&=` is available in statement position.

## 1.9 Conditional compilation

VB-style compile-time directives, evaluated against build configuration constants
(Chapter 14):

```vb
#If Debug Then
    PrintLine 'checking invariants aggressively'
#ElseIf Trace Then
    ...
#End If
#Const FeatureFlag = True
```

Directives must appear at the start of a logical line and nest freely with the
surrounding syntax only at statement or declaration boundaries.
