# Description
Represents a sequence of events that can be started and ended manually.

# Parameters
## Fields

| Field | Description |
| :----- | :-------- |
| [name](#name) | The name of the sequence. |
| [running](#running) | Is the sequence currently running? |

## Events

| Event | Description |
| :----- | :-------- |
| [OnFinished](#onfinished) | Event triggered when the sequence finishes. |

## Methods

| Method | Description |
| :----- | :-------- |
| [Begin()](#begin) | Begins the sequence.  |
| [End()](#end)   | Forcefully ends the sequence, bypassing the normal finish procedure. |

# Details
## Fields
### name
The name of the sequence.

`public string name { get; set; }`

### running
A flag that indicates if the sequence is currently running or not; i.e. if the [Begin()](#begin) method has been called and [OnFinished](#onfinished) event hasn't been invoked since last Begin() call.

`public bool running { get; }`

## Events
### OnFinished
Triggered when this sequence finish its operations.

`public event Action OnFinished;`

#### Observações
This event can be called either automatically some time after [Begin()](#begin) was called or only after [End()](#end) is called, depending on the implementation.

## Methods
### Begin()
Begins the sequence operations.

`public void Begin();`

### End()
Ends the sequence operations.

`public void End()`

#### Remarks
Whether the sequence operations ends immediately or some time after this method is called depends on the implementation; if you want to do something only after the sequence ends, it is safer to subscribe to the [OnFinished](#onfinished) event.
