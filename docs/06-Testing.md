# Testing with DI

[← Dependency Injection Guide](../README.md) | [Previous: Lifetimes](05-Lifetimes.md) | [Next: Related patterns →](07-Related-Patterns.md)

A **unit test** checks one piece of behavior on its own, quickly, with the same result every time. Real databases, mail servers, and clocks work against all of that. DI helps because a class that *receives* its dependencies can receive substitutes in a test.

The test is simply another [composition root](03-Composition-Root.md). It builds a small graph with different parts.

The tests below use the xUnit library, in which `[Fact]` marks a test method.

## Replacing a dependency

```csharp
public interface INotifier { void Send(string message); }

public class OrderService(INotifier notifier)
{
    public void Place(string item)
    {
        if (string.IsNullOrWhiteSpace(item))
            throw new ArgumentException("An order needs an item.", nameof(item));

        notifier.Send($"Order placed: {item}");
    }
}
```

The test version of `INotifier` sends nothing. It remembers what it was asked to send:

```csharp
public class RecordingNotifier : INotifier
{
    public List<string> Sent { get; } = [];
    public void Send(string message) => Sent.Add(message);
}

public class OrderServiceTests
{
    [Fact]
    public void Placing_an_order_sends_a_notification()
    {
        var notifier = new RecordingNotifier();
        var orders = new OrderService(notifier);

        orders.Place("Desk lamp");

        Assert.Equal(["Order placed: Desk lamp"], notifier.Sent);
    }

    [Fact]
    public void An_invalid_order_sends_nothing()
    {
        var notifier = new RecordingNotifier();
        var orders = new OrderService(notifier);

        Assert.Throws<ArgumentException>(() => orders.Place(""));
        Assert.Empty(notifier.Sent);
    }
}
```

The second test shows a less obvious benefit. Proving that an email was *not* sent is very hard with a real mail server, and takes one line here.

No container is involved. Creating the class with `new` keeps the test clear, and if the constructor changes, the compiler points to every test that needs attention.

## Controlling time

The clock is a dependency that is easy to miss, because `DateTime.Now` looks like a plain value. It is really a call to the outside world that returns something different each time. A class that uses it directly can only be tested at the right time of day.

.NET provides an abstraction for this, `TimeProvider`:

```csharp
public class HappyHour(TimeProvider clock)
{
    // 17:00 to 17:59 UTC
    public decimal PriceFor(decimal price) =>
        clock.GetUtcNow().Hour == 17 ? price / 2 : price;
}

public class FixedClock(DateTimeOffset now) : TimeProvider
{
    public override DateTimeOffset GetUtcNow() => now;
}

public class HappyHourTests
{
    [Theory]
    [InlineData(16, 10)]
    [InlineData(17, 5)]
    [InlineData(18, 10)]
    public void Price_is_halved_only_during_happy_hour(int hour, int expected)
    {
        var clock = new FixedClock(new DateTimeOffset(2030, 1, 1, hour, 0, 0, TimeSpan.Zero));

        Assert.Equal(expected, new HappyHour(clock).PriceFor(10m));
    }
}
```

`[Theory]` runs the test once for each `[InlineData]` row. The real application passes in `TimeProvider.System`. Random numbers and generated IDs can be handled the same way.

## Kinds of test double

A **test double** is anything that stands in for a real dependency, like a stunt double in a film. The common kinds have their own names:

| Kind | What it does | Example |
| --- | --- | --- |
| **Dummy** | Fills a parameter, and is never used | A notifier for a test that doesn't reach it |
| **Stub** | Returns prepared answers | `FixedClock` |
| **Spy** | Records how it was called | `RecordingNotifier` |
| **Fake** | Really works, but in a simplified way | A repository that keeps its data in a dictionary |
| **Mock** | Is told in advance which calls to expect, and fails if they don't happen | Usually created with a mocking library |

People often say "mock" for all five. The distinction still matters: stubs and fakes help you check a *result*, while mocks check *which calls were made*. Tests of the second kind can break when you reorganize code without changing what it does, so prefer checking results. Verify calls only when the call *is* the result, as with sending a notification.

## Swapping one part of a whole application

An **integration test** checks that real parts work together. You may want the actual application with just one part replaced, such as the notifier. If it uses a container, start with its normal registrations and add one more:

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<INotifier, EmailNotifier>();   // the application's normal setup
services.AddSingleton<OrderService>();

var notifier = new RecordingNotifier();
services.AddSingleton<INotifier>(notifier);          // added by the test

using var provider = services.BuildServiceProvider(validateScopes: true);
provider.GetRequiredService<OrderService>().Place("Desk lamp");

Console.WriteLine(notifier.Sent.Count);

// Output:
// 1
```

In .NET's built-in container, the last registration for a type wins when a single instance is requested.

## What a hard test tells you

If a test needs ten substitutes before it can start, the class usually has too many jobs. See [too many constructor parameters](08-Pitfalls.md#too-many-constructor-parameters).
