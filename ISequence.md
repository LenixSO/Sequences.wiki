# Descrição
A interface que define uma sequência de ações que podem ser iniciadas e terminadas manualmente.

# Parâmetros
## Eventos

| Evento | Descrição |
| :----- | :-------- |
| [OnFinished](#onfinished) | Evento chamado quando a sequência chega ao fim. |

## Métodos

| Método | Descrição |
| :----- | :-------- |
| [Begin()](#begin) | Inicia a sequência.  |
| [End()](#end)   |Termina a sequência. |

# Detalhes
## Eventos
### OnFinished
Chamado quando o ISequence finalizar todas as suas operações após Begin() ser chamado.

`public event Action OnFinished;`

#### Observações
Esse evento pode ser chamado tanto após um tempo depois do Begin() ser chamado ou apenas após o End() ser chamado. Isso vai depender da implementação.

## Métodos
### Begin()
Inicia as operações do ISequence.

`public void Begin();`

### End()
Marca o ISequence para a finalização de suas operações. 

`public void End()`

#### Observações
Dependendo da implementação, essa função pode não terminar as operações imediatamente, então é mais seguro ouvir o evento OnFinished para qualquer função que precise ser executada após a finalização do ISequence.
