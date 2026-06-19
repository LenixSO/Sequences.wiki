Implementa: ()
# Descrição
Uma sequência personalizável de ações que permite especificar ações personalizadas de início e fim.
# Parâmetros
## Construtores

| Construtor                         | Descrição                                                                                                     |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [CustomSequence(Action)]()         | Inicializa uma nova sequência onde uma única ação é executada no Begin, seguida pela finalização da sequência |
| [CustomSequence(Action, Action)]() | Inicializa uma sequência com ações de início e fim personalizáveis                                            |
## Eventos

| Evento         | Descrição                                       |
| -------------- | ----------------------------------------------- |
| [OnFinished]() | Evento acionado quando a sequência é finalizada |
## Métodos

| Método                   | Descrição                                                      |
| ------------------------ | -------------------------------------------------------------- |
| [Begin()]()              | Inicia a sequência invocando a ação de início especificada     |
| [End()]()                | Finaliza a sequência invocando a ação de fim especificada      |
| [SetEndAction(Action)]() | Define uma ação de fim personalizada para esta sequência       |
| [FinishSequence()]()     | Marca a sequência como finalizada e aciona o evento OnFinished |
## Métodos Estáticos
| Método              | Descrição                                                  |
| ------------------- | ---------------------------------------------------------- |
| [EmptySequence()]() | Cria uma sequência vazia que não faz nada quando executada |
# Detalhes
## Construtores
### CustomSequence(Action)
Inicializa uma nova sequência onde uma única ação é executada no [Begin()](), seguida pela finalização da sequência

```csharp
public CustomSequence(Action action)
```
#### Parâmetros

> action => Action

A ação a ser executada quando a [Begin()]() for chamado
#### Observações
Após [Begin()]() ser chamado, esse _action_ será chamado, seguido imediatamente da chamada do método [End()]()

O método [End()]() chamará o [FinishSequence()]()
### CustomSequence(Action, Action)
Inicializa uma sequência com ações de início e fim personalizáveis

```csharp
public CustomSequence(Action beginAction, Action endAction)
```
#### Parâmetros

> beginAction => Action

A ação a ser executada quando a sequência inicia

> endAction => Action

A ação a ser executada quando a sequência termina
#### Observações
A sequência só vai ser finalizada quando o [End()]() for chamado

O [FinishSequence()]() é chamado imediatamente após o _endAction_ for chamado
## Eventos

### OnFinished
Evento acionado quando a sequência é finalizada

```csharp
public event Action OnFinished;
```
## Métodos
### Begin
Inicia a sequência invocando a ação de início especificada

```csharp
public void Begin()
```
#### Observações
Impede a inicialização se a sequência já tiver começado
### End
Finaliza a sequência invocando a ação de fim especificada no [Construtor]() ou a partir do [SetEndAction()]()

```csharp
public void End()
```
#### Observações
Impede a finalização se a sequência não tiver começado
### SetEndAction
Substitui a ação de fim desta sequência

```csharp
public CustomSequence SetEndAction(Action action)
```
#### Parâmetros

> action => Action

A ação personalizada a ser invocada quando a sequência termina
#### Retorno
Retorna a instância atual da sequência para encadeamento de métodos
#### Observações
Por padrão a ação de fim sempre chama o método [FinishSequence()](), ao usar esse método se torna necessário chamar o [FinishSequence()]() no _action_ ou em algum outro momento
### FinishSequence
Marca a sequência como finalizada e aciona o evento OnFinished

```csharp
public void FinishSequence()
```
### EmptySequence
Cria uma sequência vazia que não faz nada quando executada e finaliza imediatamente

```csharp
public static CustomSequence EmptySequence()
```
#### Retorno
Retorna uma nova instância de uma sequência vazia
# Exemplos

```csharp
// Exemplo 1: Sequência com uma única ação
var sequence1 = new CustomSequence(() => Console.WriteLine("Executando ação única"));
sequence1.OnFinished += () => Console.WriteLine("Sequência 1 finalizada");
sequence1.Begin();

// Exemplo 2: Sequência com ações de início e fim separadas
var sequence2 = new CustomSequence(
    () => Console.WriteLine("Iniciando processo longo"),
    () => Console.WriteLine("Limpando recursos")
);
sequence2.Begin();
// ... em algum momento depois
sequence2.End();

// Exemplo 3: Personalizando ação de fim com SetEndAction
var sequence3 = new CustomSequence(() => Console.WriteLine("Processo iniciado"));
sequence3.SetEndAction(() => {
    Console.WriteLine("Ação personalizada de fim");
    Console.WriteLine("Limpando cache");
    sequence3.FinishSequence();
});
sequence3.Begin();
sequence3.End();

// Exemplo 4: Sequência vazia
var emptySequence = CustomSequence.EmptySequence();
emptySequence.Begin(); // Não faz nada, e a sequência termina
```
