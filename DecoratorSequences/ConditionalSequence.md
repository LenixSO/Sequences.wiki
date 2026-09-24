*Implements [ISequence](ISequence)*

# Description
A sequence that only runs if a specified condition is true.

# Parameters
## Constructors
| Constructor | Description |
| :- | :- |
| [ConditionalSequence(ISequence, Func\<bool\>)](#conditionalsequence-bool) | Initializes a conditional sequence that will only run if the condition is true. |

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

## Properties

## Events

## Methods
