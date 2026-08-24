# Chapter 15 — Standard Library Overview

This chapter is a non-normative map of the standard library; each namespace has
its own reference documentation. Library signatures carry full contracts — the
library is the showcase of Chapter 7.

## 15.1 `Brave.Core` (implicit prelude)

- **Console & basics**: `PrintLine` and `Print` (variadic comma lists, §4.5),
  `ReadLine Type String?`, `Format`, conversion functions (`CInt`, `CStr`, …).
- **`Maybe(Of T)`, `Outcome(Of T, E)`** and their combinators (`MapOk`,
  `OrDefault`, `OkOrFail`).
- **Collections** — all generic, all contracted:
  - `Array(Of T)` — fixed length; `Variable a(0 To 9) Type Integer` sugar creates
    `Array(Of Integer)` with bounds 0–9 (VB heritage; arbitrary lower bounds
    allowed, default 0). `ReDim a(0 To 19)` reallocates, `ReDim Preserve`
    keeps contents.
  - `List(Of T)`, `Map(Of K, V)`, `Set(Of T)` — growable; `Frozen…` immutable
    variants that are sendable across actors.
  - `Iterable(Of T)` / `Iterator(Of T)` — deferred classes behind `For Each`.
- **`Range`** (`1 To 10`), **`Any`** (root class), **`Comparable`,
  `Equatable`, `Hashable`, `Numeric`** constraint classes, and **`Closeable`**
  (`Sub Close`), the protocol behind `<Close>` bindings (§3.8).
  `Brave.Io` handles are all `Closeable`.
- **Pipeline vocabulary** (`Brave.Core.Pipeline`): `Map`, `Filter`, `Reduce`,
  `Sum`, `SortBy`, `First`, `JoinLines`, … — all taking the collection as first
  parameter, made for `|>`.

## 15.2 `Brave.Text`

`StringBuilder`, `Like` helpers, regular expressions (`Regex.Match` returns
`Match?`), Unicode segmentation, `Formatting` (format specifiers used by
`Format` and the `Print` family).

## 15.3 `Brave.Time`

`Date` arithmetic, `Duration` with units-of-measure integration
(`Seconds(5) : Duration`), `Clock` (deferred) with `SystemClock` and
`VirtualClock` for tests.

## 15.4 `Brave.Units`

SI base and derived `Unit` declarations (`Meter`, `Second`, `Kilogram`,
`Newton`, `Joule`, …), common conversions. Domain projects declare their own
units in ordinary source (§2.8).

## 15.5 `Brave.Actors`

`Handle(Of A)`, `Task(Of T)`, `AwaitAll`/`AwaitAny`, `Parallel.ForEach`,
supervision support classes, `VirtualScheduler` (used by `brave prove`),
mailbox introspection for debugging.

## 15.6 `Brave.Forms`

The RAD layer, honoring the VB 5/6 designer workflow:

- `Form`, controls (`Button`, `TextBox`, `Label`, `ListView`, `Timer`, …), all
  event-rich (`Click`, `Changed`, `Tick`).
- A form is a class inheriting `Form`; the visual layout lives in a companion
  `.brvform` file the designer edits, generating `WithEvents` control
  declarations — code-behind exactly as VB programmers remember it.
- **Bindings**: `Bind control.Text To model.Name` keeps a control property and
  a model property synchronized through their `Changed` events (declarative
  two-way binding — the modern third's take on VB data binding).

## 15.7 `Brave.Io`

Files, directories, processes, sockets. Every routine that touches the world
returns `Outcome(Of T, IoError)` — the library never fails for expected
conditions (§12.4).

## 15.8 `Brave.Test`

`TestToolbox` conventions for `brave test`, assertion helpers (`ExpectEqual`,
`ExpectFails(Of PreconditionViolation)`), generators and shrinker hooks for
`brave prove`, `VirtualClock`/`VirtualScheduler` re-exports.
