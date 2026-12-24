# Related Patterns

[← Dependency Injection Guide](../README.md) | [Previous: Testing with DI](06-Testing.md) | [Next: Pitfalls →](08-Pitfalls.md)

DI delivers objects. Several classic design patterns describe useful *shapes* for those objects. They work well together, because a consumer that knows only an interface can't tell whether it received a simple object, a wrapped one, or a whole group.

| Pattern | What the consumer really receives | Use it to |
| --- | --- | --- |
| [Strategy](#strategy) | One of several interchangeable algorithms | Vary *how* something is done |
| [Decorator](#decorator) | An object wrapped in another with the same interface | Add behavior without editing the original |
| [Composite](#composite) | A group that acts like a single object | Send one call to many |
| [Factory](#factory) | Something that creates objects on demand | Create objects that need values known only later |

The first three examples use `INotifier`, `EmailNotifier`, `SmsNotifier`, and `OrderService` from the [README](../README.md#a-first-complete-example).

## Strategy

The **Strategy** pattern puts each version of an algorithm behind a shared interface, so that they can be swapped. You have already seen it: `EmailNotifier` and `SmsNotifier` are two strategies for notifying.

Strategy and constructor injection often look identical in code. The difference is what each describes. **Strategy is about having interchangeable behaviors. DI is about how the chosen one reaches its consumer.**

## Decorator

A **decorator** implements an interface *and* wraps another object with that same interface. It adds something, then passes the call on.

```csharp
INotifier notifier =
    new LoggingNotifier(
        new EmailNotifier("smtp.example.com"));

new OrderService(notifier).Place("Desk lamp");

// Output:
// log: sending
// [email via smtp.example.com] Order placed: Desk lamp
// log: sent

public class LoggingNotifier(INotifier inner) : INotifier
{
    public void Send(string message)
    {
        Console.WriteLine("log: sending");
        inner.Send(message);
        Console.WriteLine("log: sent");
    }
}
```

Neither `OrderService` nor `EmailNotifier` changed, and neither knows about logging. Decorators suit **cross-cutting concerns**: needs such as logging, caching, and retrying that appear across many otherwise unrelated classes.

They can be stacked, and the order matters. Suppose a `RetryNotifier` tries up to three times, and the first two attempts fail:

| Stack, from the outside in | What the log shows |
| --- | --- |
| Logging → Retry → Email | `sending`, `sent`. The failed attempts are hidden |
| Retry → Logging → Email | `sending`, `sending`, `sending`, `sent`. Every attempt is visible |

## Composite

A **composite** implements an interface by passing each call to several objects that share that interface.

```csharp
INotifier notifier = new CompositeNotifier(
[
    new EmailNotifier("smtp.example.com"),
    new SmsNotifier()
]);

new OrderService(notifier).Place("Desk lamp");

// Output:
// [email via smtp.example.com] Order placed: Desk lamp
// [sms] Order placed: Desk lamp

public class CompositeNotifier(IEnumerable<INotifier> notifiers) : INotifier
{
    public void Send(string message)
    {
        foreach (var notifier in notifiers)
            notifier.Send(message);
    }
}
```

`OrderService` still believes it has one notifier. Without the composite, the loop would have to live in every class that sends notifications.

## Factory

Constructor injection supplies what is known when the program is *composed*. Some objects also need values known only *later*, such as a file name that the user types in. Those values are **runtime data**, and they shouldn't be constructor parameters of an injected service.

First, check whether a plain method parameter is enough, as in `importer.Import(path)`. It often is.

If you really do need a new object for each value, inject a **factory**, which is an object whose job is to create others:

```csharp
var editor = new Editor(new DocumentFactory(new ConsoleAuditLog()));
editor.Open("notes.txt").Save();
editor.Open("plan.txt").Save();

// Output:
// audit: saved notes.txt
// audit: saved plan.txt

public interface IAuditLog { void Write(string entry); }

public class ConsoleAuditLog : IAuditLog
{
    public void Write(string entry) => Console.WriteLine($"audit: {entry}");
}

// Needs a service (log) and runtime data (path)
public class Document(IAuditLog log, string path)
{
    public void Save() => log.Write($"saved {path}");
}

public interface IDocumentFactory { Document Open(string path); }

// Injected with the service, called with the runtime data
public class DocumentFactory(IAuditLog log) : IDocumentFactory
{
    public Document Open(string path) => new(log, path);
}

public class Editor(IDocumentFactory documents)
{
    public Document Open(string path) => documents.Open(path);
}
```

The factory joins the two halves. It holds the services from composition time and accepts the data at call time. `Editor` doesn't need to know that documents require an audit log.

Don't confuse this with a [Service Locator](08-Pitfalls.md#service-locator). A factory creates one specific kind of object, and its name says so. A locator hands out anything.

## In a container

Decorators and composites need a little care in a container, because several classes share one interface. Register the parts under their own types, and only the finished object under the interface.

For the decorator:

```csharp
services.AddSingleton(_ => new EmailNotifier("smtp.example.com"));
services.AddSingleton<INotifier>(sp =>
    new LoggingNotifier(sp.GetRequiredService<EmailNotifier>()));
```

For the composite:

```csharp
services.AddSingleton(_ => new EmailNotifier("smtp.example.com"));
services.AddSingleton<SmsNotifier>();
services.AddSingleton<INotifier>(sp => new CompositeNotifier(
[
    sp.GetRequiredService<EmailNotifier>(),
    sp.GetRequiredService<SmsNotifier>()
]));
```

Anything that asks for `INotifier` receives the finished object.

The tempting shortcut, `AddSingleton<INotifier, CompositeNotifier>()`, fails. The composite asks for every `INotifier`, and it is one of them, so the container reports a [circular dependency](08-Pitfalls.md#circular-dependencies).
