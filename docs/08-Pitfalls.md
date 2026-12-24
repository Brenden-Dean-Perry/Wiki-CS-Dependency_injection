# Pitfalls

[← Dependency Injection Guide](../README.md) | [Previous: Related patterns](07-Related-Patterns.md)

An **anti-pattern** is a common solution that causes more trouble than it solves. This page covers the ones that surround DI, then the cases where DI isn't worth using.

| Symptom | Likely problem |
| --- | --- |
| A class takes `IServiceProvider` in its constructor | [Service Locator](#service-locator) |
| A class reads a static property such as `CurrentUser.Name` | [Hidden static dependencies](#hidden-static-dependencies) |
| The constructor has seven parameters | [Too many constructor parameters](#too-many-constructor-parameters) |
| Two classes each need the other | [Circular dependencies](#circular-dependencies) |
| Every class has a matching interface with one implementation | [An interface for everything](#an-interface-for-everything) |
| One user sees another user's data | [Captive dependency](05-Lifetimes.md#captive-dependencies) |

## Service Locator

A **service locator** is an object that classes ask for their dependencies. The container itself often gets used this way:

```csharp
// Anti-pattern: the class fetches what it needs
public class OrderService(IServiceProvider provider)
{
    public void Place(string item)
    {
        var notifier = provider.GetRequiredService<INotifier>();
        notifier.Send($"Order placed: {item}");
    }
}
```

```csharp
// Dependency injection: the class is given what it needs
public class OrderService(INotifier notifier)
{
    public void Place(string item) => notifier.Send($"Order placed: {item}");
}
```

Both versions are decoupled from `EmailNotifier`, so the first can look like DI. The difference is that DI *pushes* dependencies in, while a locator makes the class *pull* them out. Pulling has real costs:

- **It hides the needs.** The constructor says "I need a provider", which could mean anything. You must read every method to learn the truth.
- **It fails late.** If `INotifier` isn't registered, the class is still created successfully. It fails when someone places an order.
- **It couples every class to the container**, including the ones you want to test or reuse elsewhere.

The same call isn't always wrong. `GetRequiredService` in the [composition root](03-Composition-Root.md) is how a container is meant to be used. What makes it an anti-pattern is *where* it is called.

## Hidden static dependencies

A static member can be reached from anywhere, so no signature reveals that it is used:

```csharp
public class InvoiceService
{
    public string Create() => $"Invoice by {CurrentUser.Name} at {DateTime.UtcNow}";
}
```

`new InvoiceService().Create()` appears to need nothing. In fact it depends on the current user and the clock. Tests that set `CurrentUser.Name` can also interfere with one another, because they share it.

Inject both, for example as `InvoiceService(IUserContext user, TimeProvider clock)`. Static methods that only calculate a result from their inputs, such as `Math.Max`, are [stable dependencies](01-Core-Concepts.md#dependencies) and are fine.

## Too many constructor parameters

```csharp
public class OrderService(
    IOrderRepository orders, ICustomerRepository customers, IPriceCalculator prices,
    ITaxCalculator taxes, IDiscountPolicy discounts, INotifier notifier, IAuditLog audit)
{
    // ...
}
```

This is known as **constructor over-injection**. It is a useful warning that the class does too much. A service locator would have hidden it.

Switching to property injection, or bundling all seven into one `OrderServiceDependencies` object, only silences the warning. Instead, look for groups of dependencies that are used together, and give each group a class of its own. Here there are two such groups. Prices, taxes, and discounts work out the total. The notifier and the audit log tell others about the order:

```csharp
public class OrderPricing(IPriceCalculator prices, ITaxCalculator taxes, IDiscountPolicy discounts)
{
    public decimal TotalFor(Order order)
    {
        var price = prices.PriceOf(order) - discounts.DiscountFor(order);
        return price + taxes.TaxOn(price);
    }
}

public class OrderAnnouncer(INotifier notifier, IAuditLog audit)
{
    public void Placed(Order order)
    {
        notifier.Send($"Order placed: {order.Item}");
        audit.Write($"placed {order.Item}");
    }
}

public class OrderService(
    IOrderRepository orders, ICustomerRepository customers,
    OrderPricing pricing, OrderAnnouncer announcer)
{
    // ...
}
```

Seven parameters become four. Unlike a bundle, the new classes have *behavior*: `OrderPricing` calculates the total, and `OrderService` no longer needs to know how. There is no exact limit, but more than about five parameters is a good reason to look closer.

## Circular dependencies

If `A` needs `B` in its constructor and `B` needs `A` in its own, neither can be built first. Composing them by hand, you have no valid order in which to write the two `new` lines. A container reports the problem when it runs:

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<Orders>();
services.AddSingleton<Customers>();

using var provider = services.BuildServiceProvider();
try
{
    provider.GetRequiredService<Orders>();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message.Split('\n')[0].Trim());
}

// Output:
// A circular dependency was detected for the service of type 'Orders'.

public class Orders(Customers customers) { public Customers Customers => customers; }
public class Customers(Orders orders) { public Orders Orders => orders; }
```

A cycle usually means that a responsibility is in the wrong place. Two fixes cover most cases:

- **Extract the shared part.** If both need the same logic, move it to a third class, `C`, that both depend on.
- **Turn one direction into an event.** An **event** lets an object announce that something happened without knowing who is listening.

In the example, suppose `Customers` awards loyalty points based on past orders, and `Orders` tells `Customers` when to do so. An event removes the second link:

```csharp
// Composition root: connect the two
var orders = new Orders();
var customers = new Customers(orders);
orders.Placed += customers.UpdatePoints;

orders.Place("Ada");
orders.Place("Ada");

// Output:
// Ada has 10 points
// Ada has 20 points

public class Orders     // no longer mentions Customers
{
    private readonly List<string> _buyers = [];

    public event Action<string>? Placed;

    public void Place(string customer)
    {
        _buyers.Add(customer);
        Placed?.Invoke(customer);
    }

    public int CountFor(string customer) => _buyers.Count(buyer => buyer == customer);
}

public class Customers(Orders orders)
{
    public void UpdatePoints(string customer) =>
        Console.WriteLine($"{customer} has {orders.CountFor(customer) * 10} points");
}
```

Setting one side through a property makes the error go away, but the tangle remains.

## An interface for everything

DI doesn't require an interface for every class. An `IOrderPricing` whose only implementation will ever be `OrderPricing` is one more file to maintain, and it hides nothing.

Add an interface when at least one of these is true:

- There is more than one implementation, or a second one is a realistic prospect.
- The dependency is [volatile](01-Core-Concepts.md#dependencies), so tests need a substitute.
- You want to keep a detail, such as a vendor's library, out of your core code.

Otherwise inject the concrete class. You can extract an interface later, when there is a reason.

## When not to use DI

DI has costs. There are more parts, and following a call takes an extra step, because an interface doesn't tell you which class will run. It often isn't worth it for:

- **Short scripts and throwaway programs** that nobody will extend or test.
- **Data objects** such as `Order` or `Address`. They hold values, so create them with `new`.
- **Pure calculations**, where the same input always gives the same output. Call them directly.
- **Private helpers** that are a detail of one class. Injecting them exposes something that callers shouldn't have to think about.

The question to ask is: **would I ever want to control or replace this from outside?** If so, inject it. If not, a plain `new` is the simpler and better choice.
