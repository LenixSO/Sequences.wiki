# Description
Extension methods for the [ISequence interface](ISequence) and its implementations.

# ListenNextFinishedCallback([ISequence](ISequence), Action)
Adds a one time listener to the [OnFinished](ISequence#onfinished) event of the sequence.

`public static void ListenNextFinishedCallback(this ISequence sequence, Action callback)`

## Parameters

> sequence => [ISequence](ISequence)

The sequence being finished.

> callback => Action

The callback for the next time the sequence finishes.

# EndThen([ISequence](ISequence), Action)
Adds a one time listener to the [OnFinished](ISequence#onfinished) event of the sequence then [ends](#end) the sequence.

`public static void EndThen(this ISequence sequence, Action onEnd)`

## Parameters

> sequence => [ISequence](ISequence)

The sequence being finished.

> onEnd => Action

The callback for when the sequence finishes.

# method
desc
`code`

# method
desc
`code`
