# Closures

A **closure** is a function bundled with the variables it uses from the place where it was created. The function can keep using those variables even after the code that created them has finished.

## Start here

You already know that a function can use its own parameters and local variables. A function created *inside* another function can also use the outer function's variables. A closure is what makes that keep working when the inner function is stored, returned, or handed to other code and called later.

**Analogy:** think of a function that carries a backpack. When it is created, it packs the outside variables it needs, and it has them wherever it is called. The comparison breaks down in one way: the backpack holds the *actual variables*, not photocopies of their values. If something else changes a packed variable, the function sees the change.

### The problem it solves

Suppose you want a function that counts how often it has been called. The count must survive between calls, so an ordinary local variable won't do.

**A shared variable** works, but any code can change it, and there is only one of it:

```csharp
Console.WriteLine(Counter.Next()); // 1
Counter.Count = 99;                // any code can interfere
Console.WriteLine(Counter.Next()); // 100

static class Counter
{
    public static int Count = 0;
    public static int Next() => ++Count;
}
```

**With a closure**, each counter carries its own private count:

```csharp
Func<int> MakeCounter()
{
    int count = 0;
    return () => ++count;
}

Func<int> first = MakeCounter();
Func<int> second = MakeCounter();

Console.WriteLine(first());  // 1
Console.WriteLine(first());  // 2
Console.WriteLine(second()); // 1
```

### Reading the example

| Piece | What it does |
| --- | --- |
| `Func<int>` | The type of a function that takes nothing and returns an `int` |
| `int count = 0;` | An ordinary local variable of `MakeCounter` |
| `() => ++count` | A **lambda expression**: a function without a name. It uses `count`, which it did not declare |
| `return` | Hands the function itself to the caller. It is not run yet |
| `first()` | Runs the lambda, which still has access to `count` |

`MakeCounter` has already returned by the time `first()` runs, yet `count` is still there. Calling `MakeCounter` again creates a new `count`, so `first` and `second` don't affect each other.

A class with a private field would also solve this problem. A closure does the same job with less code when all you need is one small function. [Closure or Class?](docs/03-Using-Closures.md#closure-or-class) compares the two.

### Why closures were created

Once a language lets you pass functions around like any other value, it has to answer a question: what should an inner function's outside variables refer to when it runs somewhere else? In 1964, the computer scientist Peter Landin described pairing a function's code with the environment needed to evaluate it, and called the pair a *closure*. The Scheme language later helped popularize the idea, and most mainstream languages now have it.

## Watch the animation

[![Animation still: the add and read functions each linked to one captured variable named count](images/animation-capturing-count.png)](animation/index.html)

The animation builds a counter in ten short steps, and the last step is interactive. **To play it, download this folder and open `animation/index.html` in a browser.** It works offline. On GitHub, the link shows the file's source code instead of playing it.

It uses JavaScript, but the idea is the same as in the C# examples here. Its `makeCounter` returns two functions, `add` and `read`, that share one `count`. [How Closures Work](docs/01-How-Closures-Work.md#two-closures-one-variable) has the C# version.

## Pages

Read the first two in order. They explain the concept. The other two put it into practice.

| Page | What it covers |
| --- | --- |
| [1. How Closures Work](docs/01-How-Closures-Work.md) | Scope, capture, and why the variable survives, including what the compiler builds |
| [2. Variables, Not Values](docs/02-Variables-Not-Values.md) | Why closures see later changes, when each gets its own variable, and what happens with class fields |
| [3. Using Closures](docs/03-Using-Closures.md) | Callbacks, function factories, private state, caching, and closures compared with objects |
| [4. Common Pitfalls](docs/04-Common-Pitfalls.md) | Loops, delayed execution, memory, and threads |

The C# examples are complete programs. Each one can be pasted into a `Program.cs` file in a console project.
