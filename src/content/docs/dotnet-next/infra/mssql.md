---
title: "Microsoft SQL Server"
description: "Supported Microsoft SQL Server infrastructure"
sidebar:
  order: 4
---

Microsoft SQL Server is a popular choice for storing queryable application data. Many organizations that use .NET as their preferred stack also use SQL Server.

Eventuous supports SQL Server as an event store and also allows subscribing to the global event log and to individual streams using catch-up subscriptions.

## Data model

Eventuous uses a single table to store events. The table name is `Messages`. In addition, another table called `Streams` is used to control the stream existence, and store the last event number for each stream. In the `Messages` table, events and metadata are stored as `NVARCHAR(max)` columns. The table schema is as follows:

```sql
MessageId      UNIQUEIDENTIFIER      NOT NULL,
MessageType    NVARCHAR(128)         NOT NULL,
StreamId       INT                   NOT NULL,
StreamPosition INT                   NOT NULL,
GlobalPosition BIGINT IDENTITY (0,1) NOT NULL,
JsonData       NVARCHAR(max)         NOT NULL,
JsonMetadata   NVARCHAR(max),
Created        DATETIME2
```

For subscriptions, Eventuous adds a table called `Checkpoints` that stores the last processed event number for each subscription. It is then used by the checkpoint store implementation for SQL Server.

## Event persistence

Before using SQL Server as an event store, you need to register the SQL Server-based event store implementation.
For that to work, you'd also need to register an SQL Server connection detail used to create connections to the database.
Eventuous provides a few overloads for `AddEventuousSqlServer` registration extension to do that.

One way to register the connection details is to provide a connection string and, optionally, the schema name:

```csharp title="Program.cs"
builder.Services.AddEventuousSqlServer(connectionString, "mySchema", true);
```

If the schema name is not provided, the default schema name (`eventuous`) will be used.

Another way to register the connection details is by using configuration options. For example, you can add the following to the settings file:

```json title="appSettings.json"
{
  "SqlServerStore": {
    "Schema": "mySchema",
    "ConnectionString": "Server=127.0.0.1,57456;Database=master;User Id=sa;Password=password;TrustServerCertificate=True",
    "InitializeDatabase": true
  }
}
```

Then, use the configuration section to register the connection details:

```csharp title="Program.cs"
builder.Services.AddEventuousSqlServer(
    builder.Configuration.GetSection("SqlServerStore")
);
```

The `InitializeDatabase` setting tells Eventuous to create or upgrade the schema when the application starts. See [Database schema](#database-schema).

Next, you need to register the SQL Server event store:

```csharp
builder.Services.AddEventStore<SqlServerStore>();
```

When that's done, Eventuous will use SQL Server for persistence in command services.

:::note
At this moment, the SQL Server event store implementation doesn't support stream truncation.
:::

## Database schema

The database schema has a version, and Eventuous keeps it in the `SchemaVersions` table. When the application starts, one of these things happens:

- With `InitializeDatabase` set to `true`, Eventuous creates the schema or upgrades it to the version that the application needs.
- With `InitializeDatabase` set to `false`, which is the default, Eventuous only checks the version. If the database is older than the application needs, or has no version, the application stops with `SchemaVersionException`.

To create or upgrade the schema from a deployment step, call `CreateSchema`:

```csharp
await new Schema("eventuous").CreateSchema(connectionString, log, cancellationToken);
```

It runs in one transaction and is safe to run every time. If several instances do it at once, they wait for each other. A database with a newer version isn't changed, and the application works with it.

The check is part of `AddEventuousSqlServer`. If you create the store without it, call `CheckVersion` with the same arguments.

To upgrade a database from 0.17 or earlier, see [Upgrading to 1.0](../../upgrading-to-1-0).

### Permissions

The login that creates or upgrades the schema needs to change the schema, and to read and add rows in `SchemaVersions`. A member of `db_owner` can do all of it.

The `db_ddladmin` role isn't enough on its own: it can't create the schema for `dbo`, and it can't read or add rows. For a new database, an administrator can prepare the schema for such a login:

```sql
CREATE SCHEMA eventuous AUTHORIZATION dbo;
GO
GRANT SELECT, INSERT ON SCHEMA::eventuous TO [deploy_login];
```

This also lets the login read and add events. To avoid that, let an administrator run `CreateSchema` the first time, and then grant the permissions only on the version table:

```sql
GRANT SELECT, INSERT ON eventuous.SchemaVersions TO [deploy_login];
```

The application's user needs `SELECT` on `SchemaVersions` for the check. If a `db_owner` member created the schema, all users already have it. Otherwise, grant it:

```sql
GRANT SELECT ON eventuous.SchemaVersions TO [my_app_user];
```

## Subscriptions

Eventuous supports two types of subscriptions to SQL Server: global and stream. The global subscription is a catch-up subscription, which means that it reads all events from the beginning of the event log. The stream subscription is also a catch-up subscription, but it only reads events from a specific stream.

Both subscription types use continuous polling to check for new events.

### Registering subscriptions

Registering a global log subscription is similar to [KurrentDB](../esdb#all-stream-subscription). The only difference is the subscription and the options types:

```csharp title="Program.cs"
builder.Services.AddSubscription<SqlServerAllStreamSubscription, SqlServerAllStreamSubscriptionOptions>(
    "BookingsProjections",
    b => b
        .AddEventHandler<BookingStateProjection>()
        .AddEventHandler<MyBookingsProjection>()
);
```

When you register a subscription to a single stream, you need to configure the subscription options to specify the stream name:

```csharp title="Program.cs"
builder.Services.AddSubscription<SqlServerStreamSubscription, SqlServerStreamSubscriptionOptions>(
    "StreamSubscription",
    b => b
        .Configure(x => x.StreamName = "my-stream")
        .AddEventHandler<StreamSubscriptionHandler>()
);
```

As subscriptions use the SQL Server connection details for opening the connection, there's no need to register additional dependencies apart from calling `AddEventuousSqlServer` as described in [event persistence](#event-persistence) section above.

### Checkpoint store

Catch-up subscriptions need a [checkpoint](../../subscriptions/checkpoint). You can register the checkpoint store using `AddCheckpointStore<T>`, and it will be used for all subscriptions in the application.

Remember to store the checkpoint in the same database as the read model.
For example, if you use Postgres as an event store, and project events to read models in MongoDB, you need to use the `MongoCheckpointStore`.
Eventuous also has a checkpoint store implementation for SQL Server (`SqlServerCheckpointStore`), which you can use if you project events to SQL Server.

When using the SQL Server checkpoint store, you can register it using a dedicated extension function:

```csharp
builder.Services.AddSqlServerCheckpointStore();
```

This registration function will use the schema name provided when you register the connection details using `AddEventuousSqlServer`.
If checkpoints need to be stored in another SQL Server instance, database, or schema, you'd need to register an instance of `SqlServerCheckpointStoreOptions` to configure that:

```csharp
builder.Services.AddSingleton(
    new SqlServerCheckpointStoreOptions(anotherConnectionString, anotherSchema)
);
builder.Services.AddSqlServerCheckpointStore();
```

When you also plan to use a different SQL Server database (not the one where events are stored) for both checkpoints and read models,
you can override the `SqlServerConnectionOptions` that are used by both checkpoint store and projectors (see below). It _must_ be done before calling `AddEventuousSqlServer`.

```csharp
builder.Services.AddSingleton(
    new SqlServerCheckpointStoreOptions(anotherConnectionString, anotherSchema)
);
builder.Services.AddSqlServerCheckpointStore();
builder.Services.AddEventuousSqlServer(
    builder.Configuration.GetSection("SqlServerStore")
);
```

Connection details from `SqlServerConnectionOptions` are used by default by the checkpoint store and projectors.

### Gap handling

An append takes its global position before it commits, and SQL Server doesn't reuse the position if the append rolls back. Both open and rolled back appends therefore leave gaps in the global event log. `SqlServerAllStreamSubscription` waits at these gaps, so events that commit later are not silently skipped. The gap policy has three options:

| Option | Default | Behavior |
|---|---|---|
| `GapHandlingTimeoutMs` | `null` | Optional delay before the subscription attempts to fill the gap with a tombstone |
| `GapSkipTimeoutMs` | `null` | Optional elapsed-time limit after which the missing position is abandoned |
| `GapAgeThresholdMs` | `3600000` (one hour) | Ignore a gap when the event following it is older than this threshold |

With the default configuration, a rolled back append can hold the subscription for up to an hour. Set `GapHandlingTimeoutMs` to fill such gaps sooner:

```csharp title="Program.cs"
builder.Services.AddSubscription<SqlServerAllStreamSubscription, SqlServerAllStreamSubscriptionOptions>(
    "BookingsProjections",
    b => b
        .Configure(x => x.GapHandlingTimeoutMs = 5000)
        .AddEventHandler<BookingStateProjection>()
);
```

The tombstone can't replace an event of an append that has already written its row. If that append is still open, the subscription keeps waiting and tries again. Don't set the timeout close to zero, though: if the tombstone takes the position before a slow append writes its row, the append fails and rolls back.

Gaps are filled one position at a time. SQL Server can skip a large range of positions after an unexpected restart, and such a gap will most likely be released by `GapAgeThresholdMs` instead.

Set `GapSkipTimeoutMs` only when advancing past a gap is more important than processing every event; a transaction that commits after the timeout can otherwise have its event skipped.

With both `GapHandlingTimeoutMs` and `GapSkipTimeoutMs` set, the result of the latest attempt to fill the position decides what happens when the skip timeout expires:

| Latest attempt | What the subscription does |
|---|---|
| The position is filled | Reads it with the next poll |
| The append might still be open | Holds at the gap and tries again |
| The attempt failed, for example, because of a missing permission or a lost connection | Skips that position. An append that is still open can have its event skipped |

Each missing position gets its own attempt. `GapAgeThresholdMs` releases the gap regardless of these results.

Tombstones are rows in the `Messages` table with the message type `$tombstone`, in the `__tombstones__` stream. Eventuous subscriptions don't pass them to event handlers. If you query the table directly, ignore these rows.

#### Database changes and permissions

Complete these steps before you set `GapHandlingTimeoutMs`:

1. [Create or upgrade the database schema](#database-schema), which adds the `try_insert_tombstone` procedure.
2. Give the application's database user permission to run the procedure and to alter the `Messages` table. SQL Server requires `ALTER` for inserting a row at a specific global position.

```sql
GRANT EXECUTE ON eventuous.try_insert_tombstone TO [my_app_user];
GRANT ALTER ON eventuous.Messages TO [my_app_user];
```

If the procedure or a permission is missing, the subscription doesn't stop. It logs a warning for each failed attempt and tries again, until `GapSkipTimeoutMs`, if set, or `GapAgeThresholdMs` releases the gap.

### Projections

You can use SQL Server both as an event store and as a read model store. In that case, you can use the same connection factory for both the event store, the checkpoint store, and the projector.

Eventuous provides a simple projector base class, which allows you to emit SQL statements for the events you want to project, and the projector will execute them.

Consider the following table schema for the query model:

```sql
IF OBJECT_ID('__schema__.Bookings', 'U') IS NULL
BEGIN
  CREATE TABLE __schema__.Bookings (
    BookingId VARCHAR(1000) NOT NULL PRIMARY KEY,
    CheckinDate DATETIME2,
    Price NUMERIC(10,2)
  );
END
```

You can project the `BookingImported` event to this table using a simple projector:

```csharp title="ImportingBookingsProjector.cs"
public class ImportingBookingsProjector : SqlServerProjector {
    public ImportingBookingsProjector(SqlServerConnectionOptions options) : base(options) {
        var insert = $"""
                      INSERT INTO {options.Schema}.Bookings
                      (BookingId, CheckinDate, Price)
                      VALUES (@BookingId, @CheckinDate, @Price)
                      """;

        On<BookingEvents.BookingImported>(
            (connection, ctx) =>
                Project(
                    connection,
                    insert,
                    new SqlParameter("@BookingId", ctx.Stream.GetId()),
                    new SqlParameter("@CheckinDate", ctx.Message.CheckIn.ToDateTimeUnspecified()),
                    new SqlParameter("@Price", ctx.Message.Price)
                )
        );
    }
}
```

There, `Project` is a small helper function that creates a command from a given connection, sets the command type to `Text`, assigns the given SQL statement, and adds parameters to the command. It then returns the command, so it can be executed by the projector.

You can then register the projector as a subscription handler:

```csharp title="Program.cs"
builder.Services.AddSubscription<SqlServerAllStreamSubscription, SqlServerAllStreamSubscriptionOptions>(
    "ImportedBookingsProjections",
    b => b
        .UseCheckpointStore<SqlServerCheckpointStore>()
        .AddEventHandler<ImportingBookingsProjector>()
);
```

:::note
You only need to explicitly specify the subscription checkpoint store with `UseCheckpointStore` if your application uses different checkpoint stores for different subscriptions.
At this moment, there is no way to use different checkpoint store options for each subscription in the same application, they will all use the same `SqlServerCheckpointStoreOptions` or `SqlServerConnectionOptions`.
:::

Note that the `insert` operation in the projection is not idempotent, so if the event is processed twice because there was a failure, the projector will throw an exception. It would not be an issue when the subscription uses the default setting that tells it not to stop when the handler fails. If you want to ensure that failures force the subscription to throw, you can change the subscription option `ThrowOnError` to `true`, and make the operation idempotent by using "insert or update".
