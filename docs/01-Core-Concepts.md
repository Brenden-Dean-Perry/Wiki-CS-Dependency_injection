# Core Concepts

[← Dependency Injection Guide](../README.md) | [Next: Forms of injection →](02-Forms-of-Injection.md)

DI is a simple technique that rests on a few larger ideas. This page defines them and separates three terms that are often mixed up: dependency injection, Inversion of Control, and the Dependency Inversion Principle.

## Dependencies

If class `A` can't do its job without `B`, then `B` is a dependency of `A`. Not every dependency is worth injecting. It helps to sort them into two kinds:

| Kind | Examples | Inject it? |
| --- | --- | --- |
| **Stable**: predictable, always available, no reason to swap it | `string`, `List<T>`, `Math`, your own simple data classes | No. Create or call it directly |
| **Volatile**: reaches outside the program, gives different results each time, or is likely to be replaced | Databases, web services, files, the system clock, random numbers, payment providers | Yes |

**Being a class doesn't make something an injectable dependency.** Injecting a `List<string>` adds ceremony and gains nothing. Injecting a database connection gives you control over something that matters.

## Coupling

**Coupling** is how much one piece of code must know about another. The more it knows, the more likely it is that a change in one forces a change in the other.

Consider what this line knows:

```csharp
private readonly EmailNotifier _notifier = new("smtp.example.com");
```

It knows that notifications go by email, which class sends them, what that class's constructor needs, and the address of the server. If any one of those changes, this line changes. That is **tight coupling**.

Now compare:

```csharp
public class OrderService(INotifier notifier)
```

This knows one thing: something can send a message. That is **loose coupling**.

Loose coupling doesn't mean *no* coupling. `OrderService` still depends on `INotifier`, and changing the `Send` method would still break it. The goal is to depend on less, and on things that change less often.

## Abstractions

An **abstraction** describes *what* can be done without saying *how*. In C# it is usually an interface, though an abstract class or a delegate (a variable that holds a function) also works.

DI and abstractions are separate choices:

| | Creates its own dependency | Receives its dependency |
| --- | --- | --- |
| **Uses a concrete class** | `EmailNotifier n = new(...)` <br> Tightly coupled | `OrderService(EmailNotifier n)` <br> DI, but tied to email |
| **Uses an abstraction** | `INotifier n = new EmailNotifier(...)` <br> Still tightly coupled | `OrderService(INotifier n)` <br> DI and loosely coupled |

The bottom-left cell is a common mistake. Declaring the variable as an interface gains little while the same line still names the concrete class: the choice is still locked inside.

The top-right cell is valid DI. Passing in a concrete class still makes the need visible and moves construction outside. You add the interface when you need to substitute something else.

## The Dependency Inversion Principle

The **Dependency Inversion Principle (DIP)** is the "D" in SOLID, a set of five object-oriented design principles. Robert C. Martin described it in the 1990s. It says:

1. High-level modules should not depend on low-level modules. Both should depend on abstractions.
2. Abstractions should not depend on details. Details should depend on abstractions.

**High-level** code holds the purpose of the program, such as the rules for placing an order. **Low-level** code holds the mechanics, such as speaking to a mail server.

What is being "inverted"? Compare which way the source code dependencies point, and where the interface lives.

**Before:** the order code depends on the email code.

```mermaid
flowchart LR
    subgraph orders["Order code (high-level)"]
        O[OrderService]
    end
    subgraph email["Email code (low-level)"]
        E[EmailNotifier]
    end
    O -->|uses| E
```

**After:** the email code depends on the order code.

```mermaid
flowchart LR
    subgraph orders["Order code (high-level)"]
        O[OrderService] -->|uses| I["INotifier (interface)"]
    end
    subgraph email["Email code (low-level)"]
        E[EmailNotifier]
    end
    E -.->|implements| I
```

The arrow between the two boxes has turned around. This happens because `INotifier` sits **with the order code**, as its statement of what it needs. The email code has to refer to that statement in order to implement it. You could now delete the email code, and the order code would still compile.

While the program runs, `OrderService` still calls the email code, exactly as before. Only the *source code* dependency has been inverted.

If `INotifier` lived with the email code, `OrderService` would have to refer to that code to use it, and the arrow would point the same way as before. **Adding an interface isn't enough. The high-level side must own it.** In a larger system, a shared interface may sit in a small module of its own, but its shape should still come from what the consumer needs.

`INotifier.Send(message)` has the right shape, because it says what orders need. An interface like `ISmtpClient.OpenConnection(host, port)` is technically an abstraction, but it exposes the detail it was meant to hide. An SMS version couldn't implement it sensibly.

## Inversion of Control

**Inversion of Control (IoC)** is the broadest of the three terms. In ordinary code, your code is in charge and calls libraries when it wants something. With IoC, something outside your code takes over part of that control.

A button click handler is an example. You don't write a loop asking "was it clicked yet?" You hand over a function, and the user interface framework calls it at the right moment. This is sometimes called the *Hollywood Principle*: "Don't call us, we'll call you."

DI is one specific kind of IoC. The control being handed over is **the choosing and creating of dependencies**.

## How they fit together

| Term | What it is | The question it answers |
| --- | --- | --- |
| **IoC** | A general style | Who is in charge: my code, or something outside it? |
| **DIP** | A design principle | Which way should my source code dependencies point? |
| **DI** | A technique | How does an object get what it needs? |
| **DI container** | A tool | Who writes the code that connects everything? |

These can exist without each other:

- **IoC without DI:** the button click handler above.
- **DI without DIP:** passing in a concrete `EmailNotifier`.
- **DI without a container:** the [complete example in the README](../README.md#a-first-complete-example), which connects its objects with plain `new`.

In a typical well-designed application they work together. DIP tells you to depend on an interface, DI delivers the object behind it, and a container may automate the delivery.
