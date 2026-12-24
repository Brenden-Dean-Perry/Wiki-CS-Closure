# How Closures Work

[← Closures](../README.md) | [Next: Variables, Not Values →](02-Variables-Not-Values.md)

A closure rests on three ideas: the function uses a variable it didn't declare, the language decides which variable that is, and the variable is kept alive for as long as it is needed.

## Free variables

Look at the variables inside this lambda:

```csharp
int bonus = 10;
Func<int, int> addBonus = score => score + bonus;

Console.WriteLine(addBonus(5)); // 15
```

- `score` is a **bound variable**: it is the lambda's own parameter, so each call supplies it.
- `bonus` is a **free variable**: the lambda uses it but doesn't declare it, so its meaning must come from outside.

On its own, `score + bonus` is incomplete, because nothing says what `bonus` is. Supplying the missing variable "closes" the expression, which is where the name *closure* comes from.

## Lexical scope: which variable is it?

**Scope** is the region of code where a name can be used. C# and most modern languages use **lexical scope**: a name is resolved by where the function is *written*, not by where it is *called*.

```csharp
string message = "from where it was written";
Action show = () => Console.WriteLine(message);

RunElsewhere(show);

static void RunElsewhere(Action action)
{
    string message = "from where it was called";
    action(); // from where it was written
}
```

`RunElsewhere` has its own variable named `message`, but the lambda ignores it. The compiler even warns that this second `message` is never used. The alternative rule, **dynamic scope**, would look for `message` in whichever code made the call. The same function could then behave differently depending on its caller. Lexical scope avoids that: you can tell what a closure refers to by reading the code around it.

## Capture: keeping the variable alive

When a function uses a variable from an enclosing scope, it **captures** that variable. The set of captured variables is the closure's **environment**. So, more precisely:

> **closure = function code + environment**

This raises a puzzle. Local variables are usually stored on the **call stack**, in a block of memory called a **stack frame** that is released when the method returns. A returned closure would then point to a variable that no longer exists.

The solution is to store captured variables differently. When a lambda captures a variable, the C# compiler places it in an object on the **heap**, which is memory not tied to any one method call. The **garbage collector** frees a heap object only after nothing can reach it, so the variable lives at least as long as a closure that uses it.

A common misunderstanding is that the *whole* outer method stays alive. It doesn't. The call really ends, and only the environment remains.

## What the compiler builds

C# has no special runtime machinery for this. The compiler rewrites the code to use an ordinary class. For `MakeCounter`, the result is roughly this (the real generated names are deliberately unreadable):

```csharp
Func<int> counter = MakeCounter();
Console.WriteLine(counter()); // 1
Console.WriteLine(counter()); // 2

static Func<int> MakeCounter()
{
    var environment = new CounterEnvironment(); // on the heap
    environment.count = 0;                      // was: int count = 0;
    return environment.Next;                    // was: return () => ++count;
}

class CounterEnvironment
{
    public int count;                // the captured variable
    public int Next() => ++count;    // the lambda's body
}
```

The local variable became a **field**, and the lambda became a **method** on the same object. The returned **delegate** (C#'s type for a reference to a function) stores two things: which method to run, and which object to run it on. Those are the two halves of a closure, code and environment.

## Step-by-step trace

Here is what happens in memory when you use a counter:

| Step | Code | What happens | `count` |
| --- | --- | --- | --- |
| 1 | `MakeCounter()` starts | An environment object is created on the heap | 0 |
| 2 | `return () => ++count` | A delegate is created that points to the environment | 0 |
| 3 | `MakeCounter()` ends | Its stack frame is released. The environment stays, because the delegate refers to it | 0 |
| 4 | `counter()` | The lambda body runs and updates the field | 1 |
| 5 | `counter()` | The same field is updated again | 2 |
| 6 | `counter` is no longer reachable | The garbage collector may now free the environment | – |

## Two closures, one variable

Closures created in the same scope capture the *same* variable. This is the example from the [animation](../README.md#watch-the-animation):

```csharp
(Action Add, Func<int> Read) MakeCounter()
{
    int count = 0;
    return (() => count++, () => count);
}

var first = MakeCounter();
var second = MakeCounter();

first.Add();
first.Add();
Console.WriteLine(first.Read());  // 2
Console.WriteLine(second.Read()); // 0
```

```mermaid
flowchart LR
    A1["first.Add"] --> C1["count = 2"]
    R1["first.Read"] --> C1
    A2["second.Add"] --> C2["count = 0"]
    R2["second.Read"] --> C2
```

`first.Add` and `first.Read` share one environment, so `Read` sees what `Add` did. The second call to `MakeCounter` created a separate environment.

![Animation still: after two calls to the first add function, the first count is 2 and the second count is still 0](../images/animation-separate-counts.png)

## Is every lambda a closure?

Not in the strict sense. `x => x * 2` has no free variables, so there is nothing to capture. People often use "lambda" and "closure" interchangeably, but they describe different things:

- A **lambda** is a way of *writing* a function.
- A **closure** is a function *together with* captured variables.

A named local function can be a closure too, as long as it uses variables from the scope around it. If it is only ever called directly, and never stored or returned, the compiler can avoid the heap, because the variables don't need to outlive the method.

[← Closures](../README.md) | [Next: Variables, Not Values →](02-Variables-Not-Values.md)
