---
title: "Command API"
description: "Auto-generated HTTP API for command handling"
sidebar:
  order: 30
---

## Controller base

When using a command service from an HTTP controller, you'd usually inject the service as a dependency, and call it's `Handle` method using the request body:

```csharp title="Api/BookingCommandApi.cs"
[Route("/booking")]
public class CommandApi : ControllerBase {
    ICommandService<Booking> _service;

    public CommandApi(ICommandService<Booking> service) => _service = service;

    [HttpPost]
    [Route("book")]
    public async Task<ActionResult<Result>> BookRoom(
        [FromBody] BookRoom cmd, 
        CancellationToken cancellationToken
    ) {
        var result = await _service.Handle(cmd, cancellationToken);
        result Ok(result);
    }
}
```

The issue here is that the response is always `200 OK`, even if the command was rejected. The command service returns an [error result](../app-service#returned-and-thrown-errors) in that case, so we need to inspect the result and return a meaningful HTTP response.

Eventuous allows you to simplify the command handling in the API controller by providing a `CommandHttpApiBase<TAggregate>` abstract class, which implements the `ControllerBase` and contains the `Handle` method. The class takes `ICommandService<TAggregate>` as a dependency. The `Handle` method will call the command service, and also convert the handling result to `ActionResult<Result>`. Here are the rules for converting error results, which also apply to the [generated API](#generated-command-api):

| Result exception                                 | HTTP response               |
|--------------------------------------------------|-----------------------------|
| `OptimisticConcurrencyException`                 | 409 `Conflict`              |
| `AggregateNotFoundException` or `StreamNotFound` | 404 `NotFound`              |
| `DomainException`                                | 400 `BadRequest`            |
| Any other exception                              | 500 `Internal Server Error` |

All of these responses contain problem details.

The command service [throws](../app-service#returned-and-thrown-errors) when there's an unexpected failure, like an unavailable event store, or when the command has no handler. Eventuous doesn't convert these exceptions, so they get to the ASP.NET Core exception handling and end up as 500 without problem details. To get problem details for them too, configure it in your application:

```csharp title="Program.cs"
builder.Services.AddProblemDetails();

var app = builder.Build();
app.UseExceptionHandler();
```

Here is an example of a command API controller:

```csharp
[Route("/booking")]
public class CommandApi : CommandHttpApiBase<Booking> {
    public CommandApi(ICommandService<Booking> service) : base(service) { }

    [HttpPost]
    [Route("book")]
    public Task<ActionResult<Result>> BookRoom(
        [FromBody] BookRoom cmd, 
        CancellationToken cancellationToken
    ) => Handle(cmd, cancellationToken);
}
```

We recommend using the `CommandHttpApiBase` class when you want to handle commands using the HTTP API.

When using [functional services](../func-service) you can use the `CommandHttpApiBaseFunc` base class, which works exactly the same way:

```csharp
[Route("/booking")]
public class CommandApi : CommandHttpApiBaseFunc<Booking> {
    public CommandApi(IFuncCommandService<Booking> service) : base(service) { }

    [HttpPost]
    [Route("book")]
    public Task<ActionResult<Result>> BookRoom(
        [FromBody] BookRoom cmd, 
        CancellationToken cancellationToken
    ) => Handle(cmd, cancellationToken);
}
```

## Generated command API

Eventuous can use your command service to generate a command API. Such an API will accept JSON models matching the application service command contracts, and pass those commands as-is to the application service. This feature removes the need to create API endpoints manually using controllers or .NET minimal API. 

To use generated APIs, you need to add the `Eventuous.Extensions.AspNetCore` package.

All the auto-generated API endpoints will use the `POST` HTTP method.

### Annotating commands

For Eventuous to understand what commands need to be exposed as API endpoints and on what routes, those commands need to be annotated by the `HttpCommand` attribute. The attribute's type parameter is the state type of the command service that handles the command:

```csharp
[HttpCommand<BookingState>(Route = "payment")]
public record ProcessPayment(string BookingId, float PaidAmount);
```

You can skip the `Route` property, in that case Eventuous will use the command class name. For the example above the generated route would be `processPayment`. We recommend specifying the route explicitly as you might refactor the command class and give it a different name, and it will break your API if the route is auto-generated.

Another way to specify the state type for a group of commands is to annotate the parent class (command container):

```csharp
[HttpCommands<BookingState>]
public static class BookingCommands {
    [HttpCommand(Route = "payment")]
    public record ProcessPayment(string BookingId, float PaidAmount);
}
```

In such case, Eventuous will treat all the commands defined inside the `BookingCommands` static class as commands operating on `BookingState`.

You don't need to specify the state type if you map the command explicitly using `MapCommand` (see below). Commands without a state type can't be [discovered](#discover-commands).

Finally, you don't need to annotate the command at all if you use the explicit command registration with the route parameter.

### Registering commands

There are several extensions for `IEndpointRouteBuilder` that allow you to register HTTP endpoints for one or more commands.

#### Single command

The simplest way to register a single command is to make it explicitly in the bootstrap code:

```csharp
var builder = WebApplication.CreateBuilder();

// Register the app service
builder.Services.AddCommandService<BookingService, BookingState>();

var app = builder.Build();

// Map the command to an API endpoint
app.MapCommand<ProcessPayment, BookingState>("payment");

app.Run();

record ProcessPayment(string BookingId, float PaidAmount);
```

If you annotate the command with the `HttpCommand` attribute, and specify the route, you can avoid providing the route when registering the command:

```csharp
app.MapCommand<ProcessPayment, BookingState>();

...

[HttpCommand(Route = "payment")]
public record ProcessPayment(string BookingId, float PaidAmount);
```

#### Multiple commands for one state type

You can also register multiple commands for the same state type, without a need to provide the state type in the command annotation. To do that, use the `MapCommands` extension that creates a `CommandServiceRouteBuilder`, then register commands using that builder:

```csharp
app
    .MapCommands<BookingState>()
    .MapCommand<ProcessPayment>()
    .MapCommand<ApplyDiscount>("discount");

...

// route specified in the annotation
[HttpCommand(Route = "payment")] 
public record ProcessPayment(string BookingId, float PaidAmount);

// No annotation needed
public record ApplyDiscount(string BookingId, float Discount);
```

#### Discover commands

There are two extensions that map annotated commands automatically. They don't scan assemblies: a source generator finds the annotated commands when your project is compiled, and registers them when the assembly is initialized.

Only commands with a state type can be discovered. Set it with `HttpCommand<TState>` on the command, or with `HttpCommands<TState>` on the container class.

`MapDiscoveredCommands<TState>` maps the commands of one state type:

```csharp
app.MapDiscoveredCommands<BookingState>();

...

[HttpCommand<BookingState>(Route = "payment")]
public record ProcessPayment(string BookingId, float PaidAmount);
```

`MapDiscoveredCommands` maps the discovered commands of all state types:

```csharp
app.MapDiscoveredCommands();

...

[HttpCommand<BookingState>(Route = "bookings/payment")]
public record ProcessPayment(string BookingId, float PaidAmount);

[HttpCommands<PaymentState>]
public static class PaymentCommands {
    [HttpCommand(Route = "payments/register")]
    public record RegisterPayment(string PaymentId, string Provider, float Amount);

    [HttpCommand(Route = "payments/refund")]
    public record RefundPayment(string PaymentId);
}
```

Both extensions accept the command types that shouldn't be mapped:

```csharp
app.MapDiscoveredCommands(typeof(PaymentCommands.RefundPayment));
```

### Diagnostics

The package includes compile-time checks for annotated commands:

| Rule | Severity | Reported when |
|---|---|---|
| `EVTA001` | Warning | The state type of the command doesn't match the state type of the route builder |
| `EVTA002` | Warning | The route in the `HttpCommand` attribute doesn't match the route given to `MapCommand` |
| `EVTA003` | Error | Several commands have the same route |
| `EVTA004` | Error | The state type of the command doesn't match the state type of its container class |
| `EVTA005` | Info | The command has no state type, so `MapDiscoveredCommands` won't map it |

You can ignore `EVTA005` for commands that you map explicitly with `MapCommand`. Otherwise, add the state type to the command or to its container class.

### Using HttpContext data

Commands processed by the command service might include properties that aren't provided by the API client, but are available in the `HttpContext` object. For example, you can think about the user that is making the request. The details about the user, and the user claims, are available in `HttpContext`.

You can instruct Eventuous to enrich the command before it gets sent to the command service, using the `HttpContext` data. In that case, you also might want to hide the command property from being exposed to the client in the OpenAPI spec.

To hide a property from being exposed to the client, use the `JsonIgnore` attribute:

```csharp
[HttpCommand(Route = "book")]
public record BookRoom(string RoomId, string BookingId, [property: JsonIgnore] string UserId);
```

Then, you can use the `HttpContext` data in your command:

```csharp
app
    .MapCommands<BookingState>()
    .MapCommand<BookRoom>((cmd, ctx) => cmd with { UserId = ctx.User.Identity.Name });
```

When the command is mapped to the API endpoint like that, and the property is ignored, the OpenAPI specification won't include the ignored property, and the command service will get the command populated with the user id from `HttpContext`.
