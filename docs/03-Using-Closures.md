# Using Closures

[← Closures](../README.md) | [← Previous: Variables, Not Values](02-Variables-Not-Values.md) | [Next: Common Pitfalls →](04-Common-Pitfalls.md)

Closures are useful whenever a function needs some context, but the code calling it can't or shouldn't supply that context.

## Giving context to a callback

A **callback** is a function you pass to other code so that it can call it for you. The other code decides which arguments to pass. A closure lets you bring in anything else you need.

```csharp
int[] scores = [42, 88, 67, 95];
int passMark = 65;

var passed = scores.Where(score => score >= passMark);
Console.WriteLine(string.Join(", ", passed)); // 88, 67, 95
```

`Where` calls the lambda with one argument, a score. It knows nothing about `passMark`. The closure carries that in. Event handlers work the same way: the event supplies its own arguments, and the closure remembers which item or window it belongs to.

This is the most common use of closures, and you may have been doing it without knowing the name.

## Building specialized functions

A **function factory** is a function that returns a configured function:

```csharp
Func<decimal, decimal> MakeDiscount(decimal percent) =>
    price => price - price * percent / 100;

var memberPrice = MakeDiscount(10);
var salePrice = MakeDiscount(50);

Console.WriteLine(memberPrice(200)); // 180
Console.WriteLine(salePrice(200));   // 100
```

Each returned function captured its own `percent`. Fixing some of a function's inputs now and supplying the rest later is called **partial application**.

## Keeping state private

A captured local variable can't be reached by name from outside. The only access is through the functions you return, so they can enforce rules:

```csharp
(Func<decimal, bool> Withdraw, Func<decimal> Balance) OpenAccount(decimal opening)
{
    decimal balance = opening;

    bool Withdraw(decimal amount)
    {
        if (amount <= 0 || amount > balance) return false;
        balance -= amount;
        return true;
    }

    return (Withdraw, () => balance);
}

var account = OpenAccount(100);
Console.WriteLine(account.Withdraw(30));  // True
Console.WriteLine(account.Withdraw(500)); // False
Console.WriteLine(account.Balance());     // 70
```

No code outside `OpenAccount` can set `balance` directly. `Withdraw` is a named local function, which shows that closures don't have to be lambdas.

## Remembering earlier results

**Memoization** means storing the results of a slow function so that repeated inputs return immediately. The closure holds the cache:

```csharp
Func<int, int> Memoize(Func<int, int> function)
{
    var cache = new Dictionary<int, int>();
    return input =>
    {
        if (!cache.TryGetValue(input, out int result))
        {
            result = function(input);
            cache[input] = result;
        }
        return result;
    };
}

int runs = 0;
var square = Memoize(n => { runs++; return n * n; });

Console.WriteLine(square(12)); // 144
Console.WriteLine(square(12)); // 144
Console.WriteLine(runs);       // 1
```

The slow function ran only once. Two closures are at work. The lambda returned by `Memoize` captures `cache` and `function`. The lambda passed in captures `runs`, which is there only to count the calls.

This only makes sense for a **pure function**, one that always returns the same result for the same input and has no other effects. The cache also grows with every new input, and is freed only when the closure is. This simple version is not safe to call from [several threads at once](04-Common-Pitfalls.md#sharing-a-captured-variable-between-threads).

## Closure or class?

Closures and objects are two ways to combine data with behavior. In C# the resemblance is literal, since a closure [compiles into an object](01-How-Closures-Work.md#what-the-compiler-builds).

| | Closure | Object |
| --- | --- | --- |
| Starts from | A function, with data attached | Data, with functions attached |
| State | Captured variables, implicit | Fields, declared explicitly |
| Best for | One or two small operations, used near where they are defined | Several operations, or state that needs a name, documentation, or tests |

A useful signal: when you find yourself returning three or four functions that share the same variables, as `OpenAccount` is starting to do, a class will usually be easier to read.

[← Closures](../README.md) | [← Previous: Variables, Not Values](02-Variables-Not-Values.md) | [Next: Common Pitfalls →](04-Common-Pitfalls.md)
