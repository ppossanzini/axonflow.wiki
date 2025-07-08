AxonFlow is a derivative work of MediatR (version 12.5.0). It adds support for automatic out-of-process communication to enable microservice communication without changes to your code.

The goal is to avoid manual management of communication between microservices and to delegate the knowledge of where a specific message should be handled to the mediation layer.

If you're accustomed to using the Mediator and CQRS patterns in your applications, AxonFlow will allow you to break down your monolithic application into microservices with very little effort.


## Setup

Install the package via NuGet first: 
`Install-Package AxonFlow`

AxonFlow directly references `Microsoft.Extensions.DependencyInjection.Abstractions` leveraging `IServiceProvider`. Typical usage is to use `IServiceCollection` directly:

```csharp
services.AddAxon(cfg => {
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);
});
```

This method registers the known Axon types:

- `IAxon` as transient
- `ISender` as transient
- `IPublisher` as transient

For each assembly registered, the `AddAxon` method will scan those assemblies for Axon types (excluding behaviors):

- `IRequestHandler<,>` concrete implementations as transient
- `IRequestHandler<>` concrete implementations as transient
- `INotificationHandler<>` concrete implementations as transient
- `IStreamRequestHandler<>` concrete implementations as transient
- `IRequestExceptionHandler<,,>` concrete implementations as transient
- `IRequestExceptionAction<,>)` concrete implementations as transient

Behaviors and pre/post processors must be registered explicitly through the `AddXyz` methods.

## Basics

Axon has two kinds of messages it dispatches:
* Request/response messages, dispatched to a single handler
* Notification messages, dispatched to multiple handlers

### Request/response

The request/response interface handles both command and query scenarios. First, create a message:
```csharp
public class Ping : IRequest<string> { }
```
Next, create a handler:
```csharp
public class PingHandler : IRequestHandler<Ping, string>
{
    public Task<string> Handle(Ping request, CancellationToken cancellationToken)
    {
        return Task.FromResult("Pong");
    }
}
```

Finally, send a message through the mediator:

```csharp
var response = await axon.Send(new Ping());
Debug.WriteLine(response); // "Pong"
```
In the case your message does not require a response, implement the non-generic `IRequest` interface and subsequent handler:
```csharp
public class OneWay : IRequest { }
public class OneWayHandler : IRequestHandler<OneWay>
{
    public Task Handle(OneWay request, CancellationToken cancellationToken)
    {
        // do work
        return Task.CompletedTask;
    }
}
```

#### Request types

There are four flavors of requests in Axon - ones that return a value, ones that do not, one that optionally wait for response with a response value, and one that optionally wait for response but without a response value:

 - `IRequest<TResponse>` - the request returns a value
 - `IRequest` - the request does not return a value
 - `INonBlockingRequest` - the request that optionally wait for response and does not return a value
 - `INonBlockingRequest<TResponse>` - the request that optionally wait for response and return a value

Each request type has its own handler interface:

 - `IRequestHandler<TRequest, TResponse>` - implement this and return `Task<TResponse>` to handle requests that need to return a Value (`IRequest<TResponse>` and `INonBlockingRequest<TResponse>`)

Then for requests without return values:

 - `IRequestHandler<TRequest>` - implement this and you will return `Task` to handle requests that does not need to return a Value (`IRequest` and `INonBlockingRequest`)




### Streams and AsyncEnumerables

To create a stream from a request, first implement the stream request and its response:

- `IStreamRequest<TResponse>`

    ```cs
    public sealed class CounterStreamRequest : IStreamRequest<int> { }
    ```

Stream request handlers are separate from the normal `IRequestHandler` and require implementing:

- `IStreamRequestHandler<TRequest, TResponse>`

    ```cs
    public sealed class CounterStreamHandler : IStreamRequestHandler<CounterStreamRequest, int>
    {
        public async IAsyncEnumerable<int> Handle(CounterStreamRequest request, [EnumeratorCancellation] CancellationToken cancellationToken)
        {
            int count = 0;
            while (!cancellationToken.IsCancellationRequested)
            {
                await Task.Delay(500, cancellationToken);
                yield return count;
                count++;
            }
        }
    }
    ```

Unlike normal request handlers that return a single `TResponse`, a stream handler returns an `IAsyncEnumerable<TResponse>`:

```csharp
IAsyncEnumerable<TResponse> Handle(TRequest request, CancellationToken cancellationToken);
```

To create a stream request handler, create a class that implements `IStreamRequestHandler<TRequest, TResponse>` and implement the above Handle method.

Finally, send a stream message through the mediator:

```cs
    CancellationTokenSource cts = new();
    int count = 10;
    await foreach (var item in axon.CreateStream<int>(new CounterStreamRequest(), cts.Token))
    {
        count--;
        if (count == 0)
        {
            cts.Cancel();
        }
        Debug.WriteLine(item);
    }
```

### Notifications

For notifications, first create your notification message:

```csharp
public class Ping : INotification { }
```

Next, create zero or more handlers for your notification:

```csharp
public class Pong1 : INotificationHandler<Ping>
{
    public Task Handle(Ping notification, CancellationToken cancellationToken)
    {
        Debug.WriteLine("Pong 1");
        return Task.CompletedTask;
    }
}

public class Pong2 : INotificationHandler<Ping>
{
    public Task Handle(Ping notification, CancellationToken cancellationToken)
    {
        Debug.WriteLine("Pong 2");
        return Task.CompletedTask;
    }
}
```

Finally, publish your message via the mediator:

```csharp
await axon.Publish(new Ping());
```


### Non Blocking Requests


Non-blocking requests are a special type of request useful when you're using Axon to implement message dispatching across microservices. They help send a message that should be handled like a request, but you don't need to wait for the remote code execution to complete.

In this case you can use `axon.Send` to wait the response or `axon.Publish` to send the message but 

If are implementing `INonBlockingRequest` you can use 
```cs
public class Ping : INonBlockingRequest<string> { }

...

var response = await axon.Send(new Ping()); // to wait the execution and obtain the response
await axon.Publish(new Ping()); // to publish the message but not await for the response. 

```



#### Custom notification publishers

Axon supports custom publish strategies:

```csharp
public interface INotificationPublisher
{
    Task Publish(IEnumerable<NotificationHandlerExecutor> handlerExecutors, INotification notification,
        CancellationToken cancellationToken);
}
```

Custom publish strategies are injected into the `Axon` class, and are registered with `AddAxon`:

```charp
services.AddAxon(cfg => {
    cfg.RegisterServicesFromAssemblyContaining<Program>();
    cfg.NotificationPublisher = new MyCustomPublisher(); // this will be singleton
    cfg.NotificationPublisherType = typeof(MyCustomPublisher); // this will be the ServiceLifetime
});
```

There are two built-in notification publishers:

- `ForeachAwaitPublisher` - the default, existing implementation
- `TaskWhenAllPublisher` - awaits `Task.WhenAll` for all notification handler tasks. Does NOT use `Task.Run`

Custom notification publishers can also use the handler instance to do custom logic like ordering, skipping handlers, etc. The handler instance is on the `NotificationHandlerExecutor` class, as well as the delegate to call the handler instance itself.

## Auto register Generic Requests and Handlers

### Configuration 

```csharp
 /// <summary>
 /// Configure the maximum number of type parameters that a generic request handler can have. To Disable this constraint, set the value to 0.
 /// </summary>
 public int MaxGenericTypeParameters { get; set; } = 10;

 /// <summary>
 /// Configure the maximum number of types that can close a generic request type parameter constraint.  To Disable this constraint, set the value to 0.
 /// </summary>
 public int MaxTypesClosing { get; set; } = 100;

 /// <summary>
 /// Configure the Maximum Amount of Generic RequestHandler Types Axon will try to register.  To Disable this constraint, set the value to 0.
 /// </summary>
 public int MaxGenericTypeRegistrations { get; set; } = 125000;

 /// <summary>
 /// Configure the Timeout in Milliseconds that the GenericHandler Registration Process will exit with error.  To Disable this constraint, set the value to 0.
 /// </summary>
 public int RegistrationTimeout { get; set; } = 15000;

 /// <summary>
 /// Flag that controlls whether Axon will attempt to register handlers that containg generic type parameters.
 /// </summary>
 public bool RegisterGenericHandlers { get; set; } = false;
```
### Implementation

Requests can be made generic such that work done to or for specific type arguments can be written once towards an abstraction.

```csharp
//you can also configure other values shown above here as well
builder.Services.AddAxon(cfg => 
{
    cfg.RegisterGenericHandlers = true;
    cfg.RegisterServicesFromAssembly(typeof(GenericPing<>).Assembly);
});
```

```csharp
public interface IPong 
{
    string? Message { get; }
}

public class Pong : IPong
{
    public string? Message { get; set; }
}

//generic request definition
public class GenericPing<T> : IRequest<T>
    where T : class, IPong
{
    public T? Pong { get; set; }
}

//generic request handler
public class GenericPingHandler<T> : IRequestHandler<GenericPing<T>, T>
    where T : class, IPong
{
    public Task<T> Handle(GenericPing<T> request, CancellationToken cancellationToken) => Task.FromResult(request.Pong!);
}

//usage
var pong = await axon.Send(new GenericPing<Pong>{ Pong = new() { Message = "Ping Pong" } });
Console.WriteLine(pong.Message); //would output "Ping Pong"
```
#### Notes
* All assemblies from which your generic handlers, requests, or type parameters must be added to be registered.
* To use primitives as generic types in requests and handlers you will need to include the assembly in which they are defined I.E. `typeof(int).Assembly`.

## Polymorphic dispatch

Handler interfaces are contravariant:

```csharp
public interface IRequestHandler<in TRequest, TResponse> where TRequest : IRequest<TResponse>
{
    Task<TResponse> Handle(TRequest message, CancellationToken cancellationToken);
}

public interface INotificationHandler<in TNotification>
{
    Task Handle(TNotification notification, CancellationToken cancellationToken);
}
```

Containers that support generic variance will dispatch accordingly. For example, you can have an `INotificationHandler<INotification>` to handle all notifications.

## Async
Send/publish are asynchronous from the `IAxon` side, with corresponding synchronous and asynchronous-based interfaces/base classes for requests/responses/notification handlers.

Your handlers can use the async/await keywords as long as the work is awaitable:

```csharp
public class PingHandler : IRequestHandler<Ping, Pong>
{
    public async Task<Pong> Handle(Ping request, CancellationToken cancellationToken)
    {
        await DoPong(); // Whatever DoPong does
    }
}
```

You will also need to register these handlers with the IoC container of your choice, similar to the synchronous handlers shown above.

## Exceptions handling 

### Exception handler pipeline step

Exception handler implemented by using `IPipelineBehavior` concept. It requires to add the `RequestExceptionProcessorBehavior` to the request execution Pipeline. This behavior is not registered unless `AddAxon` finds request exception behaviors.

```cs
namespace Axon.Pipeline;

/// <summary>
/// Behavior for executing all <see cref="IRequestExceptionHandler{TRequest,TResponse,TException}"/> instances
///     after an exception is thrown by the following pipeline steps
/// </summary>
/// <typeparam name="TRequest">Request type</typeparam>
/// <typeparam name="TResponse">Response type</typeparam>
public class RequestExceptionProcessorBehavior<TRequest, TResponse, TException> : IRequestExceptionHandler<TRequest, TResponse, TException>
    where TRequest : notnull
{
```
 
### Exception action pipeline step

Exception action implemented by using `IPipelineBehavior` concept. It requires to add the `RequestExceptionActionProcessorBehavior` to the request execution Pipeline.
If place `RequestExceptionActionProcessorBehavior` before `RequestExceptionProcessorBehavior`, actions will be called only for unhandled exceptions. 

```cs
namespace Axon.Pipeline;

/// <summary>
/// Behavior for executing all <see cref="IRequestExceptionAction{TRequest,TException}"/> instances
///     after an exception is thrown by the following pipeline steps
/// </summary>
/// <typeparam name="TRequest">Request type</typeparam>
/// <typeparam name="TResponse">Response type</typeparam>
public class RequestExceptionActionProcessorBehavior<TRequest, TResponse> : IRequestExceptionAction<TRequest, TException>
    where TRequest : notnull
{
```
 
### Handlers and actions priority execution

All available handlers/actions will be sorted by applying next rules:

 - The handler/action has a higher priority if it belongs to the current assembly (same assembly with request) and the other is not. If none of the objects belong to the current assembly, they can be considered equal. If both objects belong to the current assembly, they can't be compared only by this criterion - compare by next rule;
 - The handler/action has a higher priority if it belongs to the current/child request namespace and the other is not. If both objects belong to the current/child request namespace, they can be considered equal. If none of the objects belong to the current/child request namespace, they can't be compared by this criterion - compare by next rule;
 - The handler/action has a higher priority if it namespace is part of the current location (request namespace) and the other is not. If both objects are part of the current location, the closest has higher priority. If none of the objects are part of the current location, they can be considered equal.



### Override handler/action

Create a new handler / action that inherits the handler / action that you want to override, and save it in accordance with the priority rules.


### Exception handler vs Exception action

 - All actions will be performed for the thrown exception. However, only one handler can handle the thrown exception;
 - The exception will be re-thrown after all actions are completed. But the exception can be handled by the exception handler, and the result will be returned to the caller;
 - The actions execution process faster. Because the exception handler works like `try / catch` block with several `catch` and search handlers for all base exceptions separately;
 - Both support priority sorting;
 - Both support overriding.

