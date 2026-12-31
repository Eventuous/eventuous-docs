---
title: "Event maps"
description: "Convert domain events to stored contracts, and read old versions"
sidebar:
  order: 2
---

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

The names are registered in the type mapper for you. `Map` and `Read` with converters also have overloads without a name, for contracts that get it from `[EventType]`. An event without a rule in the map is stored as it is, so it still needs `[EventType]` or a [registration in the type mapper](../../persistence/serialisation#type-map).

If you use source-generated JSON, add the stored contracts to the `JsonSerializerContext`, because they are what gets serialized.

## Using a map

Add the map to the [persistence declarations](../declarations) of the states that use its events. For example, to use the map without changing the stream names:

```csharp title="Program.cs"
builder.Services.AddPersistence<AccountState>(AccountEvents.Map);
```

Event handlers of subscriptions get stored contracts by default, even if persistence uses an event map. To handle domain events instead, [add the map to the subscription](../../subscriptions/eventhandler#handling-domain-events).

## Changing a contract

When the stored shape changes, add a new contract and keep reading the old one:

1. Add a record for the new contract, and use it in `Map`.
2. Change the rule of the old contract to `Read`.
3. Deploy a version that can read the new contract before you deploy the one that writes it.

Stored events never change, and the domain model only sees the domain event.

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
