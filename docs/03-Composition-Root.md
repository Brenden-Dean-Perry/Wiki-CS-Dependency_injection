# The Composition Root

[← Dependency Injection Guide](../README.md) | [Previous: Forms of injection](02-Forms-of-Injection.md) | [Next: DI containers →](04-DI-Containers.md)

If no class creates its own dependencies, who does? DI doesn't remove the `new` keyword. It moves it. This page explains where to.

## Object graphs

Dependencies have dependencies of their own. `OrderService` needs a repository, and the repository needs the name of a database. Drawn out, the objects and their links form an **object graph**:

```mermaid
flowchart TD
    A[OrderService] --> B[SqlOrderRepository]
    A --> C[EmailNotifier]
    B --> D([database name])
    C --> E([mail server address])
```

If `OrderService` passed the problem up to whoever creates it, and that class passed it up again, the responsibility would keep rising until it reached the place where the program starts. That is the right place for it.

## What a composition root is

The **composition root** is the single place, as close as possible to the program's entry point, where the object graph is put together.

| Application type | Usual composition root |
| --- | --- |
| Console app or web app | `Program.cs` |
| Desktop app | The startup code |
| Test | The setup part of each test |
| Library | None. A library accepts dependencies and lets the application compose them |

Think of it as an assembly line. Parts are designed and made without knowing which finished product they will go into. Only the assembly line knows the full design.

This makes the composition root **the only code that knows every concrete class**. The knowledge has to live somewhere, and here it sits in one place with no business logic beside it.

## Pure DI: composing by hand

Doing this with ordinary code and no library is called **pure DI**:

```csharp
// ----- Composition root -----
var databaseName = "shop";
var mailServer = "smtp.example.com";

IOrderRepository repository = new SqlOrderRepository(databaseName);
INotifier notifier = new EmailNotifier(mailServer);
var orders = new OrderService(repository, notifier);

// ----- Run the application -----
orders.Place("Desk lamp");

// Output:
// [db shop] Saved Desk lamp
// [email via smtp.example.com] Order placed: Desk lamp

// ----- Application code -----
public interface IOrderRepository { void Save(string item); }
public interface INotifier { void Send(string message); }

public class OrderService(IOrderRepository repository, INotifier notifier)
{
    public void Place(string item)
    {
        repository.Save(item);
        notifier.Send($"Order placed: {item}");
    }
}

// ----- Details -----
// Prints instead of connecting to a real database
public class SqlOrderRepository(string databaseName) : IOrderRepository
{
    public void Save(string item) => Console.WriteLine($"[db {databaseName}] Saved {item}");
}

public class EmailNotifier(string server) : INotifier
{
    public void Send(string message) => Console.WriteLine($"[email via {server}] {message}");
}
```

The program has two clear phases:

1. **Compose:** build the graph from the bottom up. The repository and notifier must exist before the service that needs them.
2. **Run:** call the top object, and let calls flow down through the graph.

Settings are read here too. `EmailNotifier` receives a server address and doesn't care whether it came from a file, an environment variable, or a test.

## Choosing implementations at startup

Because every choice is made in one place, changing the behavior of the whole program is a local edit:

```csharp
var useSms = args.Contains("--sms");

INotifier notifier = useSms
    ? new SmsNotifier()
    : new EmailNotifier("smtp.example.com");
```

No class that uses `INotifier` contains this `if`, or knows that there was a choice.

## Is pure DI enough?

Often, yes. Its great advantage is that **the compiler checks your graph**. If `OrderService` gains a constructor parameter, the composition root won't compile until you supply it.

Its cost is repetition. In a graph of hundreds of objects, the code is long, and every new constructor parameter means an edit. Sharing some objects and recreating others, such as one database session per web request, adds more bookkeeping. That is the work a [DI container](04-DI-Containers.md) automates.
