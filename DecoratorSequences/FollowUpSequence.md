Implementa: ()
# Descrição
Representa uma sequência que executa uma sequência principal e então automaticamente inicia uma sequência de acompanhamento após a conclusão. A sequência principal é executada primeiro, e quando termina, a sequência de acompanhamento começa automaticamente.
# Parâmetros
## Construtores

| Construtor                                | Descrição                                                                                                              |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| [FollowUpSequence(ISequence,ISequence)]() | Inicializa uma nova instância da classe FollowUpSequence com as sequências principal e de acompanhamento especificadas |
## Eventos

| Evento         | Descrição                                                                                                   |
| -------------- | ----------------------------------------------------------------------------------------------------------- |
| [OnFinished]() | Ocorre quando a sequência principal termina sua execução, logo antes da sequência de acompanhamento começar |
## Métodos

| Método    | Descrição                                                                                                                                   |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| [Begin]() | Inicia a execução da sequência principal. A sequência de acompanhamento começará automaticamente quando a sequência principal for concluída |
| [End]()   | Finaliza tanto a sequência principal quanto a sequência de acompanhamento, parando a execução de ambas                                      |
# Detalhes
## Construtores
### FollowUpSequence(ISequence,ISequence)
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
