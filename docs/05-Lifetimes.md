# Lifetimes

[← Dependency Injection Guide](../README.md) | [Previous: DI containers](04-DI-Containers.md) | [Next: Testing with DI →](06-Testing.md)

When two classes both need a database session, should they get the *same* one or one each? And when is it closed? An object's **lifetime** answers both questions: how long an instance lives, and who shares it.

The question exists in pure DI too, where you answer it by where you write `new`. A container makes you name the answer when you register the class.

## The three common lifetimes

| Lifetime | A new instance is created | Shared by | Typical use |
| --- | --- | --- | --- |
| **Transient** | Every time one is requested | Nobody | Small, cheap objects without shared state |
| **Scoped** | Once per scope | Everything in that scope | One unit of work, such as a database session or the details of the current request |
| **Singleton** | Once per container | The whole application | Caches, configuration, objects that are costly to create |

A **scope** is a bounded piece of work with a start and an end. In a web application, each *request* normally gets its own scope. That is shorter than a user's visit: two requests from the same person are two scopes. Anything that must last between requests, such as a shopping cart, belongs in a database or other storage.

Compare it to a hotel. A **transient** is a paper cup: a fresh one each time. A **scoped** object is your room key: the same one for your whole stay, and a different one for the next guest. A **singleton** is the swimming pool: one for everybody.

## Seeing the difference

Each class below numbers its instances, so equal numbers mean the same object:

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddTransient<PaperCup>();
services.AddScoped<RoomKey>();
services.AddSingleton<Pool>();

using var provider = services.BuildServiceProvider(validateScopes: true);

for (var request = 1; request <= 2; request++)
{
    using var scope = provider.CreateScope();
    var sp = scope.ServiceProvider;

    Console.WriteLine($"Request {request}");
    Console.WriteLine($"  transient: #{sp.GetRequiredService<PaperCup>().Id}, #{sp.GetRequiredService<PaperCup>().Id}");
    Console.WriteLine($"  scoped:    #{sp.GetRequiredService<RoomKey>().Id}, #{sp.GetRequiredService<RoomKey>().Id}");
    Console.WriteLine($"  singleton: #{sp.GetRequiredService<Pool>().Id}, #{sp.GetRequiredService<Pool>().Id}");
}

// Output:
// Request 1
//   transient: #1, #2
//   scoped:    #1, #1
//   singleton: #1, #1
// Request 2
//   transient: #3, #4
//   scoped:    #2, #2
//   singleton: #1, #1

public class PaperCup { static int _count; public int Id { get; } = ++_count; }
public class RoomKey  { static int _count; public int Id { get; } = ++_count; }
public class Pool     { static int _count; public int Id { get; } = ++_count; }
```

## Captive dependencies

A **captive dependency** is a short-lived object held by a longer-lived one. The holder never lets go, so the short-lived object is kept alive far beyond its intended lifetime.

This is the most important lifetime bug, because it often works perfectly until a second user arrives:

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddScoped<ErrorList>();         // meant to last for one request
services.AddSingleton<SignUpService>();  // lives forever, and holds an ErrorList

using var provider = services.BuildServiceProvider(validateScopes: false);

using (var request1 = provider.CreateScope())
    request1.ServiceProvider.GetRequiredService<SignUpService>()
        .SignUp("Ada", email: "", password: "long-enough");

using (var request2 = provider.CreateScope())
    request2.ServiceProvider.GetRequiredService<SignUpService>()
        .SignUp("Grace", email: "grace@example.com", password: "abc");

// Output:
// Ada: email is missing
// Grace: email is missing, password is too short

// Collects the problems found while handling one request
public class ErrorList
{
    public List<string> Items { get; } = [];
}

public class SignUpService(ErrorList errors)
{
    public void SignUp(string name, string email, string password)
    {
        if (email == "") errors.Items.Add("email is missing");
        if (password.Length < 8) errors.Items.Add("password is too short");

        Console.WriteLine($"{name}: {string.Join(", ", errors.Items)}");
    }
}
```

Grace is told that her email is missing, although she supplied one. That error is Ada's. Step by step:

1. Ada's request asks for `SignUpService`. None exists, so the container creates one and gives it an `ErrorList`.
2. `SignUpService` is a singleton, so it is kept, and its `ErrorList` is kept with it.
3. Grace's request asks for `SignUpService` and receives the *existing* one, whose list still holds Ada's error.

`ErrorList` was registered as scoped, but in practice it became a singleton. Here the result is a confusing message. If the captured object held personal details, one user would see another's.

**The rule: a class should depend only on things that live at least as long as it does.**

| Consumer ↓ / Depends on → | Transient | Scoped | Singleton |
| --- | --- | --- | --- |
| **Transient** | OK | OK | OK |
| **Scoped** | Usually OK | OK | OK |
| **Singleton** | Risky: it becomes a singleton in practice | **Bug** | OK |

A transient held by something longer-lived is also captured. That is harmless if it has no state. If it isn't safe to share, it is the same bug.

### Finding and fixing it

Scope validation catches the scoped-in-singleton case. Changing the example to `validateScopes: true` makes it throw instead of mixing up requests:

```text
Cannot consume scoped service 'ErrorList' from singleton 'SignUpService'.
```

.NET's host builders turn this on in the Development environment. It does *not* detect captured transients.

To fix the problem, usually **shorten the consumer's lifetime**. Here, `SignUpService` should be scoped:

```csharp
services.AddScoped<SignUpService>();

// Output is now:
// Ada: email is missing
// Grace: password is too short
```

Sometimes the consumer really must be a singleton, such as a background worker that runs for as long as the application does. It should then open a scope for each unit of work, rather than hold a scoped object:

```csharp
public class CleanupWorker(IServiceScopeFactory scopeFactory)
{
    public void RunOnce()
    {
        using var scope = scopeFactory.CreateScope();
        var session = scope.ServiceProvider.GetRequiredService<DatabaseSession>();
        session.DeleteExpiredOrders();
    }   // the scope ends here, and the session is disposed with it
}
```

This class does ask a container for something, which ordinary classes shouldn't do. It is acceptable here because the worker is itself an entry point that starts new units of work.

## Disposal: whoever creates it cleans it up

Objects that hold files or connections implement `IDisposable` and must be disposed. Ownership follows creation:

- **The container disposes what it creates.** Transient and scoped objects are disposed when their scope ends, and singletons when the container is disposed.
- **A consumer must not dispose what was injected into it.** Someone else may still be using it.
- **You dispose what you create.** With `AddSingleton(new Thing())`, the container received a finished object, so it won't dispose it.

One trap follows from the first rule. The container remembers every disposable transient so that it can dispose it later. If you resolve them from the root container instead of a scope, they pile up until the application ends, which is a memory leak.

## Singletons and threads

A singleton in a web application is used by many requests at once, so it must be **thread-safe**: correct even when several threads use it at the same moment. The container ensures that only one instance is created. It does nothing to protect what is inside that instance.

The easiest way to be thread-safe is to have no changing state. If you need some, use a type built for it, such as `ConcurrentDictionary`, or a lock.

## Choosing a lifetime

1. Does it hold state for one request or unit of work? Use **scoped**.
2. Is it costly to create or meant to be shared, *and* thread-safe? Use **singleton**.
3. Otherwise, use **transient**.
4. Finally, check its dependencies. If it holds anything scoped, it can't be a singleton. If it is a singleton that holds a transient, make sure the transient is safe to share.
