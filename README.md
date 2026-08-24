# Brave

**Brave** is a statically typed, contract-first, event-driven programming language.
Its design draws deliberately, in equal measure, from three sources:

| Third | Source | What it contributes |
|-------|--------|---------------------|
| 1/3 | **Visual Basic 5/6** | The surface: readable keyword syntax, `Sub`/`Function`/`End` blocks, case-insensitivity, events (`Event`, `RaiseEvent`, `WithEvents`), properties, `Select Case`, `With`, named arguments, `Copy`/`Alias` parameter modes (`ByVal`/`ByRef` renamed), command-style calls (`PrintLine 'hi'`), variadic `Print` lists with a coercing `&`, rapid-application-development spirit |
| 1/3 | **Eiffel** | The backbone: Design by Contract (`Require`/`Ensure`/`Invariant`/`Check`/`Old`), Command–Query Separation, multiple inheritance with `Rename`/`Redefine`, `Deferred`/`Frozen` features, `Once` routines, `Rescue`/`Retry`, void safety, selective export |
| 1/3 | **Modern languages** (Rust, F#, Erlang/Elixir, Kotlin, Swift, Ada, C#, Haskell — *deliberately excluding Python, C, and Java*) | The edge: `Choice` algebraic data types, `Select Match` pattern matching, non-nullable types with `?`/`?.`/`??`, the pipeline operator `\|>`, actor-based concurrency with supervision, `Outcome`/`Try` error propagation, units of measure, type inference, contract-backed property testing, `--` comments (Lua), `=>` expression bodies and `Late` (Dart), `<Close>` scope-bound cleanup (Lua 5.4), `Program` entry blocks (Pascal) |

A taste:

```vb
Class Account
    Private balance_ Type Currency

    Creates Make

    Public Sub Make(opening Type Currency)
        Require NonNegative: opening >= 0@
        Do
            balance_ = opening
        End Sub

    Public Sub Deposit(amount Type Currency)
        Require Positive: amount > 0@
        Do
            balance_ = balance_ + amount
        Ensure
            Grew: balance_ = Old balance_ + amount
        End Sub

    Public Function Balance Type Currency => balance_

    Invariant
        NeverOverdrawn: balance_ >= 0@
End Class
```

## Specification

The language specification lives in [`spec/`](spec/):

| Chapter | Contents |
|---------|----------|
| [00 – Overview](spec/00-overview.md) | Design goals, influences, guided tour, departures |
| [01 – Lexical Structure](spec/01-lexical-structure.md) | Tokens, literals, comments, case rules |
| [02 – Types](spec/02-types.md) | Scalars, strings, optionals, tuples, structures, units of measure |
| [03 – Declarations & Scope](spec/03-declarations-and-scope.md) | `Variable`, `Let`, `Const`, inference, scoping |
| [04 – Expressions & Operators](spec/04-expressions-and-operators.md) | Operators, precedence, pipeline, lambdas, string building |
| [05 – Statements & Control Flow](spec/05-statements-and-control-flow.md) | `If`, `Select`, loops with invariants, `With` |
| [06 – Procedures](spec/06-procedures.md) | `Sub`/`Function`, parameters, `Result`, CQS, `Once`, `Static` |
| [07 – Contracts](spec/07-contracts.md) | Design by Contract, monitoring, contract-backed testing |
| [08 – Classes & Inheritance](spec/08-classes-and-inheritance.md) | Classes, creation, multiple inheritance, visibility |
| [09 – Generics](spec/09-generics.md) | Type parameters, constraints, variance |
| [10 – Choice Types & Pattern Matching](spec/10-choices-and-pattern-matching.md) | ADTs, `Select Match`, exhaustiveness |
| [11 – Events](spec/11-events.md) | `Event`, `RaiseEvent`, `WithEvents`, handler binding |
| [12 – Error Handling](spec/12-error-handling.md) | `Outcome`, `Try`, `Rescue`/`Retry` |
| [13 – Concurrency](spec/13-concurrency.md) | Actors, `Spawn`/`Send`/`Await`, supervision |
| [14 – Toolboxes, Programs & Projects](spec/14-toolboxes-and-projects.md) | Toolboxes, `Program` entry blocks, namespaces, imports, project files, tooling |
| [15 – Standard Library](spec/15-standard-library.md) | Core namespaces overview |
| [Appendix A – Grammar](spec/appendix-a-grammar.md) | EBNF core grammar (informative) |

Worked examples are in [`examples/`](examples/). Brave source files use the `.brv` extension.

## Status

This is specification **version 0.2 (draft)**. There is no implementation yet; the
specification is the deliverable.

Revision 0.2 reworked the surface after review: `--` comments, `Variable`/`Type`
declarations, `Copy`/`Alias` parameter modes, single-quoted strings, command-style
calls, variadic `Print` lists with a coercing `&` (string interpolation removed),
`=>` expression bodies, `Late`, `<Close>`, `Program`/`Toolbox` containers, and no
reserved `Main` or empty parentheses. Version 0.1 was the initial draft.
