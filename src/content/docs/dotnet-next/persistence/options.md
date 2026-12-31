---
title: "Persistence options"
description: "Stored contracts, stream names, replay points, and snapshots"
sidebar:
  order: 8
---

By default, Eventuous stores domain events as they are, takes the stream name from the state or aggregate type, and reads the whole stream to build a state. That's enough for many applications, and you can start without any of the options on this page.

They don't change how Event Sourcing works: events are still the source of truth, and commands are handled in the same way. You choose them for each application, when you need them.

| You want to | Use |
|---|---|
| Change domain events without changing what's already stored | [Event maps](#stored-contracts) |
| Choose stream names in one place | [Declared streams](#stream-names) |
| Load states from long streams faster | [Replay points and snapshots](#long-streams) |

## Stored contracts

Stored events never change, but the domain model does. If the domain events are also what you store, every change must stay compatible with the events in the store.

An **event map** separates the two. It converts domain events to stored contracts when writing, and back when reading. It can also read any number of old contracts, so the domain model only sees the current events.

```mermaid
graph LR
    D[Deposited] -- writes --> V2[DepositV2]
    V2 -- reads --> D
    V1[DepositV1] -- reads --> D
```

Subscriptions can use the same maps, so event handlers don't need to handle every stored version.

See [Event maps](../../configuring-persistence/event-maps).

## Stream names

Stream names come from the state type by default, and you can [customize them](../aggregate-stream#custom-stream-names) with a `StreamNameMap`. When you **declare** a stream, its name, the event map, and the states that are loaded from it are all in one place, and both kinds of command services use them. The application checks the declarations when it starts.

See [Declaring persistence](../../configuring-persistence/declarations).

## Long streams

To load a state, Eventuous reads its stream from the start. Most streams are short, so that's fast enough. Long streams often have a natural end in the business, such as an accounting period. Closing one stream and opening the next is the simplest way to keep them short.

If a stream must be long, the state can be loaded from a **replay point**, an event that is enough to build the state without the events before it:

- **A business event** that already contains everything, such as the opening balance of a new period.
- **A snapshot** that Eventuous creates from the state and stores in the same stream.

Snapshots are an optimization. They don't replace the events, and you can stop using them at any time.

See [Replay points and snapshots](../../configuring-persistence/replay-points).
