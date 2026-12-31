---
title: "Serializers"
description: "Configure how events and metadata are serialized"
sidebar:
  order: 2
---

Eventuous provides two event serializers based on `System.Text.Json`. Configure one before constructing event stores, producers, or subscriptions that use it. There is no automatically created event serializer: accessing `EventSerializer.Default` before configuration throws `InvalidOperationException`.

## Source-generated JSON

For trimmed or Native AOT applications, use `DefaultStaticEventSerializer` from `Eventuous.Serialization`. Define a `JsonSerializerContext` containing every event type that your application serializes:

```csharp title="EventJsonContext.cs"
using System.Text.Json;
using System.Text.Json.Serialization;

[JsonSourceGenerationOptions(JsonSerializerDefaults.Web)]
[JsonSerializable(typeof(RoomBooked))]
[JsonSerializable(typeof(BookingPaid))]
public partial class EventJsonContext : JsonSerializerContext { }
```

```csharp title="Program.cs"
var serializer = new DefaultStaticEventSerializer(EventJsonContext.Default);
EventSerializer.SetDefault(serializer);
builder.Services.AddSingleton<IEventSerializer>(serializer);
```

JSON source generation supplies serialization metadata; event names still need to be [registered](../event-types). If you use an [event map](../event-maps), add its stored contracts to the context, because they are what gets serialized.

## Reflection-based JSON

For reflection-based serialization, add a reference to **`Eventuous.Serialization.Json.Dynamic`**. The `DefaultEventSerializer` class remains in the `Eventuous` namespace:

```shell
dotnet add package Eventuous.Serialization.Json.Dynamic
```

```csharp title="Program.cs"
var serializer = new DefaultEventSerializer(
    new JsonSerializerOptions(JsonSerializerDefaults.Web)
);
EventSerializer.SetDefault(serializer);
builder.Services.AddSingleton<IEventSerializer>(serializer);
```

Preserve any JSON options and converters your stored events require. Constructing `DefaultEventSerializer` sets the global default only if one has not already been configured; an explicit `EventSerializer.SetDefault` makes startup configuration clear and can replace a previous default. Its constructor reports trimming and AOT warnings because this implementation uses reflection.

## Custom serializers

To use another format, implement `IEventSerializer`:

```csharp title="IEventSerializer.cs"
public interface IEventSerializer {
    DeserializationResult DeserializeEvent(ReadOnlySpan<byte> data, string eventType, string contentType);

    SerializationResult SerializeEvent(object evt);
}
```

The serialization result contains the serialized event as bytes, its type name, and the content type:

```csharp
public record SerializationResult(string EventType, string ContentType, byte[] Payload);
```

:::caution
PostgreSQL, SQL Server, and SQLite stores only support JSON, for both events and metadata. Other formats need a store that keeps bytes, such as KurrentDB.
:::

Register a custom `IEventSerializer` with DI to supply it to components resolved through the container. Use `EventSerializer.SetDefault(serializer)` as well when code constructs components directly and relies on their optional serializer argument. DI registration alone does not configure the global default for an arbitrary custom serializer.

Code that previously used `DefaultEventSerializer.Instance` or `DefaultEventSerializer.SetDefaultSerializer(...)` must use `EventSerializer.Default` or `EventSerializer.SetDefault(...)`. See the [0.17 migration guide](/dotnet/whats-new/#event-serialization-must-be-configured-explicitly).

## Metadata serializer

Event metadata has its own serializer, `IMetadataSerializer`, so you can, for example, store events in Protobuf and keep the metadata as JSON. By default, metadata is serialized as JSON, and you don't need to configure anything.

The event stores and the KurrentDB producer use the metadata serializer. Producers for message brokers don't always need it. For example, the Google PubSub producer adds metadata to messages as attributes.

To use another one, register it as a singleton, or replace the default one with `DefaultMetadataSerializer.SetDefaultSerializer`.
