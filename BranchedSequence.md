Implementa: ()
# Descrição
Representa uma sequência que se ramifica entre duas sequências diferentes (principal e alternativa) com base em uma condição especificada. Apenas uma das sequências será executada quando iniciada.
# Parâmetros
## Construtores

| Construtor                                             | Descrição                                                                                                                                         |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [BranchedSequence(ISequence, ISequence, Func<bool>)]() | Inicializa uma nova instância da classe BranchedSequence com a sequência principal, sequência alternativa e condição de ramificação especificadas |
## Eventos

| Evento         | Descrição                                                                                  |
| -------------- | ------------------------------------------------------------------------------------------ |
| [OnFinished]() | Ocorre quando a sequência ramificada ativa (principal ou alternativa) termina sua execução |
## Métodos

| Método    | Descrição                                                                                                                                                                    |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Begin]() | Inicia a execução da sequência ramificada. A condição é avaliada para determinar se deve executar a sequência principal ou alternativa, então inicia a sequência selecionada |
| [End]()   | Finaliza a sequência ativa (se houver) e limpa os recursos                                                                                                                   |
# Detalhes
## Construtores
### BranchedSequence(ISequence, ISequence, Func\<bool>)
Inicializa uma nova instância da classe BranchedSequence com a sequência principal, sequência alternativa e condição de ramificação especificadas

```csharp
public BranchedSequence(ISequence main, ISequence alt, Func<bool> contidion)
```
#### Parâmetros

> main => ISequence

A sequência principal a ser executada se a condição for avaliada como verdadeira

> alt => ISequence

A sequência alternativa a ser executada se a condição for avaliada como falsa

> contidion => Func\<bool>

O delegado de condição que determina qual sequência executar
#### Observações
A condição é avaliada no momento da chamada do método Begin
## Eventos
### OnFinished
Ocorre quando a sequência ramificada ativa (principal ou alternativa) termina sua execução

```csharp
public event Action OnFinished;
```
## Métodos
### Begin
Inicia a execução da sequência ramificada. A condição é avaliada para determinar se deve executar a sequência principal ou alternativa, então inicia a sequência selecionada

```csharp
public void Begin()
```
#### Observações
Caso a função fornecida seja nula, a sequência principal será executada
### End
Finaliza a sequência ativa (se houver)

```csharp
public void End()
```
#### Observações
Se não houver sequência ativa, este método não faz nada
# Exemplos

```csharp
// Exemplo 1: Sequência ramificada baseada em uma condição simples
var mainSequence = new CustomSequence(() => Console.WriteLine("Executando sequência principal"));
var altSequence = new CustomSequence(() => Console.WriteLine("Executando sequência alternativa"));

bool condition = true;
var branchedSequence = new BranchedSequence(mainSequence, altSequence, () => condition);

branchedSequence.OnFinished += () => Console.WriteLine("Sequência ramificada finalizada");
branchedSequence.Begin(); // Executa a sequência principal

// Exemplo 2: Condição baseada em estado do jogo
var player = new Player { Health = 50 };
var healSequence = new CustomSequence(() => Console.WriteLine("Curando jogador"));
var attackSequence = new CustomSequence(() => Console.WriteLine("Atacando inimigo"));

var branchedCombat = new BranchedSequence(
    healSequence, 
    attackSequence, 
    () => player.Health < 30
);

branchedCombat.Begin(); // Executa a sequência de ataque pois Health (50) >= 30

// Exemplo 3: Condição complexa
var hasKey = false;
var hasWeapon = true;
var openDoorSequence = new CustomSequence(() => Console.WriteLine("Abrindo porta com chave"));
var breakDoorSequence = new CustomSequence(() => Console.WriteLine("Arrombando porta"));

var doorSequence = new BranchedSequence(
    openDoorSequence,
    breakDoorSequence,
    () => hasKey && hasWeapon // Só abre com chave se também tiver arma (exemplo de condição)
);

doorSequence.Begin(); // Executa a sequência de arrombar pois hasKey é false

// Exemplo 4: Finalizando a sequência ramificada
var longMainSequence = new CustomSequence(() => {
    Console.WriteLine("Iniciando sequência longa...");
    // Simula uma sequência longa
    Thread.Sleep(1000);
});
var shortAltSequence = new CustomSequence(() => Console.WriteLine("Sequência curta"));

var branched = new BranchedSequence(longMainSequence, shortAltSequence, () => false);
branched.Begin(); // Executa a sequência curta

// Em algum momento, se quisermos finalizar a sequência ativa manualmente
// branched.End(); // Iria finalizar a sequência curta, se ainda estiver em execução
```
