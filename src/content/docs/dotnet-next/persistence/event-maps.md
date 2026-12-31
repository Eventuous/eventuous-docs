---
title: "Event maps and streams"
description: "Declare how events are stored and how streams are named"
sidebar:
  order: 2
---

By default, domain events are stored as they are, and the stream name comes from the state or aggregate type. That's enough for many applications. Declare persistence explicitly when you want to:

- change domain events without changing what's already stored
- read events that were stored with an older contract
- choose stream names in one place, for both kinds of command services
- load states from [replay points and snapshots](../replay-points)

You can declare some states and leave the others as they are.

## Event maps

An event map converts domain events to stored contracts, and back. Each domain event has one current contract, and the map can also read any number of old ones:

```csharp title="Domain.cs"
public readonly record struct Money(decimal Value);
public record AccountId(string Value) : Id(Value);
public record Deposited(Money Amount);

public record AccountState : State<AccountState> {
    public decimal Balance { get; init; }

    public AccountState()
        => On<Deposited>((state, e) => state with { Balance = state.Balance + e.Amount.Value });
}
```

```csharp title="AccountEvents.cs"
// Stored contracts
public record DepositV1(long Cents);
public record DepositV2(decimal Amount);

public static class AccountEvents {
    public static readonly EventMap Map = EventMap.Create(m => {
        // Current contract, used to write and read
        m.Map<Deposited, DepositV2>(
            "account.deposited.v2",
            toStored: e => new(e.Amount.Value),
            toDomain: e => new(new Money(e.Amount))
        );
        // Old contract, only used to read
        m.Read<DepositV1, Deposited>("account.deposited.v1", e => new(new Money(e.Cents / 100m)));
    });
}
```

| Rule | What it does |
|---|---|
| `Map<TDomain, TStored>(name, toStored, toDomain)` | Writes the domain event as the stored contract, and reads it back |
| `Map<T>(name)` | Stores the event as it is, with the given name |
| `Read<TStored, TDomain>(name, toDomain)` | Reads an old contract that is no longer written |

The names are registered in the type mapper for you. `Map` and `Read` with converters also have overloads without a name, for contracts that get it from `[EventType]`. An event without a rule in the map is stored as it is, so it still needs `[EventType]` or a [registration in the type mapper](../serialisation#type-map).

If you use source-generated JSON, add the stored contracts to the `JsonSerializerContext`, because they are what gets serialized.

### Changing a contract

When the stored shape changes, add a new contract and keep reading the old one:

1. Add a record for the new contract, and use it in `Map`.
2. Change the rule of the old contract to `Read`.
3. Deploy a version that can read the new contract before you deploy the one that writes it.

Stored events never change, and the domain model only sees the domain event.

## Declaring streams

Declare the stream for the ID type, with its event map and the states that are loaded from it:

```csharp title="Program.cs"
builder.Services.AddEventStore<KurrentDBEventStore>();
builder.Services.AddCommandService<AccountService, AccountState>();

builder.Services.AddPersistence().Stream<AccountId>(
    "Account",
    AccountEvents.Map,
    stream => stream.For<AccountState>()
);
```

The stream name for `AccountId("42")` is `Account-42`. The prefix can't be blank or contain a hyphen. For other names, use a function instead of the prefix:

```csharp
builder.Services.AddPersistence().Stream<AccountId>(
    id => new StreamName($"Bank-Account-{id.Value}"),
    AccountEvents.Map,
    stream => stream.For<AccountState>()
);
```

A stream can have several states. Call `For` for each of them.

To use an event map and keep the existing stream names, declare only the state:

```csharp
builder.Services.AddPersistence<AccountState>(AccountEvents.Map);
```

Only stores registered with `AddEventStore`, `AddEventReaderWriter`, `AddEventReader`, or `AddEventWriter` use the declarations. The registration order doesn't matter.

### Command services

Aggregate services with a declared state use the declarations without any changes. In a [functional service](../../application/func-service), use `GetId` to get the stream name from the declaration:

```csharp title="AccountService.cs"
public record Deposit(string AccountId, Money Amount);

public class AccountService : CommandService<AccountState> {
    public AccountService(IEventStore store) : base(store)
        => On<Deposit>()
            .InState(ExpectedState.Any)
            .GetId(cmd => new AccountId(cmd.AccountId))
            .Act((_, _, cmd) => [new Deposited(cmd.Amount)]);
}
```

:::caution[Moving from `GetStream` to `GetId`]
The `GetStream(id)` helper of the base class makes the name from the state type and ignores the declaration. When you replace it with `GetId`, check that the declared name is the same as before, otherwise the service won't find existing streams. For `AccountState`, the helper returns `Account-{id}`.
:::

`GetId` needs a stream declaration, so keep `GetStream` for states declared with `AddPersistence<TState>(map)`.

### Several stores

Register each store with a key, and use the same key for its declarations:

```csharp
builder.Services.AddEventStore<RetailStore>("retail");
builder.Services.AddEventStore<BusinessStore>("business");

builder.Services.AddPersistence("retail")
    .Stream<AccountId>("Account", AccountEvents.Map, stream => stream.For<AccountState>());
builder.Services.AddPersistence("business")
    .Stream<AccountId>("Ledger", AccountEvents.Map, stream => stream.For<AccountState>());
```

A command service selects the store for each command with `ResolveStore`. Every store that a handler can select must declare the state.

### Without a container

In tests, or when you don't use dependency injection, create a catalog and bind the store to it:

```csharp
var catalog = PersistenceCatalog.Create(
    c => c.Store().Stream<AccountId>("Account", AccountEvents.Map, stream => stream.For<AccountState>())
);

var store   = new InMemoryEventStore().WithPersistence(catalog);
var account = await store.LoadState<AccountState, AccountId>(new AccountId("42"));
```

## Validation

Declarations are checked when the host starts, or when you call `PersistenceCatalog.Create`. If something is wrong, you get one `PersistenceConfigurationException` that lists all the issues, so you can fix them in one go. They are also available in its `Issues` property. For example, there's an issue when:

- the same ID type or state is declared twice for one store
- two stored contracts have the same name
- a state handles an event that is neither in its event map nor registered in the type mapper
- a `StreamNameMap` in the container has a rule for an ID type with a stream declaration
- the event serializer uses another type mapper, with other names for the stored contracts
- a store is registered directly, such as `AddSingleton<IEventStore>(...)`, and overrides a declared one
- a store has declarations, but it isn't registered

With at least one declaration, command services are created with `ActivatorUtilities`. `ValidateOnBuild` then doesn't check their dependencies, so a missing one only fails when the service is resolved. If a service has two constructors with the same parameter types in a different order, mark one with `[ActivatorUtilitiesConstructor]`.

To replace a store in tests, remove its interfaces first:

```csharp
services.RemoveAll<IEventStore>().RemoveAll<IEventReader>().RemoveAll<IEventWriter>();
services.AddEventStore(_ => new InMemoryEventStore());
```

## Event maps in subscriptions

Event handlers get stored contracts by default, even if persistence uses an event map. To handle domain events instead, [add the map to the subscription](../../subscriptions/eventhandler#handling-domain-events).

## Analyzer rules

| Rule | What it reports |
|---|---|
| `EVTC001` | An event has no registered name: no `[EventType]`, type mapper registration, or rule in an event map |
| `EVTC002` | An event map gives a stored type two names, or uses one name for two types |
| `EVTC003` | The `GetStream(id)` helper is used for a state that is declared in a stream, so the declared name is ignored |

The analyzer only sees one project at a time. If your event maps are in another project than the domain, add a file named `.globalconfig` next to the domain project file:

```ini title=".globalconfig"
is_global = true
eventuous_defer_event_checks = true
```

Events used by aggregates, states, and command services in that project are then not checked by the analyzer. The application still checks the events of declared states when it starts. The option has no effect in `.editorconfig`.

Event handlers of [subscriptions with event maps](../../subscriptions/eventhandler#handling-domain-events) are still checked. If their project doesn't have both the map and the `UseEventMap` call, turn the rule off there in `.editorconfig`:

```ini title=".editorconfig"
[*.cs]
dotnet_diagnostic.EVTC001.severity = none
```
