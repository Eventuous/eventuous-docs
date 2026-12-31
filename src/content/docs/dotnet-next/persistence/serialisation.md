---
title: "Serialization"
description: "How events are stored and read back"
---

An event store doesn't know anything about your event types. It only keeps the serialized events, with some information about them:

| What is stored | What it's for |
|---|---|
| Payload | The serialized event |
| Event type name | Finding the event type when the event is read |
| Content type | The format of the payload, such as `application/json` |
| Metadata | Additional information, such as the correlation ID |

An **event serializer** converts events to this form and back. Eventuous has serializers for JSON, and you can add your own for another format, if the store supports it. Metadata has its own serializer, so it can have a different format than the events.

See [Serializers](../../configuring-persistence/serializers).

## Event type names

Each event type needs a name that is stored with the event. The name is part of the stored data, so it must stay the same for as long as the event is in the store. An event can't be read if its name isn't registered.

:::caution
Don't use fully-qualified type names as event type names. You would not be able to rename or move event types in your code.
:::

You choose the names yourself, normally with the `[EventType]` attribute:

```csharp
[EventType("V1.RoomBooked")]
public record RoomBooked(string RoomId, LocalDate CheckIn, LocalDate CheckOut, float Price);
```

See [Event types](../../configuring-persistence/event-types).

## Changing events

Stored events never change, so the application must be able to read every event that it ever stored. There are two ways to change an event type:

- **Keep it compatible.** Only make changes that work with the events in the store, such as adding an optional property.
- **Use an event map.** Store events as separate contracts, and convert them to domain events. When the shape changes, add a new contract and keep reading the old one. The domain model only sees the current events.

See [Event maps](../../configuring-persistence/event-maps).
