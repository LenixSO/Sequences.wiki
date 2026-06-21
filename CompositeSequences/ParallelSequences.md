*Implements [ISequence](ISequence)*

# Description
Runs multiple sequences at once and triggers [OnFinished](#onfinished) callback when all of them finished.

# Parameters
## Constructors

| Constructor | Description |
| :- | :- |
| [ParallelSequences(params ISequence\[\])](#parallelsequencesparams-isequence) | Initializes a new instance with the specified sequences. |

## Properties

| Property | Description |
| :- | :- |
| [name](#name) | The name of the sequence. |
| [running](#running) | Is the sequence currently running? |
| [count](#count) | The current amount of [ISequence](ISequence) it contains. |
| [this\[int\]](#thisint) | Gets or sets the [ISequence](ISequence) at the specified index. |

## Events

| Event | Description |
| :- | :- |
| [OnFinished](#onfinished) | Event triggered when all the [sequences](ISequence) in the list are finished. |

## Methods

| Method | Description |
| :- | :- |
| [Add(ISequence)](#addisequence) | Adds a [ISequence](ISequence) to the list and returns itself, allowing for method chaining. |
| [Remove(ISequence)](#removeisequence) | Removes a [ISequence](ISequence) from the list. |
| [Contains(ISequence)](#containsisequence) | Checks if a specific [ISequence](ISequence) exists in the list. |
| [Clear()](#clear) | Removes all [ISequences](ISequence) in the list. |
| [Begin()](#begin) | Begins all [ISequences](ISequence) in the list. |
| [End()](#end) | Forcefully ends all *running* [ISequences](ISequence) in the list, bypassing their normal finish procedure. |

# Details
## Constructors
### ParallelSequences(params ISequence[])
Initializes a new instance with the specified sequences.

`public ParallelSequences(params ISequence[] sequences)`

#### Parameters

> sequences => [ISequence\[\]](ISequence)

The sequences being added to the list.

## Properties
### name
The name of the sequence.

`public string name { get; set; }`

### running
A flag that indicates if the sequence is currently running or not; i.e. if the [Begin()](#begin) method has been called and [OnFinished](#onfinished) event hasn't been invoked since last [Begin()](#begin) call.

`public bool running { get; }`

### count
The current amount of [ISequence](ISequence) it contains.

`public int count { get; }`

### this\[int\]
Gets or sets the [ISequence](ISequence) at the specified index.

`public ISequence this[int id] { get; set;}`

## Events
### OnFinished
Event triggered after all [ISequences](ISequence) of the list have triggered their [OnFinished](ISequence#onfinished) event.

```
public event Action OnFinished;
```

## Methods
### Add(ISequence)
Adds a [ISequence](ISequence) to the list and returns itself, allowing for method chaining.

```
public ParallelSequences Add(ISequence sequence)
```

#### Parameters

> sequence => [ISequence](ISequence)

The sequence being added to the list.
 
#### Returns
The ParallelSequences to which the sequence has been added.
 
### Remove(ISequence)
Removes the specified [ISequence](ISequence) from the list.

```
public void Remove(ISequence sequence);
```

#### Parameters

> sequence => [ISequence](ISequence)

The sequence being removed.

### Contains(ISequence)
Checks if a specific [ISequence](ISequence) exists in the list.

```
public bool Contains(ISequence sequence)
```

#### Parameters

> sequence => [ISequence](ISequence)

The [ISequence](ISequence) being verified.

#### Returns
Returns true if the [ISequence](ISequence) exists on the list, and false if it doesn't.

### Clear()
Removes all [ISequences](ISequence) in the list.

`public void Clear();`

### Begin()
Begins all the sequences in the list.

```
public void Begin();
```

#### Remarks
If [running](#running) is true, nothing happens.

If there's no [ISequence](ISequence) on the list, [OnFinished](#onfinished) callback is triggered immediately.

### End()
Calls the [End()](ISequence#end) method of all [ISequence](ISequence) in the list that [running](ISequence#running) is currently true.

```
public void End();
```
