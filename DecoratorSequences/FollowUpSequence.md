*Implements [ISequence](ISequence)*

# Description
<<<<<<< HEAD
Represents a sequence that executes a main sequence and then automatically begins a follow-up sequence upon completion.
The main sequence is executed first, and when it finishes, the follow-up sequence begins automatically.

# Parameters
## Constructors

| Constructor | Description |
| :- | :- |
| [FollowUpSequence(ISequence, ISequence)](#followupseuqenceisequence-isequence) | Initializes a new instance with the specified main and follow-up sequences. |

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
| [Begin()](#begin) | Begins the main sequence. The follow-up sequence will automatically start when the main sequence ends. |
| [End()](#end) | Forcefully ends running main or follow-up sequence. |

# Detalhes
## Construtores
### FollowUpSequence(ISequence,ISequence)
=======
Represents a sequence that executes a main sequence, and when that sequence triggers its [OnFinished](ISequence#onfinished) callback, it [begins](ISequence#begin) a follow-up sequence and triggers its own [OnFinished](#onfinished) callback.

# Parameters
## Constructors

| Construtor | Description |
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

## Métodos

| Method | Description |
| :- | :- |
| [Begin()](#begin) | Begins execution of the main sequence. The follow-up sequence will automatically start when the main sequence completes. |
| [End()](#end) | Forcefully ends running sequence, bypassing its normal finish procedure. |

# Details
## Constructors
### FollowUpSequence(ISequence, ISequence)
>>>>>>> c94f3d897491f6a528133d60fa40e96860b652b5
Inicializa uma nova instância da classe FollowUpSequence com as sequências principal e de acompanhamento especificadas

```csharp
public FollowUpSequence(ISequence mainSequence, ISequence followUpSequence)
```
#### Parâmetros

> mainSequence => ISequence

A sequência principal a ser executada primeiro

> followUpSequence => ISequence

A sequência a ser executada imediatamente após o término da sequência principal
## Eventos
### OnFinished
Ocorre quando a sequência principal termina sua execução, logo antes da sequência de acompanhamento começar

```csharp
public event Action OnFinished;
```
## Métodos
### Begin
Inicia a execução da sequência principal. A sequência de acompanhamento começará automaticamente quando a sequência principal for concluída

```csharp
public void Begin()
```
### End
Finaliza tanto a sequência principal quanto a sequência de acompanhamento, parando a execução de ambas

```csharp
public void End()
```
#### Observações
Este método chama o método End em ambas as sequências, principal e de acompanhamento

# Exemplos

```csharp
// Exemplo 1: Sequência de seguimento simples
var mainSequence = new CustomSequence(() => Console.WriteLine("Sequência principal"));
var followUpSequence = new CustomSequence(() => Console.WriteLine("Sequência de acompanhamento"));

var followUp = new FollowUpSequence(mainSequence, followUpSequence);
followUp.OnFinished += () => Console.WriteLine("Sequência principal terminou, iniciando acompanhamento...");
followUp.Begin();

// Exemplo 2: Múltiplas sequências em cadeia
var first = new CustomSequence(() => Console.WriteLine("Primeira tarefa"));
var second = new CustomSequence(() => Console.WriteLine("Segunda tarefa"));
var third = new CustomSequence(() => Console.WriteLine("Terceira tarefa"));

var firstFollowUp = new FollowUpSequence(first, second);
var secondFollowUp = new FollowUpSequence(firstFollowUp, third);

secondFollowUp.Begin(); // Executa first, then second, then third

// Exemplo 3: Finalizando uma sequência de seguimento
var longMain = new CustomSequence(() => {
    Console.WriteLine("Iniciando tarefa longa...");
    // Simula trabalho longo
    Thread.Sleep(2000);
});
var quickFollowUp = new CustomSequence(() => Console.WriteLine("Tarefa rápida"));

var longFollowUp = new FollowUpSequence(longMain, quickFollowUp);
longFollowUp.Begin();

// Se necessário, podemos finalizar ambas as sequências
// longFollowUp.End(); // Isso para a sequência longa (se ainda estiver em execução) e a sequência rápida

// Exemplo 4: Sequência com setup seguida de ação principal
var setupSequence = new CustomSequence(() => Console.WriteLine("Preparando ambiente..."));
var mainActionSequence = new CustomSequence(() => Console.WriteLine("Executando ação principal"));

var setupThenMain = new FollowUpSequence(setupSequence, mainActionSequence);
setupThenMain.Begin(); // Executa o setup primeiro, depois a ação principal automaticamente
```
