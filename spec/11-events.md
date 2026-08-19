# Chapter 11 — Events

Events are the VB 5/6 heart of Brave: a first-class publish/subscribe mechanism
between objects, synchronous and in-thread. (For asynchronous messaging between
concurrent components, see actors, Chapter 13.)

## 11.1 Declaring events

```vb
Class Button
    Public Event Click(ByVal at As Point)
    Public Event Resized(ByVal oldSize As Size, ByVal newSize As Size)
End Class
```

An `Event` declares a name and a parameter list (always `ByVal`; no return
values — events are commands broadcast to whoever listens). Events may carry
`Require` contracts stating what the raiser guarantees to handlers:

```vb
Public Event Progressed(ByVal fraction As Double)
    Require InRange: fraction >= 0 AndAlso fraction <= 1
```

## 11.2 Raising events

Only the declaring class may raise its events, with `RaiseEvent`:

```vb
Private Sub OnPress(ByVal at As Point)
    RaiseEvent Click(at)
End Sub
```

`RaiseEvent` invokes every attached handler synchronously, in attachment order,
on the current thread. A failure in a handler propagates to the raiser
(handlers are part of the call). The class invariant of the raiser is checked
*before* `RaiseEvent` — listeners observe a consistent object.

## 11.3 Receiving events — `WithEvents` and the name convention

A class or module subscribes by declaring a source variable `WithEvents` and
writing handlers named `variable_Event` — exactly the VB 5/6 convention:

```vb
Class Dialog
    Private WithEvents okButton As Button
    Private WithEvents cancelButton As Button

    Private Sub okButton_Click(ByVal at As Point)
        Confirm()
    End Sub

    Private Sub cancelButton_Click(ByVal at As Point)
        Close()
    End Sub
End Class
```

- Handler binding is by name (`okButton_Click` handles `okButton`'s `Click`);
  the compiler verifies the signature matches the event.
- Assigning a new object to a `WithEvents` variable silently rewires all its
  handlers from the old object to the new one — the VB semantics, kept intact.
- A handler for an event that does not exist on the variable's type is a
  compile-time error (no silent dead handlers).
- The explicit form `Handles okButton.Click` may be appended to the handler
  signature to decouple the routine's name from the convention, or to handle
  several sources with one routine:

```vb
Private Sub AnyButton_Click(ByVal at As Point) Handles okButton.Click, cancelButton.Click
```

## 11.4 Dynamic subscription

For subscriptions not expressible statically, `Attach` and `Detach` statements
connect an event to any matching `Sub` value:

```vb
Attach timer.Tick, AddressOf OnTick
Detach timer.Tick, AddressOf OnTick
```

`Attach` of the same pair twice is a runtime failure (double subscription is
almost always a bug); `Detach` of a non-attached pair likewise.

## 11.5 Events and CQS

`RaiseEvent` is an effect: functions may not raise events (§6.6). Handlers are
`Sub`s. Consequently queries can never trigger cascades — a property `Get`
cannot ring the doorbell.

## 11.6 Lifetime

Subscriptions via `WithEvents` follow the variable: when the subscriber is
collected, its subscriptions vanish (weak by construction — no lapsed-listener
leaks). Dynamic `Attach` holds a strong reference until `Detach` or source
collection.
