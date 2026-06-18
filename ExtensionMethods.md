# Description
Extension methods for the [ISequence interface](ISequence) and its implementations.

# ListenNextFinishedCallback([ISequence](ISequence), Action) {#listennextfinishedcallback}
Adds a one time listener to the [OnFinished](ISequence#onfinished) event of the sequence.

`public static void ListenNextFinishedCallback(this ISequence sequence, Action callback)`

## Parameters

> sequence => [ISequence](ISequence)

The sequence being finished.

> callback => Action

The callback for the next time the sequence finishes.

# EndThen([ISequence](ISequence), Action)
[Adds a one time listener](#listennextfinishedcallback) to the [OnFinished](ISequence#onfinished) event of the sequence then [ends](ISequence#end) the sequence.

`public static void EndThen(this ISequence sequence, Action onEnd)`

## Parameters

> sequence => [ISequence](ISequence)

The sequence being finished.

> onEnd => Action

The callback for when the sequence finishes.

# BeginChained([ISequence](ISequence))
[Begins](ISequence#begin) a sequence and returns itself, allowing for method chaining.

`public static T BeginChained<T>(this T sequence) where T : ISequence`

## Parameters

> sequence => T; where T is an implementation of an [ISequence](ISequence)

The sequence that the [Begin()](ISequence#begin) method is being called.

## Returns
The sequence [passed to the method](parameters-2)

## Examples

```csharp
//Begins the sequence and immediately ends (pseudocode)
ISequence sequence = new Sequence(); //substitute any ISequence implementation
sequence.BeginChained().End();
```

# AddFinishedCallback([ISequence](ISequence), Action callback)
Adds a listener to the [OnFinished](ISequence#onfinished) event of the sequence and returns itself, allowing for method chaining.

`public static T AddFinishedCallback(this T sequence, Action callback) where T : ISequence`

## Parameters

> sequence => T; where T is an implementation of an [ISequence](ISequence)

The sequence that the [OnFinished](ISequence#onfinished) callback is being subscribed to.

> callback => Action

The callback being registered.

## Returns
The sequence [passed to the method](parameters-3)

## Examples

```csharp
//Adds a listener to the sequence and begins the sequence (pseudocode)
ISequence sequence = new Sequence(); //substitute any ISequence implementation
sequence.AddFinishedCallback(()=>Console.WriteLine("Sequence finished.")).Begin().
```
