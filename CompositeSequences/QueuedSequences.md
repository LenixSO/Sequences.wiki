*Implements [ISequence](ISequence)*

# Description
Manages a list of [ISequences](ISequence), running them in sequence and triggering the [OnFinished](ISequence#onfinished) callback when all of them finished.
# Parâmetros
## Propriedades

| Propriedade         | Descrição                                                                                                                                                                                                |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [currentSequence]() | O () atual (null se não existir nenhum). |
| [running]()         | Indica se o SequenceManager está rodando                                                                                                                                                                 |
| [sequenceCount]()   | A quantidade de () na fila.              |

## Eventos

| Evento                | Descrição                                                                                                                                                                                                               |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [OnSequenceChanged]() | Chamado quando a () atual mudar.                        |
| [OnFinished]()        | Evento chamado quando o último () da fila chega ao fim. |
## Métodos Públicos

| Método                             | Descrição                                                                                                                                                                                                                                                                                                                                                                         |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Add(ISequence)]()                 | Adiciona um () à fila.                                                                                                                                                                                            |
| [Insert(ISequence, ISequence)]()   | Insere um () diretamente após outro () escolhido. |
| [InsertSequence(ISequence, int)]() | Insere um () em um index específico na lista.                                                                                                                                                                     |
| [Contains(ISequence)]()            | Verifíca se o SequenceManager contém um () específico.                                                                                                                                                            |
| [ClearSequence()]()                | Esvazia a fila de ().                                                                                                                                                                                             |
| [Begin()]()                        | Inicia o primeiro () da fila.                                                                                                                                                                                     |
| [End()]()                          | Chama o End() de todos os () da fila, encerrando eles em ordem.                                                                                                                                                   |
| [EndCurrent()]()                   | Finaliza o () atual                                                                                                                                                                                               |
| [IndexOf(ISequence)]()             | Retorna o Index da primeira instância do () no SequenceManager.                                                                                                                                                   |
| [LastIndexOf(ISequence)]()         | Retorna o Index da última instância do () no SequenceManager.                                                                                                                                                     |
# Detalhes
## Propriedades
### running
Indica se o SequenceManager está rodando.
```
public bool running { get; }
```
### sequenceCount
A quantidade de () na fila.
```
public int sequenceCount { get; }
```
### currentSequence
O () atual.
```
public ISequence currentSequence { get; }
```
#### Observações
Enquanto o [running]() for falso, a propriedade vai apontar para o primeiro () da fila.

Se não houver nenhum () na fila, a propriedade retorna nulo.
## Eventos
### OnSequenceChanged
Chamado quando o [currentSequence]() muda.
```
public event Action OnSequenceChanged;
```
#### Observações
O evento é chamado imediatamente ao chamar o Método [Begin()](), mesmo que o [currentSequence]() não tenha mudado.
### OnFinished
Chamado quando o todos os () da fila forem finalizados.
```
public event Action OnFinished;
```
## Métodos
### Add(ISequence)
Adiciona um () à fila.
```
public SequenceManager Add(ISequence sequence)
```
#### Parâmetros
> sequence => ()

O () a ser adicionado a fila.
#### Retorno
O SequenceManager em que o () foi adicionado.
### InsertAfter(ISequence, ISequence)
Insere um () diretamente após outro () escolhido.
```
public SequenceManager InsertAfter(ISequence sequence, ISequence afterSequence)
```
#### Parâmetros
> sequence => ()

O () a ser adicionado a fila.

> afterSequence => ()

O () que executará antes do inserido.
#### Retorno
O SequenceManager em que o () foi adicionado.
#### Observações
Se o *afterSequence* não for encontrado. o *sequence* será adicionado ao final da fila.

Se o *afterSequence* já estiver passado, o *sequence* ainda será inserido, mesmo que ele não seja executado.
### InsertSequence(ISequence, int)
Insere um () em um index específico na lista.
```
public SequenceManager InsertSequence(ISequence sequence, int id)
```
#### Parâmetros
> sequence => ()

O () a ser adicionado a fila.

> id => int

O index em que o *sequence* será inserido.
#### Retorno
O SequenceManager em que o () foi adicionado.
### Contains(ISequence)
Verifíca se o SequenceManager contém um () específico.
```
public bool Contains(ISequence sequence)
```
#### Parâmetros
> sequence => ()

O () que será verificado.
#### Retorno
Retorna true se o SequenceManager contém o (); false se não conter.
### IndexOf(ISequence)
Retorna o Index da primeira instância do () no SequenceManager.
```
public int IndexOf(ISequence sequence)
```
#### Parâmetros
> sequence => ()

O () que será verificado.
#### Retorno
O Index to *sequence* no SequenceManager. Caso não seja encontrado, retorna -1.
### LastIndexOf(ISequence)
Retorna o Index da última instância do () no SequenceManager.
```
public int LastIndexOf(ISequence sequence)
```
#### Parâmetros
> sequence => ()

O () que será verificado.
#### Retorno
O Index to *sequence* no SequenceManager. Caso não seja encontrado, retorna -1.
### ClearSequence()
Remove todos os () atualmente na fila do SequenceManager.
```
public void ClearSequence()
```
### Begin()
Inicia a execução dos () atualmente na fila do SequenceManager, começando pelo primeiro.
```
public void Begin()
```
#### Observações
Se [running]() for true, o SequenceManager **Não** é iniciado novamente.

Caso não exista nenhum () na fila, o SequenceManager é terminado imediatamente e [OnFinished]() é chamado.
### End()
Termina o () atual. Todos os próximos () da fila serão imediatamente finalizados assim que se tornarem o () atual. 
```
public void End()
```
### EndCurrent()
Termina o () atual.
```
public void EndCurrent()
```
## Exemplos
