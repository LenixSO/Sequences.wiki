*Implements [ISequence](ISequence)*

# Description
Runs one of its child sequences each time [Begin()](#begin) is called, cycling through them in a round-robin order.

# Parameters
## Constructors
| Constructor | Description |
| :- | :- |
| [ShiftingSequences(params ISequence\[\])](#shiftingsequencesparams-isequence) | Initializes a new instance with the specified sequences. |

## Properties
| Property | Description |
| :- | :- |
| [name](#name) | The name of the sequence. |
| [running](#running) | Is the sequence currently running? |
| [count](#count) | The current number of [ISequence](ISequence) it contains. |
| [currentSequence](#currentSequence) | The currently running [ISequence](ISequence), or the next one to be executed. |
| [this\[int\]](#thisint) | Gets or sets the [ISequence](ISequence) at the specified index. |

## Events
| Event | Description |
| :- | :- |
| [OnFinished](#onfinished) | Event triggered when the sequence finishes. |

## Methods
| Method | Description |
| :- | :- |
| [Add(ISequence)](#addisequence) | Adds a [ISequence](ISequence) to the list and returns itself, allowing for method chaining. |
| [RemoveAt(int)](#removeatint) | Removes a [ISequence](ISequence) at a specific index in the sequence list. |
| [Clear()](#clear) | Removes all [ISequences](ISequence) in the list. |
| [Contains(ISequence)](#containsisequence) | Checks if a specific [ISequence](ISequence) exists in the sequence list. |
| [IndexOf(ISequence)](#indexofisequence) | Returns the zero-based index of the first occurrence of the specified [ISequence](ISequence) in the sequence list. |
| [LastIndexOf(ISequence)](#lastindexofisequence) | Returns the zero-based index of the last occurrence of the specified [ISequence](ISequence) in the sequence list. |
| [Begin()](#begin) | Begins the sequence. |
| [End()](#end) | Forcefully ends the sequence, bypassing its normal finish procedure. |

# Details
## Constructors
### ShiftingSequences(params ISequence[])
Initializes a new instance with the specified sequences.

`public ShiftingSequences(params ISequence[] sequences)`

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
If [running](#running) is *false*, it will point to the next [ISequence](ISequence) in the round-robin order that will be executed when [Begin()](#begin) is called.

If there's no [ISequence](ISequence) on the list, it will return null.
 
### this\[int\]
Gets or sets the [ISequence](ISequence) at the specified index.

`public ISequence this[int id] { get; set;}`

#### Remarks
If the index being set is higher or equal to [count](#count), the value will be [Added](#addisequence).

## Events
### OnFinished
Event triggered after the [currentSequence](#currentSequence) has triggered its [OnFinished](#onfinished) event.

```
public event Action OnFinished;
```

## Methods
### Add(ISequence)
Adds a [ISequence](ISequence) to the list and returns itself, allowing for method chaining.

```
public ShiftingSequences Add(ISequence sequence)
```

#### Parameters

> sequence => [ISequence](ISequence)

The sequence being added to the list.
 
#### Returns
The ShiftingSequences to which the sequence has been added.
 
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
Begins the [currentSequence](#currentSequence), triggering [OnFinished](#onfinished) once it finishes.

```
public void Begin();
```

#### Remarks
If [running](#running) is true, nothing happens.

If there's no [ISequence](ISequence) on the list, [OnFinished](#onfinished) callback is triggered immediately.

### End()
Calls the [End()](ISequence#end) method of the [currentSequence](#currentSequence).

```
public void End();
```

#### Remarks
If [running](#running) is *false*, nothing happens.
