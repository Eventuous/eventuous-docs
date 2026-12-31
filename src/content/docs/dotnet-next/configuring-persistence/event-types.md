---
title: "Event types"
description: "Register the names of stored event types"
sidebar:
  order: 1
---

Eventuous stores each event with a [type name](../../persistence/serialisation#event-type-names), and uses the name to find the event type when it reads the event. The names are kept in the type map, `TypeMap.Instance`. All the types must be registered when the application starts.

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
