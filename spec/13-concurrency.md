# Chapter 13 — Concurrency

Brave's concurrency model is the actor model of Erlang/Elixir, dressed in VB
syntax and armed with Eiffel contracts. There are no raw threads, no shared
mutable memory, and no locks in the language.

## 13.1 Actors

An `Actor` is a class-like construct whose instances each own a private state,
a mailbox, and a logical thread of execution. Messages are processed strictly
one at a time, so an actor's state needs no synchronization — and its
**invariant holds between any two messages**.

```vb
Actor TicketCounter
    Creates Make

    Private remaining_ Type Integer

    Public Sub Make(capacity Type Integer)
        Require Positive: capacity > 0
        Do
            remaining_ = capacity
        End Sub

    Receive Sub Reserve(count Type Integer)
        Require Positive: count > 0
        Do
            If count <= remaining_ Then
                remaining_ -= count
                RaiseEvent Reserved(count)
            End If
        End Sub

    Receive Function Remaining() Type Integer
        Result = remaining_
    End Function

    Public Event Reserved(count Type Integer)

    Invariant
        NeverNegative: remaining_ >= 0
End Actor
```

- Only `Receive` routines are callable from outside; ordinary `Private`
  routines serve the actor internally.
- `Receive Sub`s are **casts** — asynchronous, fire-and-forget.
- `Receive Function`s are **calls** — request/reply; the sender awaits a reply.
- Events raised by an actor are delivered to subscribers **as messages** on the
  subscribers' own contexts (never synchronously across the boundary).

## 13.2 Spawning, sending, awaiting

```vb
Variable counter = Spawn TicketCounter.Make(500)   -- counter : Handle(Of TicketCounter)

Send counter.Reserve(4)                        -- cast: returns immediately

Variable left = Await counter.Remaining()           -- call: suspends this task
Variable leftTask = counter.Remaining()             -- leftTask : Task(Of Integer)
Variable n = Await leftTask                          -- await later / combine
```

- `Spawn` creates the actor, runs its creation procedure inside the actor's own
  context, and yields a `Handle(Of A)` — the only way to reach an actor.
- `Send h.M(args)` enqueues a cast. Message arguments must be **sendable**:
  expanded values, immutable objects, handles, and `Choice`/`Outcome` data.
  Passing a mutable class instance across `Send` is a compile-time error — no
  shared mutable state by construction.
- Calling a `Receive Function` yields a `Task(Of T)`; `Await` suspends the
  current task (not the OS thread) until the reply arrives. `Await` with a
  timeout: `Await(t, Seconds(2))` yields `T?`.
- Preconditions of `Receive` routines are checked **at the send site** (the
  caller's bug is reported in the caller's stack), postconditions at the reply.

`Main` runs inside an implicit root task; any routine using `Await` must be a
`Sub` or a `Receive` body — plain functions cannot suspend (CQS keeps queries
instantaneous).

## 13.3 Supervision

Actors fail; supervisors decide what that means (Erlang lineage). A
`Supervisor` declares children and a restart strategy:

```vb
Supervisor AppSupervisor
    Strategy RestartOne          -- RestartOne | RestartAll | Escalate
    MaxRestarts 5 Per Seconds(30)

    Child feed Type New MarketFeed.Make("nyse")
    Child counter Type New TicketCounter.Make(500)
End Supervisor
```

- When a child's message handler fails (Chapter 12, §12.5), the supervisor
  applies its strategy: restart that child (`RestartOne`), restart all children
  (`RestartAll`), or fail itself (`Escalate`).
- A restarted child is re-created with its original creation call; its handle
  stays valid and transparently points at the fresh incarnation. Messages in
  flight to a dead incarnation are dropped; awaiting callers receive a
  `PeerFailed` failure.
- Exceeding `MaxRestarts` escalates. The root supervisor's escalation ends the
  program with a report.

Supervisors are themselves actors and nest into **supervision trees**; a
program's concurrent architecture is thus declared, not improvised.

## 13.4 Structured waiting

Library combinators (in `Brave.Actors`) cover common shapes:
`AwaitAll(tasks)`, `AwaitAny(tasks)`, `Parallel.ForEach(xs, Sub(x) …)` — the
latter spawning ephemeral worker actors. All of them propagate failures to the
awaiting task, so no result is ever silently lost.

## 13.5 Determinism notes

Message delivery between a given sender/receiver pair is FIFO; delivery across
pairs is unordered. `Once` routines are once **per process** and safe to call
from any actor (the first caller executes, others wait). Time and randomness
come from the library (`Clock`, `Rng`) and both offer replayable virtual
implementations for tests — `brave prove` (Chapter 7) runs actor code under a
virtual scheduler and explores interleavings on a budget.
