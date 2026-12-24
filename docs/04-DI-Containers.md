# DI Containers

[← Dependency Injection Guide](../README.md) | [Previous: The composition root](03-Composition-Root.md) | [Next: Lifetimes →](05-Lifetimes.md)

A **DI container** (also called an **IoC container**) is a library that builds object graphs for you. You tell it which implementation goes with which abstraction, then ask for the top object. It works out the rest.

A container is an optional tool. Everything on the previous pages is DI without one.

## The three steps

| Step | What happens |
| --- | --- |
| **Register** | You record rules such as "when someone needs `INotifier`, use `EmailNotifier`" |
| **Resolve** | You ask for a type, and the container creates it along with everything it needs |
| **Release** | When the work is finished, the container disposes the objects it created |

## Building a tiny container

Containers can seem like magic. The core is one short recursive method:

```csharp
var container = new TinyContainer();
container.Register<INotifier, EmailNotifier>();
container.Register<IOrderRepository, SqlOrderRepository>();
container.Register<OrderService, OrderService>();

var orders = container.Resolve<OrderService>();
orders.Place("Desk lamp");

// Output:
// creating SqlOrderRepository
// creating EmailNotifier
// creating OrderService
// [db] Saved Desk lamp
// [email] Order placed: Desk lamp

public class TinyContainer
{
    private readonly Dictionary<Type, Type> _registrations = [];

    public void Register<TService, TImplementation>() where TImplementation : TService =>
        _registrations[typeof(TService)] = typeof(TImplementation);

    public TService Resolve<TService>() => (TService)Resolve(typeof(TService));

    private object Resolve(Type service)
    {
        if (!_registrations.TryGetValue(service, out var implementation))
            throw new InvalidOperationException($"Nothing registered for {service.Name}");

        // Look at the constructor to discover what this class needs
        var constructor = implementation.GetConstructors().Single();

        // Resolve each parameter the same way (this is the recursion)
        var arguments = constructor.GetParameters()
            .Select(parameter => Resolve(parameter.ParameterType))
            .ToArray();

        Console.WriteLine($"creating {implementation.Name}");
        return constructor.Invoke(arguments);
    }
}

public interface INotifier { void Send(string message); }
public interface IOrderRepository { void Save(string item); }

public class EmailNotifier : INotifier
{
    public void Send(string message) => Console.WriteLine($"[email] {message}");
}

public class SqlOrderRepository : IOrderRepository
{
    public void Save(string item) => Console.WriteLine($"[db] Saved {item}");
}

public class OrderService(IOrderRepository repository, INotifier notifier)
{
    public void Place(string item)
    {
        repository.Save(item);
        notifier.Send($"Order placed: {item}");
    }
}
```

Reading constructor parameters to decide what to supply is called **auto-wiring**. It relies on **reflection**, which lets a program inspect its own types while it runs.

Here is `Resolve<OrderService>()` step by step:

1. `OrderService` is registered. Its constructor wants an `IOrderRepository` and an `INotifier`.
2. Resolve `IOrderRepository`. That maps to `SqlOrderRepository`, which needs nothing, so create it.
3. Resolve `INotifier`. That maps to `EmailNotifier`, which needs nothing, so create it.
4. Both arguments are ready, so create `OrderService`.

Dependencies are created before the objects that need them, just as in pure DI. Notice also that `OrderService` contains nothing about the container. **Because its needs are listed in its constructor, any container can build it.**

The tiny container has two large gaps:

- **It creates a new object every time.** If two classes need an `INotifier`, each gets its own. There is no way to share one, or to say when it should be disposed.
- **It can't handle a cycle.** If `A` needs `B` and `B` needs `A`, `Resolve` calls itself until the program crashes. Real containers [detect this](08-Pitfalls.md#circular-dependencies).

## Using a real container

.NET includes a container in `Microsoft.Extensions.DependencyInjection`. The same program, reusing the interfaces and classes above, needs only different setup:

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<INotifier, EmailNotifier>();
services.AddSingleton<IOrderRepository, SqlOrderRepository>();
services.AddSingleton<OrderService>();

using var provider = services.BuildServiceProvider();

provider.GetRequiredService<OrderService>().Place("Desk lamp");

// Output:
// [db] Saved Desk lamp
// [email] Order placed: Desk lamp
```

Real containers fill those gaps. The most important addition is **lifetime management**: deciding when to reuse an object and when to dispose it. The word `Singleton` above is a lifetime, and it is the subject of the [next page](05-Lifetimes.md).

Auto-wiring can't guess a plain value, such as a server address. For a class that needs one, you supply a **factory function**, which the container calls when the object is needed:

```csharp
services.AddSingleton<INotifier>(_ => new SmtpNotifier("smtp.example.com"));

public class SmtpNotifier(string server) : INotifier
{
    public void Send(string message) => Console.WriteLine($"[email via {server}] {message}");
}
```

## Where the container belongs

Use the container **only in the composition root**. In the example above, `GetRequiredService` is called once, for the top object. In a web framework you usually don't call it at all, because the framework resolves the top object for each request.

If ordinary classes start asking the container for things, you have the [Service Locator](08-Pitfalls.md#service-locator) anti-pattern.

## The price: errors move to run time

With pure DI, a missing dependency is a compile error. Most containers, including .NET's, build the graph while the program runs. The same mistake compiles, and fails when something is resolved:

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<OrderService>();     // forgot its dependencies

using var provider = services.BuildServiceProvider();
try
{
    provider.GetRequiredService<OrderService>();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);
}

// Output:
// Unable to resolve service for type 'IOrderRepository' while attempting to activate 'OrderService'.
```

You can find these mistakes at startup by asking the container to check its registrations as it is built:

```csharp
using var provider = services.BuildServiceProvider(new ServiceProviderOptions
{
    ValidateOnBuild = true,   // can every registered service be constructed?
    ValidateScopes = true     // are lifetimes used correctly? (next page)
});
```

`ValidateOnBuild` has two blind spots. It can't look inside factory functions, and it skips **open generic** registrations: those for a whole family of types, such as `IRepository<>`. Mistakes in either still appear only when they are used.

Some containers avoid the problem by generating their code during compilation, so a missing registration is a compile error again. Jab and Pure.DI are examples for .NET.

## Pure DI or a container?

| | Pure DI | Container |
| --- | --- | --- |
| Missing dependency found | At compile time | Usually at startup or on first use |
| Adding a constructor parameter | Edit the composition root | Often no change |
| Managing lifetimes and disposal | By hand | Built in |
| Following how things connect | Read the code | Know the registrations and the container's rules |
| Best for | Small programs, libraries, tests | Large applications, and frameworks that already include one |

If your framework comes with a container, use it. Otherwise, start with pure DI and add a container when connecting things by hand becomes a real burden.
