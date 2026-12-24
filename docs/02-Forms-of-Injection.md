# Forms of Injection

[← Dependency Injection Guide](../README.md) | [Previous: Core concepts](01-Core-Concepts.md) | [Next: The composition root →](03-Composition-Root.md)

There are three common ways to hand an object its dependencies. They differ in *when* the dependency arrives and *whether the object can exist without it*.

| Form | Arrives through | Use it when |
| --- | --- | --- |
| [Constructor](#constructor-injection) | Constructor parameters | The object always needs it. **This is the default** |
| [Method](#method-injection) | A parameter on one method | It differs from call to call |
| [Property](#property-injection) | A settable property | It is optional and has a sensible default |

The examples use `INotifier`, `EmailNotifier`, and `SmsNotifier` from the [README](../README.md#a-first-complete-example).

## Constructor injection

The object receives its dependencies when it is created, and keeps them.

```csharp
public class OrderService
{
    private readonly INotifier _notifier;

    public OrderService(INotifier notifier)
    {
        ArgumentNullException.ThrowIfNull(notifier);
        _notifier = notifier;
    }

    public void Place(string item) => _notifier.Send($"Order placed: {item}");
}
```

This is the full form of the primary constructor used elsewhere in this guide. It is the best default for three reasons:

- **The object is never half-built.** Leaving the notifier out is a compile error. Passing `null` still compiles, with at most a warning, so `ThrowIfNull` closes that gap by failing immediately, at the line that made the mistake.
- **The needs are visible.** The constructor signature is an honest list of everything the class relies on.
- **The dependency can't change midway.** A `readonly` field is set once. Note that primary constructor parameters are *not* `readonly`, so use the full form if you want the compiler to enforce this.

Keep constructors simple: store the dependencies and do nothing else. A constructor that opens a connection or reads a file makes building the object slow and prone to failure, even when nobody uses it yet.

## Method injection

The dependency is passed to the one method that uses it, and isn't kept.

```csharp
var report = new SalesReport([120.5m, 80m]);

report.Print(new PlainFormatter());
report.Print(new CsvFormatter());

// Output:
// Total: 200.5
// total,200.5

public interface IReportFormatter
{
    string Format(string label, decimal value);
}

public class PlainFormatter : IReportFormatter
{
    public string Format(string label, decimal value) => FormattableString.Invariant($"{label}: {value}");
}

public class CsvFormatter : IReportFormatter
{
    public string Format(string label, decimal value) =>
        FormattableString.Invariant($"{label.ToLowerInvariant()},{value}");
}

public class SalesReport(decimal[] sales)
{
    public void Print(IReportFormatter formatter) =>
        Console.WriteLine(formatter.Format("Total", sales.Sum()));
}
```

One report can be printed in many formats, so the formatter belongs to the *call*, not to the report.

If you find every caller passing the same object every time, the dependency really belongs in the constructor.

## Property injection

The dependency is set through a property after the object exists. It is also called **setter injection**.

```csharp
var quiet = new FileImporter();
quiet.Import("a.csv");                  // prints nothing

var chatty = new FileImporter { Notifier = new SmsNotifier() };
chatty.Import("b.csv");

// Output:
// [sms] Imported b.csv

public class SilentNotifier : INotifier
{
    public void Send(string message) { }
}

public class FileImporter
{
    // Works without being set, because there is a safe default
    public INotifier Notifier { get; set; } = new SilentNotifier();

    public void Import(string path) => Notifier.Send($"Imported {path}");
}
```

`SilentNotifier` is a **Null Object**: an implementation that safely does nothing, so the class never has to check for `null`.

The default is what makes this safe. Without one, the class has a hidden rule: "set this property before calling that method." This is called **temporal coupling**, because correctness depends on the order of calls, and the compiler can't check it:

```csharp
var importer = new BadImporter();
importer.Import("a.csv");   // NullReferenceException: nobody set Notifier

public class BadImporter
{
    public INotifier Notifier { get; set; } = null!;

    public void Import(string path) => Notifier.Send($"Imported {path}");
}
```

If the dependency is required, use the constructor.

> **Interface injection** is a fourth form that you may meet in older articles. The class implements an interface such as `IAcceptsNotifier`, whose only method receives the dependency. It is rare today, because a constructor does the same job with less code.

## Injecting a function

A dependency doesn't have to be an object with an interface. When only one operation is needed, a function will do:

```csharp
var service = new TicketService(createId: () => "T-1001");
Console.WriteLine(service.Open("Printer is on fire"));

// Output:
// T-1001: Printer is on fire

public class TicketService(Func<string> createId)
{
    public string Open(string title) => $"{createId()}: {title}";
}
```

This is still constructor injection. It also shows that DI isn't tied to object-oriented code: in a functional style, passing a function as an argument does the same job. The trade-off is that a `Func<string>` says little about its purpose, while an interface has a name. Prefer an interface once there is more than one operation, or when the meaning isn't obvious.

## Choosing

```mermaid
flowchart TD
    A{Does it differ<br/>from call to call?} -->|Yes| M[Method injection]
    A -->|No| B{Can the object work<br/>without it, using a<br/>safe default?}
    B -->|No| C[Constructor injection]
    B -->|Yes| P[Property injection, or a constructor<br/>parameter given a Null Object]
```

When unsure, use the constructor.
