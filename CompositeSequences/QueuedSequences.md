*Implements [ISequence](ISequence)*

# Description
Manages a list of [ISequences](ISequence), running them one after the other and triggering the [OnFinished](#onfinished) callback when all of them finished.

# Parameters
## Constructors

| Constructor | Description |
| :- | :- |
| [QueuedSequences(params ISequence\[\])](#queuedsequencesparams-isequence) | Initializes a new instance with the specified sequences. |

## Properties

| Property | Description |
| :- | :- |
| [name](#name) | The name of the sequence. |
| [running](#running) | Is the sequence currently running? |
| [count](#count) | The current number of [ISequence](ISequence) it contains. |
| [currentSequence](#currentSequence) | The currently running [ISequence](ISequence). |
| [this\[int\]](#thisint) | Gets or sets the [ISequence](ISequence) at the specified index. |

## Events

| Event | Description |
| :- | :- |
| [OnSequenceChanged](#onsequencechanged) | Event triggered when the *currentSequence* changes. |
| [OnFinished](#onfinished) | Event triggered when the sequence finishes. |

## Methods

| Method | Description |
| :- | :- |
| [Add(ISequence)](#addisequence) | Adds a [ISequence](ISequence) to the list and returns itself, allowing for method chaining. |
| [InsertAfter(ISequence, ISequence)](#insertafterisequence-isequence) | Insert a [ISequence](ISequence) directly after a target sequence. |
| [Insert(int, ISequence)](#insertint-isequence) | Insert a [ISequence](ISequence) at a specific index in the sequence list. |
| [RemoveAt(int)](#removeatint) | Removes a [ISequence](ISequence) at a specific index in the sequence list. |
| [Clear()](#clear) | Removes all [ISequences](ISequence) in the list. |
| [Contains(ISequence)](#containsisequence) | Checks if a specific [ISequence](ISequence) exists in the sequence list. |
| [IndexOf(ISequence)](#indexofisequence) | Returns the zero-based index of the first occurrence of the specified [ISequence](ISequence) in the sequence list. |
| [LastIndexOf(ISequence)](#lastindexofisequence) | Returns the zero-based index of the last occurrence of the specified [ISequence](ISequence) in the sequence list. |
| [Begin()](#begin) | Begins the sequence. |
| [End()](#end) | Forcefully ends the sequence, bypassing its normal finish procedure. |
| [EndCurrent()](#endcurrent) | Forcefully ends the [current sequence](#currentsequence), bypassing its normal finish procedure. |
 
# Details
## Constructors
### QueuedSequences(params ISequence[])
Initializes a new instance with the specified sequences.

`public QueuedSequences(params ISequence[] sequences)`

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
The current number of [ISequence](ISequence) it contains.

`public int count { get; }`

### currentSequence
The currently running [ISequence](ISequence).

`public ISequence currentSequence { get; }`

#### Remarks
If [running](#running) is *false*, it will point to the first [ISequence](ISequence) of the list.

If there's no [ISequence](ISequence) on the list, it will return null.
 
### this\[int\]
Gets or sets the [ISequence](ISequence) at the specified index.

`public ISequence this[int id] { get; set;}`

## Events
### OnSequenceChanged
Event triggered when the [currentSequence](#currentsequence) changes.

```
public event Action OnSequenceChanged;
```

#### Remarks
The event is triggered immediately when the [Begin()](#begin) method is called, even though the [currentSequence](#currentsequence) hasn't changed.

### OnFinished
Event triggered after the last [ISequence](ISequence) of the list has triggered its [OnFinished](ISequence#onfinished) event.

```
public event Action OnFinished;
```
 
## Methods
### Add(ISequence)
Adds a [ISequence](ISequence) to the list and returns itself, allowing for method chaining.

```
public QueuedSequences Add(ISequence sequence)
```

#### Parameters

> sequence => [ISequence](ISequence)

The sequence being added to the list.
 
#### Returns
The QueuedSequences to which the sequence has been added.
 
### InsertAfter(ISequence, ISequence)
Insert a [ISequence](ISequence) directly after a target [ISequence](ISequence).

```
public void InsertAfter(ISequence sequence, ISequence afterSequence)
```

#### Parameters

> sequence => [ISequence](ISequence)

The sequence being inserted into the list.

> afterSequence => [ISequence](ISequence)

The sequence the new sequence is being inserted after.

#### Remarks
If the *afterSequence* is not on the list, the *sequence* will be added to the end of the list.

If this sequence is [running](#running) and the *afterSequence* has already been finished, the inserted *sequence* will not be executed.
 
### Insert(int, ISequence)
Insert a [ISequence](ISequence) at a specific index in the sequence list.

```
public void Insert(int id, ISequence sequence)
```

#### Parameters

> id => int

The index in which the *sequence* is being inserted.

> sequence => [ISequence](ISequence)

The [ISequence](ISequence) being inserted into the list.

### RemoveAt(int)
Removes a [ISequence](ISequence) at a specific index in the sequence list.

```
public void RemoveAt(int index);
```

#### Parameters

> index => int

The index of the sequence being removed.

### Clear()
Removes all [ISequences](ISequence) in the list.

`public void Clear();`

### Contains(ISequence)
Checks if a specific [ISequence](ISequence) exists in the sequence list.

```
public bool Contains(ISequence sequence)
```

#### Parameters

> sequence => [ISequence](ISequence)

The [ISequence](ISequence) being verified.

#### Returns
Returns true if the [ISequence](ISequence) exists on the list, and false if it doesn't.

### IndexOf(ISequence)
Returns the zero-based index of the first occurrence of the specified [ISequence](ISequence) in the sequence list.

```
public int IndexOf(ISequence sequence)
```

#### Parameters

> sequence => [ISequence](ISequence)

The [ISequence](ISequence) being verified.

#### Returns
The zero-based index of the first occurrence of the *sequence* if found; otherwise, -1.

### LastIndexOf(ISequence)
Returns the zero-based index of the last occurrence of the specified [ISequence](ISequence) in the sequence list.

```
public int LastIndexOf(ISequence sequence)
```
#### Parameters

> sequence => [ISequence](ISequence)

The [ISequence](ISequence) being verified.

#### Returns
The zero-based index of the last occurrence of the *sequence* if found; otherwise, -1.

### Begin()
Begins the first sequence, and every subsequent [ISequence](ISequence) on the list after the previous one finishes.

```
public void Begin();
```

#### Remarks
If [running](#running) is true, nothing happens.

If there's no [ISequence](ISequence) on the list, [OnFinished](#onfinished) callback is triggered immediately.

### End()
Calls the [End()](ISequence#end) method of the [currentSequence](#currentsequence) and every following [ISequence](ISequence) on the list as soon as they begin.

```
public void End();
```

### EndCurrent()
Calls the [End()](ISequence#end) method on the [currentSequence](#currentsequence).

```
public void EndCurrent()
```
