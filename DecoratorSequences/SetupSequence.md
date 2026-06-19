Implementa: ()
# Descrição
Uma sequência que executa outra sequência após realizar uma ação de configuração inicial.
# Parâmetros
## Construtores

| Construtor                               | Descrição                                                                                                     |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [SequenceWithSetup(Action, ISequence)]() | Inicializa uma sequência que primeiro executará a ação de configuração e depois iniciará a sequência aninhada |
## Eventos

| Evento         | Descrição                                       |
| -------------- | ----------------------------------------------- |
| [OnFinished]() | Evento acionado quando a sequência é finalizada |
## Métodos

| Método      | Descrição                                                                                             |
| ----------- | ----------------------------------------------------------------------------------------------------- |
| [Begin()]() | Inicia a sequência executando primeiro a ação de configuração e depois iniciando a sequência aninhada |
| [End()]()   | Finaliza a sequência aninhada invocando seu método de fim                                             |
# Detalhes
## Construtores
### SequenceWithSetup(Action,ISequence)
Inicializa uma sequência que primeiro executará a ação de configuração e depois iniciará a sequência aninhada

```csharp
public SequenceWithSetup(Action setup, ISequence sequence)
```
#### Parâmetros

> setup => Action

A ação de configuração a ser executada antes da sequência começar

> sequence => ISequence

A sequência que será executada após a configuração estar completa
## Propriedades
## Eventos
### OnFinished
Evento acionado quando a sequência é finalizada

```csharp
public event Action OnFinished;
```
## Métodos
### Begin
Inicia a sequência executando primeiro a ação de configuração e depois iniciando a sequência aninhada

```csharp
public void Begin()
```
#### Observações
Primeiro executa a ação de configuração e depois chama o método Begin da sequência aninhada
### End
Finaliza a sequência aninhada invocando seu método de fim

```csharp
public void End()
```
#### Observações
Este método chama o método End da sequência aninhada
# Exemplos

```csharp
// Exemplo 1: Sequência com configuração básica
var mainSequence = new CustomSequence(() => {
    Console.WriteLine("Executando sequência principal");
});

var setupSequence = new SequenceWithSetup(
    () => Console.WriteLine("Preparando ambiente..."), // Ação de setup
    mainSequence                                        // Sequência principal
);

setupSequence.OnFinished += () => Console.WriteLine("Todas as sequências finalizadas");
setupSequence.Begin();

// Exemplo 2: Múltiplas sequências com setup
var firstSequence = new CustomSequence(() => Console.WriteLine("Primeira tarefa"));
var secondSequence = new CustomSequence(() => Console.WriteLine("Segunda tarefa"));

var setupForFirst = new SequenceWithSetup(
    () => Console.WriteLine("Configurando para primeira tarefa"),
    firstSequence
);

var setupForSecond = new SequenceWithSetup(
    () => Console.WriteLine("Configurando para segunda tarefa"),
    secondSequence
);

// Exemplo 3: Setup com validação
var validationSequence = new SequenceWithSetup(
    () => {
        if (!File.Exists("config.txt"))
            throw new FileNotFoundException("Arquivo de configuração não encontrado");
        Console.WriteLine("Configuração validada");
    },
    new CustomSequence(() => Console.WriteLine("Processando dados..."))
);

try {
    validationSequence.Begin();
} catch (FileNotFoundException ex) {
    Console.WriteLine($"Erro: {ex.Message}");
}
```
