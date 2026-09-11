*Implements [ISequence](ISequence)*

# Description
A customizable sequence of actions that allows you to specify custom begin and end actions.

# Parameters
## Constructors

| Constructor | Description |
| :- | :- |
| [CustomSequence(Action)](#customsequenceaction) | Initializes a new sequence where a single action is executed on Begin, followed by finishing the sequence. |
| [CustomSequence(Action, Action)](#customsequenceaction-action) | Initializes a sequence with customizable begin and end actions. |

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
| [End()](#end) | Calls the end action defined on the constructor (if any) and finishes the sequence. |
| [SetEndAction(Action)](#setendactionaction) | Overrides the end action of the sequence. |
| [FinishSequence()](#finishsequence) | Marks the sequence as finished and triggers the OnFinished event. |

## Static Methods

| Method | Description |
| :- | :- |
| [EmptySequence()](#emptysequence) | Returns an empty sequence that does nothing when executed. |

# Details
## Constructors
### CustomSequence(Action)
Initializes a new sequence where a single action is executed on [Begin](#begin), followed by finishing the sequence.

```csharp
public CustomSequence(Action action)
```
#### Parameters

> action => Action

The action to execute when [Begin()](#begin) is called.

#### Remarks
After [Begin()](#begin) is called _action_ will be invoked, followed by an [End()](#end) method call.

If not overridden by [SetEndAction(Action)](#setendactionaction), the [End()](#end) method will just call [FinishSequence()](#finishsequence).

### CustomSequence(Action, Action)
Initializes a sequence with customizable begin and end actions.

```csharp
public CustomSequence(Action beginAction, Action endAction)
```
#### Parameters

> beginAction => Action

The action to execute when [Begin()](#begin) is called.

> endAction => Action

The action to execute when [End()](#end) is called.

#### Remarks
The sequence will only finish when the [End()](#end) method is called.

Right after the _endAction_ is invoked, the [FinishSequence()](#finishsequence) method is called.

## Properties
### name
The name of the sequence.

`public string name { get; set; }`

### running
A flag that indicates if the sequence is currently running or not; i.e. if the [Begin()](#begin) method has been called and [OnFinished](#onfinished) event hasn't been invoked since last [Begin()](#begin) call.

`public bool running { get; }`

## Events

### OnFinished
Event triggered when the sequence finishes.

```
public event Action OnFinished;
```

#### Remarks
When no end action is given on object creation, this event is triggered right after [Begin()](#begin) is called.

When an end action is provided, this event will trigger right after [End()](#end) is called.

This event can be triggered at any time by calling [FinishSequence()](#finishsequence).

## Methods
### Begin()
Triggers the begin action provided during object creation.

```csharp
public void Begin()
```

#### Remarks
If no end action is provided at object creation, it also [End](#end) the sequence.

### End()
If an end action was provided, either from the constructor or by calling [SetEndAction(Action)](#setendactionaction), trigger it.

```csharp
public void End()
```

#### Remarks
This method calls [FinishSequence()](#finishsequence), regardless of whether an end action was provided.

### SetEndAction(Action)
Overrides the end action of the sequence.

```csharp
public CustomSequence SetEndAction(Action action)
```

#### Parameters

> action => Action

The custom action to invoke when [End()](#end) is called.

#### Returns
Returns the current sequence instance for method chaining.

### FinishSequence()
Marks the sequence as finished and triggers the OnFinished event.

```csharp
public void FinishSequence()
```

## Static Methods
### EmptySequence
Returns an empty sequence that does nothing when executed.

```csharp
public static CustomSequence EmptySequence()
```
#### Returns
A CustomSequence that does nothing and immediately finishes when [Begin()](#begin) is called.
