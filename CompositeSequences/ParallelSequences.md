# Descrição
A sequence que executa múltiplas outras sequences em paralelo. Esta classe gerencia um grupo de [ISequences] que são executadas simultaneamente e sinaliza quando todas as sequences do grupo foram concluídas.
# Parâmetros
## Eventos

| Evento         | Descrição |
| - | - |
| [OnFinished]() | Evento acionado quando todas as [ISequences] em paralelo são finalizadas. |
## Métodos

| Método                     | Descrição |
| -------------------------- | - |
| [Add(Sequence sequence)]() | Adiciona uma [ISequence] para ser executada em paralelo com as outras. |
| [Begin()]()                | Inicia todas as [ISequence] em paralelo.   |
| [End()]()                  | Finaliza todas as sequences da fila.  |
# Detalhes
## Eventos
### OnFinished
Evento acionado quando todas as [ISequence] em paralelo são finalizadas.

```csharp
public event Action OnFinished;
```
#### Observações
Este evento é acionado apenas quando todas as [ISequence] adicionadas forem finalizadas.

Se não houver sequences ou se todas já estiverem finalizadas ao chamar Begin(), o evento é acionado imediatamente.
## Métodos
### Add
Adiciona uma [ISequence] para ser executada em paralelo com as outras.

```csharp
public ParallelSequences Add(ISequence sequence)
```
#### Parâmetros

> sequence - [ISequence]
> 
> A sequence a ser adicionada ao grupo paralelo.
#### Retorno
Retorna a instância atual de ParallelSequences para encadeamento de métodos.
#### Observações
A sequence adicionada terá seu evento OnFinished monitorado para controlar a finalização do grupo.
### Begin
Inicia todas as [ISequences] em paralelo.

```csharp
public void Begin()
```
#### Observações
Se as sequences já estiverem em execução, este método não fará nada.

Se não houver sequences, o evento OnFinished será acionado imediatamente.

O contador de sequences restantes é reiniciado com base no número atual de sequences.
### End
Finaliza todas as [ISequences] da fila

`public void End()`
#### Observações
Se as [ISequences] não estiverem em execução, este método não fará nada.

Todas as sequences serão finalizadas independentemente do seu estado de conclusão.
# Exemplos
## Exemplo 1
```csharp
// Cria uma nova sequência paralela
var parallel = new ParallelSequences();

// Adiciona múltiplas sequences para execução paralela
parallel.Add(new AnimationSequence("anim1"))
        .Add(new AnimationSequence("anim2"))
        .Add(new WaitSequence(2.0f));

// Registra o callback para quando todas terminarem
parallel.OnFinished += () => Console.WriteLine("Todas as sequences terminaram!");

// Inicia a execução paralela
parallel.Begin();

// Para finalizar todas as sequences antes do término natural
// parallel.End();
```
## Exemplo 2
```csharp
// Exemplo com sequences de diferentes durações
var parallel = new ParallelSequences();
parallel.Add(new WaitSequence(1.0f))  // Termina após 1 segundo
        .Add(new WaitSequence(2.0f))  // Termina após 2 segundos
        .Add(new WaitSequence(1.5f)); // Termina após 1.5 segundos

parallel.OnFinished += () => {
    // Este callback será executado após 2 segundos (a maior duração)
    Debug.Log("Todas as waits completadas!");
};

parallel.Begin();
```
