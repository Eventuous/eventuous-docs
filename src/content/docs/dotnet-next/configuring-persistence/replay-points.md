---
title: "Replay points and snapshots"
description: "Load a state without reading its whole stream"
sidebar:
  order: 5
---

To load a state, Eventuous reads its stream from the start. Most streams are short, so that's fast enough. For long streams, you can load the state from a **replay point**: an event that is enough to build the state without the events before it. There are two kinds:

- **A business event** that already contains everything, such as the opening balance of a new accounting period. Declare it with `ReplayFrom`.
- **A snapshot** that Eventuous creates from the state and stores with the events. Declare it with `Snapshot`.

Prefer a business event if your domain has one. Snapshots are extra data that you need to maintain. Also consider if the stream could be [shorter](#keep-streams-short) to begin with.

Both are declared for a state, as part of the [persistence declarations](../declarations):

```csharp title="Program.cs"
builder.Services.AddPersistence().Stream<AccountId>("Account", AccountEvents.Map, stream => stream
    .For<AccountState>(state => state
        .ReplayFrom<PeriodOpened>()
        .Snapshot<BalanceBroughtForward>(s => new(s.Balance))
        .Every(100)
        .OrAfter<DayClosed>()
        .InSameStream()
    )
    .For<FraudDetectionState>()
);
```

The rules only affect the state that has them. Here, `FraudDetectionState` is still built from all the events in the same stream.

The state handles both events like any other. Each one must replace the whole state:

```csharp title="AccountState.cs"
public record AccountState : State<AccountState> {
    public decimal Balance { get; init; }

    public AccountState() {
        On<Deposited>((state, e) => state with { Balance = state.Balance + e.Amount.Value });
        On<PeriodOpened>((_, e) => new AccountState { Balance = e.OpeningBalance });
        On<BalanceBroughtForward>((_, e) => new AccountState { Balance = e.Balance });
    }
}
```

## What changes for domain logic

Eventuous reads the stream backwards, in pages of 500 events, until it finds the newest replay point, and builds the state from there. The events before it aren't used. The history you get starts at the replay point too:

- `Aggregate.Original`
- the events passed to functional command handlers
- `FoldedEventStream.Events`

:::caution
Domain logic must use the **state** to find out what happened before, not the history. For example, to reject a duplicate payment, keep the payment IDs in the state and in the snapshot. If you look for the payment event in the history, you'll miss payments made before the replay point.
:::

When you need all the events, for example for an audit, use `LoadFullHistory`. It ignores replay points and leaves snapshots out:

```csharp
var full = await eventReader.LoadFullHistory<AccountState>(new StreamName("Account-42"));
```

## Replaying from a business event

`ReplayFrom<TEvent>()` takes the domain event type. A state can have several, and the newest one in the stream is used. You can add it for existing streams: if a stream has no such event, the whole stream is replayed.

## Generated snapshots

`Snapshot<TEvent>(create)` gets the final state and returns the snapshot event. A state can have one.

| Rule | |
|---|---|
| `Every(n)` | Required. Stores a snapshot when at least `n` business events were stored since the last replay point. |
| `OrAfter<TEvent>()` | Optional. Also stores a snapshot after this event. Can be used for several event types. |
| `InSameStream()` | Required. Stores the snapshot in the stream of the state. |

The snapshot type must be stored like any other event, so add it to the event map or give it a name with `[EventType]`:

```csharp
m.Map<BalanceBroughtForward, BalanceV1>(
    "account.balance.v1",
    toStored: e => new(e.Balance),
    toDomain: e => new(e.Amount)
);
```

Use the type only for snapshots. Eventuous rejects it if a command produces it as a business event.

### When a snapshot is stored

A due snapshot is the last event in the same append as the new events, so they are stored together or not at all. This works for both kinds of command services and for `StoreAggregate`.

For example, with `Every(3)` and `OrAfter<DayClosed>()`, where each command produces one event:

| Position | Event | |
|---|---|---|
| 0 | `PeriodOpened(100)` | Replay point |
| 1 | `Deposited(10)` | |
| 2 | `Deposited(10)` | |
| 3 | `Deposited(10)` | Third event since the replay point |
| 4 | `BalanceBroughtForward(130)` | Snapshot, in the same append as position 3 |
| 5 | `Deposited(5)` | |
| 6 | `DayClosed` | |
| 7 | `BalanceBroughtForward(135)` | Snapshot, in the same append as position 6 |

The next command builds the state from the event at position 7 alone.

A command stores at most one snapshot, even if it produces many events. When you add the rule to an application with long streams, each stream gets its first snapshot with the next command that stores events.

The command result doesn't include the snapshot, and functions that amend events don't see it. It does count for the stream version.

Eventuous only creates a snapshot when it knows that the state matches the stream. For example, there's no snapshot if you change the expected version with `AmendAppend`.

### States with an identity

If the state is a `State<T, TId>`, load and store it by ID. In functional services, this means `GetId` and not `GetStream`. When the stream is addressed by name, the state has no ID. Then no snapshot is stored, and an error is logged.

### When something goes wrong

| Problem | What happens |
|---|---|
| The function throws or returns `null`, or the snapshot can't be converted | The events are stored without the snapshot, and an error is logged |
| The snapshot can't be serialized, or it's too large for the store | **The whole append fails** |
| A stored snapshot can't be converted, or the store returns it without a payload | It's skipped with a warning, and an older replay point is used |
| The state throws when it handles a snapshot | The load fails |

:::caution[Keep snapshots small]
A snapshot that can't be stored blocks every command for which it's due. If the state can grow without limits, its snapshot will too.
:::

### Before you enable snapshots

- **Register the snapshot type everywhere first.** Every process that reads the stream must know the name of its stored contract, including subscriptions in other applications. Deploy the registration before the version that stores snapshots.
- **Subscriptions get snapshots too.** Subscriptions without a handler for the snapshot ignore it.
- **Keep the old events.** A snapshot doesn't replace history. If you remove the events before it, you can't change the snapshot later, and other states and projections of the stream can be wrong.

### Changing a snapshot

When you change what a snapshot contains or means, give it a new stored contract, as you would for an event. Then decide what happens to the old snapshots:

```csharp
m.Map<BalanceBroughtForward, BalanceV2>("account.balance.v2", /* converters */);

// Either skip old snapshots, and rebuild the state from the events
m.Map<BalanceV1>("account.balance.v1");

// Or convert them, so they can still be used
m.Read<BalanceV1, BalanceBroughtForward>("account.balance.v1", e => new(e.Amount));
```

Always keep the old contract registered, otherwise the stream can't be read.

A fixed bug in the state can also make old snapshots wrong, even if their shape is the same. Use a new contract in that case too, and skip the old one.

To stop using snapshots, remove the `Snapshot` rule and keep the contract registered. Stored snapshots are then skipped.

## Testing

`EnsureSameReplay` in `Eventuous.Testing` loads the state from its newest replay point and from the full history, and fails if they are different. The store must be bound to the declarations:

```csharp
var catalog = PersistenceCatalog.Create(c => c.Store()
    .Stream<AccountId>("Account", AccountEvents.Map, stream => stream
        .For<AccountState>(state => state.ReplayFrom<PeriodOpened>())
    )
);
var store = new InMemoryEventStore().WithPersistence(catalog);

// Store some events, including a replay point, then:
await store.EnsureSameReplay<AccountState>(new StreamName("Account-42"));
```

It also fails if the stream has no replay point, because the check would prove nothing.

In the command service fixture, `FullStreamEventsAre` and `NewStreamEventsAre` leave snapshots out, so your existing tests keep working when you add a rule. `StreamIs` includes them.

## Limits

- The store must be able to read streams backwards. KurrentDB, PostgreSQL, SQL Server, SQLite, and the in-memory store all do.
- Don't store snapshots in Elasticsearch, because it doesn't check the stream version when appending.
- If you retry an append with the same event IDs after it succeeded, and a snapshot was due, KurrentDB can report a version conflict instead of success. The snapshot gets a new ID each time.
- `OrAfter<TEvent>` has no effect for an event that's also used with `ReplayFrom`, because that event is already a replay point. It can't be used with a type that's a snapshot in the same store: the application fails to start.

## Keep streams short

A stream that keeps growing often has a natural end in the business: an accounting period, a shift, or a season. Closing one stream and opening the next with a summary event keeps every stream short, and it needs neither replay points nor snapshots.
