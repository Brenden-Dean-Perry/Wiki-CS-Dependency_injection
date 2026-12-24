# Dependency Injection

**Dependency injection (DI)** means giving an object the things it needs, instead of letting it create or look them up itself.

You already use the idea at home. A lamp needs electricity, but it doesn't contain a power station, and it isn't soldered to the wiring in your wall. It has a plug. Anything that provides the right socket can power it: the wall, an extension lead, or a generator. The lamp states *what* it needs, and something outside it decides *where that comes from*.

In code, a **dependency** is any other object that a piece of code needs to do its job, such as a database, an email sender, or a clock. **Injection** just means passing it in, usually as a constructor parameter.

## The problem it solves

Here is a class that creates its own dependency:

```csharp
// Before: OrderService builds the thing it depends on
public class OrderService
{
    private readonly EmailNotifier _notifier = new("smtp.example.com");

    public void Place(string item)
    {
        // ...save the order...
        _notifier.Send($"Order placed: {item}");
    }
}
```

It works, but the `new` causes three problems:

- **It can't be changed from outside.** To send a text message instead, you must edit `OrderService`, although nothing about *orders* has changed.
- **It is hard to test.** Every test of `OrderService` tries to send a real email.
- **It hides what it needs.** `new OrderService()` looks as if it needs nothing. You find out about the mail server when it fails.

With dependency injection, the class asks for what it needs:

```csharp
// After: OrderService is given the thing it depends on
public class OrderService(INotifier notifier)
{
    public void Place(string item)
    {
        // ...save the order...
        notifier.Send($"Order placed: {item}");
    }
}
```

`OrderService` no longer knows which notifier it has, how it was built, or what server it uses. It knows only that it can call `Send`.

## Why it was created

As object-oriented programs grew in the 1990s and early 2000s, classes that built their own collaborators became tangled: changing or testing one meant dragging in many others. Java developers responded with "lightweight containers" that assembled an application's objects from the outside. These were described with the broad term *Inversion of Control*. In a January 2004 article, Martin Fowler and others chose a more specific name for what they did: **dependency injection**.

The technique itself needs no container or framework. It is passing arguments, applied deliberately.

## A first complete example

```csharp
// 1. Choose the parts and connect them
var emailOrders = new OrderService(new EmailNotifier("smtp.example.com"));
emailOrders.Place("Desk lamp");

var smsOrders = new OrderService(new SmsNotifier());
smsOrders.Place("Desk lamp");

// Output:
// [email via smtp.example.com] Order placed: Desk lamp
// [sms] Order placed: Desk lamp

// 2. The contract: what OrderService needs
public interface INotifier
{
    void Send(string message);
}

// 3. Two ways to fulfil the contract
public class EmailNotifier(string server) : INotifier
{
    public void Send(string message) => Console.WriteLine($"[email via {server}] {message}");
}

public class SmsNotifier : INotifier
{
    public void Send(string message) => Console.WriteLine($"[sms] {message}");
}

// 4. The consumer: it receives an INotifier and uses it
public class OrderService(INotifier notifier)
{
    public void Place(string item) => notifier.Send($"Order placed: {item}");
}
```

There are three roles here, and they appear in every use of DI:

| Role | In the example | Its job |
| --- | --- | --- |
| **Consumer** (or client) | `OrderService` | Declares what it needs, and uses it |
| **Dependency** (or service) | `INotifier`, fulfilled by `EmailNotifier` or `SmsNotifier` | Does the work |
| **Injector** (or assembler) | The two `new OrderService(...)` lines | Picks the implementation and passes it in |

The key point is that `OrderService` is the same in both cases. The decision moved out of the class and into the code that assembles the program.

> **C# note:** `class OrderService(INotifier notifier)` uses a *primary constructor*. It is a short way to write a constructor whose parameters can be used throughout the class.

## Guide

Read pages 1 to 3 in order. They cover the whole idea without any library. After that, pick what you need.

| Page | What it covers |
| --- | --- |
| [1. Core concepts](docs/01-Core-Concepts.md) | Coupling and abstractions, and how DI, IoC, and the Dependency Inversion Principle differ |
| [2. Forms of injection](docs/02-Forms-of-Injection.md) | Constructor, method, and property injection, and when to use each |
| [3. The composition root](docs/03-Composition-Root.md) | Where the objects get connected, and how to do it by hand |
| [4. DI containers](docs/04-DI-Containers.md) | What a container automates, shown by building a tiny one |
| [5. Lifetimes](docs/05-Lifetimes.md) | How long objects live and are shared, and the bugs that come from getting it wrong |
| [6. Testing with DI](docs/06-Testing.md) | Replacing real dependencies with test doubles |
| [7. Related patterns](docs/07-Related-Patterns.md) | Strategy, Decorator, Composite, and Factory, which DI makes easy to use |
| [8. Pitfalls](docs/08-Pitfalls.md) | Service Locator and other anti-patterns, and when not to use DI |

## Terms at a glance

| Term | Meaning | Explained in |
| --- | --- | --- |
| Dependency injection | Supplying an object's dependencies from outside | This page |
| Coupling | How much one piece of code must know about another | [Core concepts](docs/01-Core-Concepts.md#coupling) |
| Inversion of Control (IoC) | Handing a decision your code used to make to something outside it | [Core concepts](docs/01-Core-Concepts.md#inversion-of-control) |
| Dependency Inversion Principle (DIP) | A design rule: depend on abstractions, not details | [Core concepts](docs/01-Core-Concepts.md#the-dependency-inversion-principle) |
| Object graph | All the connected objects that make up a running program | [Composition root](docs/03-Composition-Root.md#object-graphs) |
| Composition root | The one place where the object graph is built | [Composition root](docs/03-Composition-Root.md#what-a-composition-root-is) |
| Container | A library that builds object graphs for you | [Containers](docs/04-DI-Containers.md) |
| Lifetime | How long an instance lives and who shares it | [Lifetimes](docs/05-Lifetimes.md) |
| Service Locator | An anti-pattern in which classes look up their own dependencies | [Pitfalls](docs/08-Pitfalls.md#service-locator) |

## Further reading

- Martin Fowler, [Inversion of Control Containers and the Dependency Injection pattern](https://www.martinfowler.com/articles/injection.html): the article that named the technique.
- Microsoft, [Dependency injection guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines): advice for the container built into .NET.
