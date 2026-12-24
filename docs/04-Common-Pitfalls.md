# Common Pitfalls

[← Closures](../README.md) | [← Previous: Using Closures](03-Using-Closures.md)

Each of these follows from two facts already covered: a closure captures [the variable, not its value](02-Variables-Not-Values.md), and it [keeps that variable alive](01-How-Closures-Work.md#capture-keeping-the-variable-alive).

## Capturing a `for` loop variable

**Wrong:** each function was meant to remember its own number.

```csharp
var actions = new List<Func<int>>();
for (int i = 0; i < 3; i++)
{
    actions.Add(() => i);
}

Console.WriteLine(string.Join(", ", actions.Select(a => a()))); // 3, 3, 3
```

A `for` loop declares `i` once, so all three closures captured the same variable. By the time they run, the loop has ended and `i` is 3.

**Right:** declare a variable inside the loop body, so each iteration creates a new one.

```csharp
var actions = new List<Func<int>>();
for (int i = 0; i < 3; i++)
{
    int current = i;
    actions.Add(() => current);
}

Console.WriteLine(string.Join(", ", actions.Select(a => a()))); // 0, 1, 2
```

A C# `foreach` loop doesn't have this problem, because its loop variable is new for each iteration.

## Changing a variable before the closure runs

LINQ queries use **deferred execution**: `Where` stores your lambda and runs it only when you read the results. Any change made in between is picked up.

```csharp
int[] numbers = [1, 5, 10, 20];
int minimum = 5;
var query = numbers.Where(n => n >= minimum);

minimum = 15;
Console.WriteLine(string.Join(", ", query)); // 20
```

To lock in the result, run the query immediately with `ToList()`, before the variable changes:

```csharp
int[] numbers = [1, 5, 10, 20];
int minimum = 5;
var results = numbers.Where(n => n >= minimum).ToList();

minimum = 15;
Console.WriteLine(string.Join(", ", results)); // 5, 10, 20
```

The same applies to event handlers, timers, and any other code that runs later.

## Keeping memory alive for too long

A captured object can't be freed while the closure is reachable. This matters when the closure is long-lived, such as a handler on an event that lasts as long as the application. If the lambda captures a window, or uses one of the window's fields and so [captures `this`](02-Variables-Not-Values.md#fields-the-closure-captures-this), the window stays in memory after it is closed.

A less obvious case comes from how the C# compiler currently works. Lambdas that capture variables from the same scope share one environment object, and it holds *everything* that any of them captured:

```csharp
Func<int> MakeSmallClosure()
{
    byte[] large = new byte[50_000_000];
    int id = 7;

    Func<int> usesLarge = () => large.Length;
    Console.WriteLine(usesLarge()); // 50000000

    return () => id; // only needs id, but keeps large alive too
}

Func<int> getId = MakeSmallClosure();
Console.WriteLine(getId()); // 7
```

`getId` uses only `id`, yet the 50 MB array stays in memory as long as `getId` does.

**What to do:**

- Unsubscribe event handlers when they are no longer needed, as shown below.
- Capture only the small value you need. For example, copy `window.Title` into a variable instead of capturing `window`.
- Create long-lived closures in a separate method from ones that capture large objects.

To unsubscribe, keep the delegate in a variable. Writing the same lambda again creates a different delegate, which won't match the one you added:

```csharp
var button = new Button();
int clicks = 0;
Action handler = () => clicks++;

button.Clicked += handler;
button.Click();
button.Clicked -= handler; // the same delegate, so it is removed
button.Click();
Console.WriteLine(clicks); // 1

class Button
{
    public event Action? Clicked;
    public void Click() => Clicked?.Invoke();
}
```

## Sharing a captured variable between threads

A captured variable looks local, but closures running on several threads share it.

**Wrong:** `count++` is really three steps: read, add, and write. Two threads can read the same value, and one update is then lost. This is a **race condition**.

```csharp
int count = 0;
Parallel.For(0, 1_000_000, _ => count++);
Console.WriteLine(count); // unpredictable, usually less than 1000000
```

**Right:** use an **atomic** operation, one that no other thread can interrupt partway through.

```csharp
int count = 0;
Parallel.For(0, 1_000_000, _ => Interlocked.Increment(ref count));
Console.WriteLine(count); // 1000000
```

## Allocating in performance-critical code

Capturing has a small cost: usually one heap allocation for the environment and one for the delegate. This is negligible in most code. In a tight loop that runs millions of times, it can add garbage collection work. If a profiler shows that it matters, pass the value as a parameter instead of capturing it, and mark the lambda [`static`](02-Variables-Not-Values.md#preventing-capture) to make sure nothing is captured by accident.

## Quick checklist

Before you store a closure or hand it to code that runs later, ask:

1. **Which variables does it capture?** Look for names it uses but doesn't declare.
2. **Will any of them change before it runs?** If so, do you want the new value or a snapshot?
3. **How long will the closure live**, and is it holding on to anything large?
4. **Could it run on another thread?**

[← Closures](../README.md) | [← Previous: Using Closures](03-Using-Closures.md)
