---
title: "Event types"
description: "Register the names of stored event types"
sidebar:
  order: 1
---

Eventuous stores each event with a [type name](../../persistence/serialisation#event-type-names), and uses the name to find the event type when it reads the event. The names are kept in the type map, `TypeMap.Instance`. All the types must be registered when the application starts.

## Attributes or declarations

There are two ways to give events their names:

- **Attributes.** Put `[EventType]` on the domain event. The event is stored as it is, so its shape is also the stored contract.
- **Declarations.** List the events in an [event map](../event-maps), and use the map in the [persistence declarations](../declarations). The domain model then has no persistence details, not even an attribute.

Declarations are more expressive. A map can store an event as a separate contract and read its old versions, and the declarations also cover stream names, replay points, and snapshots. You can see how a state is stored in one place, and change the domain model without changing what's stored.

That comes at a cost:

| | Attributes | Declarations |
|---|---|---|
| Code to write | One attribute for each event | A rule for each event, and a contract with two converters if its stored shape is different |
| Domain model | Knows the stored names, and its events must stay compatible with the stored ones | Doesn't depend on how events are stored |
| Changing an event | Only compatible changes, or a new event type that the domain model must handle too | Any change that the map can convert |
| Mistakes in the setup | A missing name is found by the analyzer, or when the event is stored or read | Also checked when the application starts |
| Subscriptions | Event handlers get the same types as the domain model | Event handlers get stored contracts, unless the subscription [uses the map](../../subscriptions/eventhandler#handling-domain-events) |

Start with attributes if your events are simple and rarely change. Use declarations when the domain model and the stored events need to change separately, or when you want to keep persistence out of the domain project.

You don't need to choose one for the whole application. An event without a rule in the map is stored as it is, with the name from its attribute, so you can add rules only for the events that need them.

## Using the source generator

The recommended way to register event types is to use the `[EventType]` attribute combined with the Eventuous source generator. The generator automatically discovers all types decorated with `[EventType]` in your project and generates a module initializer that registers them at startup — no manual registration code needed.

Annotate your events with the `[EventType]` attribute:

```csharp
[EventType("V1.FullyPaid")]
public record BookingFullyPaid(string BookingId, DateTimeOffset FullyPaidAt);

[EventType("V1.RoomBooked")]
public record RoomBooked(string RoomId, LocalDate CheckIn, LocalDate CheckOut, float Price);
```

That's it. The source generator produces a module initializer class per assembly, which calls `TypeMap.Instance.AddType(...)` for each annotated event type. Registration happens automatically when the assembly is loaded — you don't need to write any startup code.

:::tip
Eventuous also includes a diagnostic analyzer (`EVTC001`) that warns you when an event type has no registered name: it has no `[EventType]` attribute, isn't added to a type mapper, and isn't in an [event map](../event-maps). See [all the rules](../event-maps#analyzer-rules).
:::

## Registering types manually

You can also add types to the type map in your own code, for example, next to the events:

```csharp title="BookingEvents.cs"
static class BookingEvents {
    // events are defined here

    public static void MapBookingEvents() {
        TypeMap.Instance.AddType<RoomBooked>("RoomBooked");
        TypeMap.Instance.AddType<BookingPaid>("BookingPaid");
        TypeMap.Instance.AddType<BookingCancelled>("BookingCancelled");
        TypeMap.Instance.AddType<BookingImported>("BookingImported");
    }
}
```

Call it when the application starts:

```csharp title="Program.cs"
BookingEvents.MapBookingEvents();
```

A type has one name, and each name can only be used for one type. Registering another type with the same name throws an exception.

An [event map](../event-maps) registers the names of its stored contracts, so you don't need to add them here.

## Reflection-based registration

As an alternative to the source generator, you can use reflection-based registration. This scans assemblies at runtime for types decorated with `[EventType]`:

```csharp
TypeMap.RegisterKnownEventTypes();
```

The registration won't work if event classes are defined in another assembly, which hasn't been loaded yet. You can work around this limitation by specifying one or more assemblies explicitly:

```csharp
TypeMap.RegisterKnownEventTypes(typeof(BookingFullyPaid).Assembly);
```

:::note
With the source generator in place, calling `RegisterKnownEventTypes()` is typically unnecessary. The generator handles registration at compile time, which is both more reliable and avoids the overhead of runtime assembly scanning.
:::
