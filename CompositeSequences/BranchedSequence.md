*Implements [ISequence](ISequence)*

# Description
Represents a sequence that branches between two different sequences (main and alternative) based on a specified condition. Only one of the sequences will be executed when begun.

# Parameters
## Constructors

| Constructor | Description |
| :- | :- |
| [BranchedSequence(ISequence, ISequence, Func<bool>)](#branchedsequenceisequence-isequence-funcbool) | Initializes a new instance of the BranchedSequence class with specified main sequence, alternative sequence, and branching condition. |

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
| [Begin()](#begin) | Checks condition, and [begins](ISequence#begin) the main or alternative [ISequence](ISequence) depending on the result. |
| [End()](#end) | Forcefully ends running sequence, bypassing its normal finish procedure. |

# Details
## Constructors
### BranchedSequence(ISequence, ISequence, Func\<bool\>)
Initializes a new instance of the BranchedSequence class with specified main sequence, alternative sequence, and branching condition.

`public BranchedSequence(ISequence main, ISequence alt, Func<bool> contidion)`

#### Parameters

> main => [ISequence](ISequence)

The [ISequence](ISequence) executed if the *condition* returns true.

> alt => [ISequence](ISequence)

The [ISequence](ISequence) executed if the *condition* returns false.

> contidion => Func\<bool>

The condition delegate that determines which sequence to execute.

#### Remarks
The *condition* is only evaluated when [Begin()](#begin) is called.

## Properties
### name
The name of the sequence.

`public string name { get; set; }`

### running
A flag that indicates if the sequence is currently running or not; i.e. if the [Begin()](#begin) method has been called and [OnFinished](#onfinished) event hasn't been invoked since last [Begin()](#begin) call.

`public bool running { get; }`

## Events
### OnFinished
Event triggered after the running [ISequences](ISequence) have triggered their [OnFinished](ISequence#onfinished) event.

```
public event Action OnFinished;
```

## Methods
### Begin()
Checks condition, and [begins](ISequence#begin) the main or alternative [ISequence](ISequence) depending on the result.

```
public void Begin();
```

### End()
Calls the [End()](ISequence#end) method of the running [ISequence](ISequence).

```
public void End();
```
