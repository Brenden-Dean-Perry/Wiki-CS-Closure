# Variables, Not Values

[← Closures](../README.md) | [← Previous: How Closures Work](01-How-Closures-Work.md) | [Next: Using Closures →](03-Using-Closures.md)

The most important detail about closures in C# is that they capture the **variable itself**, not a copy of the value it held at the time. Most surprises with closures come from expecting the opposite.

## The link is live

```csharp
int price = 100;
Func<int> getPrice = () => price;

price = 250;
Console.WriteLine(getPrice()); // 250
```

The lambda was created while `price` was 100, but it returns 250. It doesn't remember "100". It remembers "the variable `price`", and looks up the value each time it runs.

The link works in both directions. A closure can also change the variable, and the surrounding code sees it:

```csharp
int total = 0;
Action<int> addToTotal = amount => total += amount;

addToTotal(5);
addToTotal(20);
Console.WriteLine(total); // 25
```

This follows from [what the compiler builds](01-How-Closures-Work.md#what-the-compiler-builds). Once captured, `total` is a field on a shared object. The method and the lambda both read and write that one field.

## Taking a snapshot

If you want the value as it is now, copy it into a new variable that nothing else changes, and capture the copy:

```csharp
int price = 100;
int priceAtOrder = price;

Func<int> live = () => price;
Func<int> snapshot = () => priceAtOrder;

price = 250;
Console.WriteLine(live());     // 250
Console.WriteLine(snapshot()); // 100
```

The closure still captures a variable. The difference is that `priceAtOrder` never changes.

**Watch out for reference types.** If the variable holds a reference to an object, such as a list, the copy refers to the *same* object:

```csharp
var items = new List<string> { "pen" };
var sameList = items;             // copies the reference
var separateList = items.ToList(); // copies the contents

Func<int> countSame = () => sameList.Count;
Func<int> countSeparate = () => separateList.Count;

items.Add("notebook");
Console.WriteLine(countSame());     // 2
Console.WriteLine(countSeparate()); // 1
```

## When does a closure get its own variable?

A new variable is created each time execution enters the scope that declares it. So the question to ask is: *how many times did the declaration run?*

```csharp
int shared = 0;                       // declaration runs once
var actions = new List<Func<string>>();

foreach (string name in new[] { "A", "B" })
{
    int own = 0;                      // declaration runs once per iteration
    actions.Add(() => $"{name}: own={++own}, shared={++shared}");
}

Console.WriteLine(actions[0]()); // A: own=1, shared=1
Console.WriteLine(actions[0]()); // A: own=2, shared=2
Console.WriteLine(actions[1]()); // B: own=1, shared=3
```

Both closures use the single `shared` variable, but each has its own `own`. The same rule explains why every call to `MakeCounter` produces an independent counter, and why [loops can go wrong](04-Common-Pitfalls.md#capturing-a-for-loop-variable).

## Fields: the closure captures `this`

A lambda inside a class can use the class's fields. It doesn't capture the field, though. It captures `this`, the whole object, and reads the field through it:

```csharp
var player = new Player();
Func<string> greet = player.MakeGreeting();

player.Name = "Grace";
Console.WriteLine(greet()); // Hello, Grace

class Player
{
    public string Name = "Ada";
    public Func<string> MakeGreeting() => () => $"Hello, {Name}";
}
```

`Name` is short for `this.Name`, which is easy to miss. It has two effects: later changes to the field are visible, and the closure [keeps the entire object in memory](04-Common-Pitfalls.md#keeping-memory-alive-for-too-long), not only the name.

## What can't be captured

A lambda can't capture a `ref`, `out`, or `in` parameter. The compiler reports error CS1628. These parameters are links to a variable that belongs to the *caller*, and that variable might be gone by the time the closure runs. Copy the value into a local variable and capture that instead.

## Preventing capture

If a lambda should not depend on anything outside, mark it `static`. The compiler then rejects any attempt to capture a local variable, a parameter, or `this`. Constants and static fields are still allowed, because using them captures nothing:

```csharp
Func<int, int> doubleIt = static x => x * 2;
Console.WriteLine(doubleIt(21)); // 42
```

## Other languages choose differently

Capturing the variable is a design choice, so check the rule when you switch languages:

| Language | What is captured |
| --- | --- |
| C#, JavaScript, Python | The variable. Later changes are visible |
| Java | The value. To avoid confusion, a captured local variable may not be reassigned at all |
| C++ | Your choice for each variable: `[x]` copies the value, `[&x]` captures a reference |

C++ also shows what the garbage collector does for you. A C++ closure that captures by reference does *not* keep the variable alive, so using it after the variable is gone is a bug.

[← Closures](../README.md) | [← Previous: How Closures Work](01-How-Closures-Work.md) | [Next: Using Closures →](03-Using-Closures.md)
