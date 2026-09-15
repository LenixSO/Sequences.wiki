*Implements [ISequence](ISequence)*

# Description
Wraps a [ISequence](ISequence), triggering a callback when [Begin()](#begin) and [End()](#end) are called.

# Parameters
## Constructors

| Constructor | Description |
| :- | :- |
| [ObserverSequence(ISequence, Action, Action)](#observersequencesisequence-action-action) | Initializes a new instance with the specified begin and/or end callbacks; both callbacks are optional. |

## Properties

| Property | Description |
| :- | :- |
| [name](#name) | The name of the sequence. |
| [running](#running) | Is the sequence currently running? |

## Events

| Event | Description |
| :- | :- |
| [OnBeginCall](#onbegincall) | Event triggered when the [Begin()](#begin) method is called. |
| [OnEndCall](#onendcall) | Event triggered when the [End()](#end) method is called. |
| [OnFinished](#onfinished) | Event triggered when the sequence finishes. |

## Methods

| Method | Description |
| :- | :- |
| [Begin()](#begin) | Begins the sequence. |
| [End()](#end) | Forcefully ends the sequence, bypassing its normal finish procedure. |

# Details
## Constructors
### ObserverSequence(ISequence, Action, Action)
Initializes a new instance with the specified begin and/or end callbacks.

`public ObserverSequence(ISequence sequence, Action onBeginCall = null, Action onEndCall = null)`

#### Parameters

> sequence => [ISequence](ISequence)

The sequence this observer wraps.

> onBeginCall => Action

The listener for the [OnBeginCall](#onbegincall).

> onEndCall => Action

The listener for the [OnEndCall](#onendcall).

## Properties
### name
The name of the sequence.

`public string name { get; set; }`

### running
A flag that indicates if the sequence is currently running; i.e., [Begin()](#begin) method has been called and [OnFinished](#onfinished) event hasn't been invoked since the last [Begin()](#begin) call.

`public bool running { get; }`

## Events
### OnBeginCall
Event triggered when [Begin()](#begin) is called.

```
public event Action OnBeginCall;
```

#### Remarks
This event is triggered right before [Begin()](#begin) is called on the child sequence, to avoid confusion in cases where the child sequence ends immediately, which would cause [OnFinished](#onfinished) to trigger before this callback is triggered.
 
### OnEndCall
Event triggered when [End()](#end) is called.

```
public event Action OnEndCall;
```

#### Remarks
This event is triggered right before [End()](#end) is called on the child sequence, to avoid confusion in cases where the child sequence ends immediately, which would cause [OnFinished](#onfinished) to trigger before this callback is triggered.
 
### OnFinished
Event triggered after the child sequence has triggered its [OnFinished](ISequence#onfinished) event.

```
public event Action OnFinished;
```
 
## Methods
### Begin()
Triggers the [OnBeginCall](#onbegincall) event and [Begin()](ISequence#begin) the child sequence.

```
public void Begin();
```

#### Remarks
If [running](#running) is true, nothing happens.

### End()
Triggers the [OnEndCall](#onendcall) event and calls the [End()](ISequence#end) method of the child sequence.

```
public void End();
```

#### Remarks
If [running](#running) is false, nothing happens.
