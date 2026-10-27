*Implements [ISequence](ISequence)*

# Description
A sequence that only runs if a specified condition is true.

# Parameters
## Constructors
| Constructor | Description |
| :- | :- |
| [ConditionalSequence(ISequence, Func\<bool\>)](#conditionalsequenceisequence-funcbool) | Initializes a conditional sequence that will only run if the condition is true. |

## Properties
| Property | Description |
| :- | :- |
| [name](#name) | The name of the sequence. |
| [running](#running) | Is the sequence currently running? |

## Events
| Event | Description |
| :- | :- |
| [OnFinished](#onfinished) | Event triggered when the sequence finishes. |

## Methods
| Method | Description |
| :- | :- |
| [Begin()](#begin) | Begins the sequence. |
| [End()](#end) | Forcefully ends the sequence, bypassing its normal finish procedure. |

# Details
## Constructors
### ConditionalSequence(ISequence, Func\<bool\>)
Initializes a conditional sequence that will only run if the condition is true.

`public ConditionalSequence(ISequence sequence, Func\<bool\> sequenceCondition)`

#### Parameters

> sequence => [ISequence](ISequence)

The sequence being run when the condition is true.

> sequenceCondition => Func\<bool\>

The condition for the sequence to run.

#### Remarks
The condition is only checked when [Begin()](#begin) is called, and when the condition is false, this sequence finishes immediately and triggers the [OnFinished](#onfinished) event.

## Properties
### name
The name of the sequence.

`public string name { get; set; }`

### running
A flag that indicates if the sequence is currently running; i.e. if the [Begin()](#begin) method has been called and [OnFinished](#onfinished) event hasn't been invoked since the last [Begin()](#begin) call.

`public bool running { get; }`

## Events
### OnFinished
Triggered if the condition is false when [Begin()](#begin) is called, or after the child sequence triggers its [OnFinished](ISequence#onfinished) event.

```
public event Action OnFinished;
```

## Methods
### Begin()
Checks the condition, and calls [Begin()](ISequence#begin) on the child sequence if the condition is true.

```
public void Begin();
```

#### Remarks
If [running](#running) is true, nothing happens.

If the condition is false, this sequence finishes immediately and triggers the [OnFinished](#onfinished) event.

### End()
Calls [End()](ISequence#end) on the child sequence.

```
public void End();
```

#### Remarks
If [running](#running) is false, nothing happens.
