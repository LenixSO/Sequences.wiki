*Implements [ISequence](ISequence)*

# Description
A sequence that runs another sequence after performing an initial setup action.

# Parameters
## Constructors

| Constructor | Description |
| :- | :- |
| [SetupSequence(Action,ISequence)](#setupsequenceactionisequence) | Initializes a sequence that will first perform the setup action, then begin the nested sequence. |

## Properties

| Property | Description |
| :- | :- |
| [name](#name) | The name of the sequence. |
| [running](#running) | Is the sequence currently running? |

## Events

| Event | Description |
| :- | :- |
| [OnFinished](#onfinished) | Event triggered when the nested sequence finishes. |

## Methods

| Method | Description |
| :- | :- |
| [Begin()](#begin) | Begins the sequence. |
| [End()](#end) | Ends the nested sequence by invoking its end method.
 |

# Details
## Constructors
### SetupSequence(Action,ISequence)
Initializes a sequence that will first perform the setup action, then begin the nested sequence.

```csharp
public SetupSequence(Action setup, ISequence sequence)
```
#### Parameters

> setup => Action

The setup action to perform before the sequence begins.

> sequence => ISequence

The sequence that will run after the setup is complete.

## Properties
### name
The name of the sequence.

`public string name { get; set; }`

### running
A flag that indicates if the sequence is currently running or not; i.e. if the [Begin()](#begin) method has been called and [OnFinished](#onfinished) event hasn't been invoked since last [Begin()](#begin) call.

`public bool running { get; }`

## Events
### OnFinished
Event triggered when the nested sequence finishes.

```
public event Action OnFinished;
```

## Methods
### Begin()
Begins the sequence by first running the setup action and then starting the nested sequence.

```csharp
public void Begin()
```

### End()
Ends the nested sequence by invoking its end method.

```csharp
public void End()
```
