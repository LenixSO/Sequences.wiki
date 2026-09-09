*Implements [ISequence](ISequence)*

# Description
Represents a sequence that executes a main sequence, and when that sequence triggers its [OnFinished](ISequence#onfinished) callback, it triggers its own [OnFinished](#onfinished) callback and [begins](ISequence#begin) a follow-up sequence.

# Parameters
## Constructors

| Constructor | Description |
| :- | :- |
| [FollowUpSequence(ISequence, ISequence)](#followupsequenceisequence-isequence) | Initializes a new instance of the FollowUpSequence class with the specified main and follow-up sequences. |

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
| [Begin()](#begin) | Begins execution of the main sequence. The follow-up sequence will automatically start when the main sequence completes. |
| [End()](#end) | Forcefully ends the running sequence, bypassing its normal finish procedure. |

# Details
## Constructors
### FollowUpSequence(ISequence, ISequence)
Initializes a new instance of the FollowUpSequence class with the specified main and follow-up sequences.

```csharp
public FollowUpSequence(ISequence mainSequence, ISequence followUpSequence)
```
#### Parameters

> mainSequence => ISequence

The main sequence to execute first.

> followUpSequence => ISequence

The sequence to execute immediately after the main sequence finishes.

## Properties
### name
The name of the sequence.

`public string name { get; set; }`

### running
A flag that indicates if the sequence is currently running or not; i.e. if the [Begin()](#begin) method has been called and [OnFinished](#onfinished) event hasn't been invoked since last [Begin()](#begin) call.

`public bool running { get; }`

## Events
### OnFinished
Triggered when the main sequence finishes its operations, right before the follow-up sequence begins.

```csharp
public event Action OnFinished;
```

## Methods
### Begin
Begins execution of the main sequence. The follow-up sequence will automatically start when the main sequence completes.

```csharp
public void Begin()
```

### End
Forcefully ends the running sequence, bypassing its normal finish procedure.

```csharp
public void End()
```

#### Remarks
This method will also call [End()](ISequence#end) on the follow-up sequence after the main sequence ends.
