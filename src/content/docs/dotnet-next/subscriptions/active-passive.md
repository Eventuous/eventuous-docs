---
title: "Active-passive subscriptions"
description: "Run subscriptions on a single instance when deploying multiple replicas"
sidebar:
  order: 3
---

Event store subscriptions process events in order, and each running instance of a service processes the events itself. If you deploy several replicas of the same service, every replica would run every subscription and handle the same events, producing duplicate side effects in read models and integration systems.

Message-queue subscriptions (RabbitMQ, Kafka, Azure Service Bus) already solve this with competing consumers. Store-based subscriptions (KurrentDB, PostgreSQL) don't, so Eventuous offers **active-passive groups**: run the subscription on one instance only, and fail over to another replica when that instance stops.

## How it works

You embed subscriptions in a group. The group is controlled by a **lease** stored in shared infrastructure:

- The first instance to acquire the lease becomes **active** and starts the group's subscriptions.
- All other instances **hold**: they don't open transport connections and don't process events, but keep trying to acquire the lease.
- The active instance renews the lease periodically. If it crashes or loses the lease, it stops its subscriptions immediately.
- When the lease expires, one of the holding instances acquires it and starts the subscriptions, resuming from the stored [checkpoints](../checkpoint).

Failover is automatic. The detection latency after a crash is bounded by the lease duration (15 seconds by default).

## Registration

Register a lease store globally, then wrap the subscriptions in `AddActivePassiveSubscriptions`:

```csharp title="Program.cs"
builder.Services.AddSingleton(Mongo.ConfigureMongo(configuration));
builder.Services.AddLeaseStore<MongoLeaseStore>();

builder.Services.AddActivePassiveSubscriptions(ap => {
    ap.AddSubscription<AllStreamSubscription, AllStreamSubscriptionOptions>(
        "BookingsProjections",
        builder => builder
            .UseCheckpointStore<MongoCheckpointStore>()
            .AddEventHandler<BookingStateProjection>()
            .AddEventHandler<MyBookingsProjection>()
            .WithPartitioningByStream(2)
    );
});
```

The generic `AddLeaseStore<T>()` overload resolves the store's dependencies from the container; use the factory overload `AddLeaseStore(sp => ...)` when you need to construct the store explicitly.

The `ap.AddSubscription` call takes the same arguments and builder API as the top-level [`AddSubscription`](sub-base#registration), but the subscription gets no hosted service of its own — the group starts and stops it, only while this instance holds the lease.

Only subscriptions embedded in the lambda are gated. Top-level `AddSubscription` calls always run on every instance, so queue-based integration subscriptions keep their competing-consumer semantics. [Gateways](../../gateway) can also be embedded in a group using `ap.AddGateway`, which works the same way as the top-level `AddGateway`.

### Group name

The lambda overload registers the group under the entry assembly name, which keeps the common single-group case free of configuration. The lease id is the group name, so two different apps sharing one lease store don't compete for the same lease.

Use the explicit overload when you register multiple groups or want to control the lease id:

```csharp
builder.Services.AddActivePassiveSubscriptions("bookings-projections", ap => {
    // ...
});
```

### Lease store resolution

Each group resolves its lease store in this order:

1. A store registered for the group via `ap.UseLeaseStore<T>()` or `ap.UseLeaseStore(factory)`
2. The process-wide default registered via `AddLeaseStore<T>()` or `AddLeaseStore(factory)`
3. If neither exists, the group **fails to start** with an error naming the group

The loud failure is deliberate: a silent fallback would let every replica of a misconfigured deployment run the group's subscriptions at once — the exact failure active-passive exists to prevent.

## Options

Options are shared by all groups in the process and configured globally, like other Eventuous options:

```csharp
builder.Services.Configure<ActivePassiveOptions>(opts => {
    opts.LeaseDuration = TimeSpan.FromSeconds(30);
    opts.RenewInterval = TimeSpan.FromSeconds(10);
});
```

| Option | Default | Description |
|---|---|---|
| `LeaseDuration` | 15 seconds | How long a lease stays valid without renewal. On crash, this is the failover detection latency. Must be between 15 and 60 seconds (the range Azure's native blob leases support); values outside it are clamped with a warning. |
| `RenewInterval` | 5 seconds | How often the active instance renews its lease. Must be positive and at most a third of the lease duration, so one missed renew doesn't immediately lose the lease. |
| `RetryInterval` | 2 seconds | How often a holding instance retries acquiring the lease. Must be positive and at most one hour; other values fall back to 2 seconds with a warning. |

## Lease stores

Eventuous provides two `ILeaseStore` implementations:

- [`MongoLeaseStore`](../../infra/mongodb#lease-store) in the `Eventuous.Projections.MongoDB` package — one document per lease in a MongoDB collection
- [`BlobLeaseStore`](../../infra/azure-blob-storage#lease-store) in the `Eventuous.Azure.Storage.Blobs` package — one blob per lease, using Azure's native blob leases so the server owns mutual exclusion and expiry

You can implement your own store behind the `ILeaseStore` interface (`TryAcquire`, `Renew`, `Release`). The critical requirement is that `TryAcquire` is atomic: exactly one caller can win a given lease id at a time. `Renew` extends the lease by the period set at acquisition, so your store should record that period when the lease is acquired.

## Failure semantics

Active-passive uses **renew-and-stop-on-loss**: when the active instance fails to renew its lease, it stops its subscriptions rather than risking two instances processing events concurrently. There are no fencing tokens, so failover is **at-least-once**: events processed after the last stored checkpoint but before the failure will be processed again by the new active instance.

Make sure the group's event handlers are idempotent, as described in the [checkpoint documentation](../checkpoint#checkpoint-commit-handler). For read model projections this is normally automatic; for integration event publishing, consider using the [Gateway](../../gateway) with an idempotent producer.

:::note[Health checks]
Holding instances don't run the group's subscriptions and report nothing for them, which keeps holding replicas in the load balancer rotation so they can take over immediately on failover. When an instance is demoted cleanly — the lease was lost to a successor or the host is shutting down — it removes its subscriptions' health reports, so no stale state is left behind. When the instance's own subscriptions fail, the unhealthy report is kept until a later attempt succeeds, so a persistent failure stays visible on the health endpoint instead of being erased by each retry.
:::
