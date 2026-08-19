# Chapter 14 — Toolboxes, Programs, and Projects

## 14.1 Toolboxes

A `Toolbox` is a non-instantiable container of routines, constants, extension
features (§8.7), and (explicitly `Shared`) state — VB's code `Module`, renamed
for what it is: a box of related tools.

```vb
Toolbox Geometry
    Const Pi Type Double = 3.141592653589793

    Public Function AreaOfCircle(r Type Double) Type Double
        Require NonNegative: r >= 0
        Do
            Result = Pi * r ^ 2
        End Function
End Toolbox
```

Toolbox members are called unqualified within the toolbox, or as
`Geometry.AreaOfCircle(2)` outside. `Friend` is the default member visibility
in toolboxes (project-local); export deliberately with `Public`.

## 14.2 Programs

A `Program` is the executable counterpart of a toolbox (Pascal's `program`
heading): the one place a project starts.

```vb
Program TicketOffice
    Sub Start
        PrintLine("open for business")
    End Sub
End Program
```

- An executable project contains exactly **one** `Program`; a library project
  contains none. A `Program` cannot carry `Extends`.
- A `Program` holds the same member kinds as a toolbox. Among them there must
  be exactly one public `Sub` taking no parameters or a single
  `args Type Array(Of String)` parameter — the **startup routine**, whatever
  its name. If several qualify, the project file's `startup` key picks one
  (§14.5).
- The `startup` key is optional when a `Program` exists, and wins when present.

## 14.3 Namespaces

Compilation units group into dotted namespaces. A file may open with a
**file-scoped** namespace directive, or use block form:

```vb
Namespace Acme.Billing          -- file-scoped: rest of file is inside

Class Invoice
    ...
End Class
```

Without a directive, declarations land in the project's root namespace
(configured in the project file). One file may contain several classes/toolboxes;
convention is one public type per file, named after it.

## 14.4 Imports

```vb
Imports Acme.Billing
Imports Fmt = Brave.Text.Formatting     -- alias
Imports Brave.Core.Pipeline             -- brings extension toolboxes into scope
```

`Imports` makes names available unqualified and activates extension toolboxes.
Ambiguities require qualification or an alias; there are no wildcard-versus-
explicit forms — an import always brings the whole namespace.

`Brave.Core` (the prelude: `PrintLine`, `Maybe`, `Outcome`, collections, math)
is imported implicitly.

## 14.5 The project file

A project is a directory with a `Brave.project` file — the spiritual heir of
VB6's `.vbp`, in TOML:

```toml
[project]
name = "TicketOffice"
version = "0.3.0"
root-namespace = "Acme.Tickets"
startup = "Acme.Tickets.App.Start"  # optional when a Program block exists

[build]
configurations = ["debug", "release"]

[build.debug]
assertions = "all"                   # Chapter 7 monitoring level
constants = { Debug = true }

[build.release]
assertions = "require"
constants = { Debug = false }

[dependencies]
"Brave.Forms" = "1.*"
"Acme.MarketData" = { path = "../marketdata" }
```

- `startup` names the **startup routine**: any public `Sub` taking either no
  parameters or a single `args Type Array(Of String)` parameter. There is no
  reserved `Main` name — the C-family convention is gone. The key is optional
  when the project declares a `Program` (§14.2) and overrides it when both are
  present. With `Brave.Forms`, `startup` may instead name a `Form` class: the
  runtime creates and shows it, which is VB 5/6's default startup style.
- Assertion monitoring (§7.6) and `#If` constants (§1.9) are per-configuration
  here — never in source.
- Dependencies are fetched from the package registry or a path; each dependency
  is a project. `Friend` visibility stops at the project boundary.

## 14.6 The `brave` tool

One toolchain command, in the spirit of modern language tooling (F#/Elixir
lineage):

| Command | Effect |
|---|---|
| `brave new <name>` | scaffold a project |
| `brave build [-c release]` | compile |
| `brave run` | build and run the Startup Object |
| `brave test` | run `Example` clauses and test toolboxes |
| `brave prove` | contract-driven property testing (§7.7) |
| `brave repl` | interactive session with the project loaded |
| `brave fmt` | canonical formatter (re-cases identifiers to declaration case) |
| `brave doc` | render `---` docs, contracts, and `Purpose` clauses to HTML |

The REPL accepts full declarations and re-declares interactively; contracts are
monitored at level `all` in the REPL regardless of configuration.

## 14.7 Program start and end

Execution begins in the startup routine (§14.2, §14.5) inside the root task
(Chapter 13). The program ends when `Main` returns **and** the root supervision
tree (if any) has stopped. A failure escaping the startup routine prints the failure chain —
including contract tags and `Old` values — and exits nonzero.
