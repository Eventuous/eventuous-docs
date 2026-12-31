---
title: "Upgrading to 1.0 (Preview)"
description: "Upgrade the database schema for the SQL Server, PostgreSQL, and SQLite stores."
sidebar:
  order: 2
---

This page is for applications that use the [SQL Server](../infra/mssql), [PostgreSQL](../infra/postgres), or [SQLite](../infra/sqlite) store. Their databases must be upgraded before the application can start with Eventuous 1.0. For all other changes, see [What's new](../whats-new).

## What changes

The database schema now has a version, and the application checks it at startup. If the database is older than the application needs, or has no version, the application stops with `SchemaVersionException`. Databases created with 0.17 or earlier have no version.

- **With `InitializeDatabase` set to `true`**, the application upgrades the database when it starts.
- **With `InitializeDatabase` set to `false`**, which is the default, you need to upgrade the database before you deploy the application.

You can upgrade directly from any earlier version. Events and checkpoints are kept.

## Upgrade steps

1. Back up the database.
2. Check who runs the upgrade. For SQL Server, it must be a [member of `db_owner`](#sql-server).
3. If your old instances run with `InitializeDatabase` set to `true`, stop them or turn the option off. See [Old instances](#old-instances).
4. [Upgrade the database](#upgrade-the-database).
5. Deploy the application with Eventuous 1.0.

### Upgrade the database

If you use `InitializeDatabase`, there's nothing to run: the first instance that starts upgrades the database, and the others wait for it.

Otherwise, call `CreateSchema` from a deployment step, such as a small console application. Use the same schema name as the application, and a login that can change the schema.

```csharp title="SQL Server"
using Eventuous.SqlServer;

await new Schema("eventuous").CreateSchema(connectionString, log: null, CancellationToken.None);
```

```csharp title="PostgreSQL"
using Eventuous.Postgresql;
using Npgsql;

await using var dataSource = NpgsqlDataSource.Create(connectionString);
await new Schema("eventuous").CreateSchema(dataSource, log: null);
```

```csharp title="SQLite"
using Eventuous.Sqlite;

await new Schema("eventuous").CreateSchema(connectionString, log: null, CancellationToken.None);
```

Pass an `ILogger<Schema>` instead of `null` to see which scripts run.

The upgrade runs in one transaction. If it fails, the database stays as it was, and you can run it again. Keep this step in your deployments, because later versions can also change the schema. It's safe to run every time.

### Old instances

Instances with an earlier Eventuous version can keep working with the upgraded database, so you can replace them gradually.

The exception is an old instance that restarts with `InitializeDatabase` set to `true`. It doesn't know about schema versions, and puts its own procedures back. They stay until `CreateSchema` runs again, or until a 1.0 instance starts with `InitializeDatabase` set to `true`. If a PostgreSQL instance older than 0.16 does this, new instances can't append events until then.

## SQL Server

### Permissions for the upgrade

Upgrade an existing database as a member of `db_owner`. The upgrade adds a new append procedure and gives it the permissions of the old one. The `db_ddladmin` role can't see those permissions, so the upgrade fails without changing anything.

For later upgrades and new databases, `db_owner` is still the simplest choice. To use a login with the `db_ddladmin` role instead, see [SQL Server permissions](../infra/mssql#permissions).

### Event order

Before 1.0, SQL Server didn't guarantee that events appended together were stored in the order they were produced. They now always are. Events that are already stored don't change. ([#678](https://github.com/Eventuous/eventuous/pull/678))

This uses the new `append_ordered_events` procedure, so a 1.0 application can't append events until the database is upgraded. Old instances still use `append_events`, without this guarantee.

### Deadlocks

The upgrade replaces some indexes, which can deadlock with an append from a running application (error 1205). If the upgrade is the one that fails, run it again. With `InitializeDatabase`, Eventuous retries on its own. To avoid this, upgrade when there's little traffic.

## PostgreSQL

- The upgrade removes the `events_stream_idx` index, because another index already covers it. This briefly blocks reads and writes in the `messages` table.
- In databases created before 0.16, the upgrade removes the old version of the `append_events` function. If you granted permissions on that function to specific users, grant them again on the new one.
- Eventuous now upgrades and checks the database with the registered `NpgsqlDataSource`, including the changes you make in `configureBuilder`. Before, it only used the connection string. If the data source has a user that can't change the schema, set `InitializeDatabase` to `false` and upgrade from a deployment step.

## Troubleshooting

`SchemaVersionException` has the schema name in `Schema`, the version found in `DatabaseVersion`, and the version that the application needs in `RequiredVersion`.

| `DatabaseVersion` | Cause | What to do |
|---|---|---|
| `0` | The database has no version, or the schema name is wrong. In SQL Server, also when the user can't see the version table | Upgrade the database, or check the schema name. If the upgrade has already run, grant the permission below |
| Lower than `RequiredVersion` | The database is older than the application | Upgrade the database |
| `null` | The application's user can't read the version | Grant the permission below |

The upgrade lets all database users read the version table. In SQL Server, that only works if the login may grant permissions, which `db_ddladmin` can't. If the application's user can't read the version, grant it:

```sql title="SQL Server"
GRANT SELECT ON eventuous.SchemaVersions TO [my_app_user];
```

```sql title="PostgreSQL"
grant usage on schema eventuous to my_app_user;
grant select on eventuous.schema_versions to my_app_user;
```

If the database can't be reached at startup, the application logs a warning and starts without the check.
