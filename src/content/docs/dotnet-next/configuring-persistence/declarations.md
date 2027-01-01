---
title: "Declaring persistence"
description: "Declare streams, states, and stores with AddPersistence"
sidebar:
  order: 3
---

Use `AddPersistence` to declare how your application stores its states: which [event map](../event-maps) they use, how their streams are named, and which [replay points and snapshots](../replay-points) they have. For an overview of what these are for, see [Persistence](../../persistence/#what-you-can-change).

You can declare some states and leave the others as they are.

## Declaring streams

Declare the stream for the ID type, with its event map and the states that are loaded from it. The examples use the `AccountEvents.Map` from the [Event maps](../event-maps) page:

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

## Command services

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

## Several stores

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

## Without a container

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
