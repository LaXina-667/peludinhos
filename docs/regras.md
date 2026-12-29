# Regras do Peludinhos

> Documento vivo. O que o Jaspion passou tá na seção 1, já com retificações.

## 1. Regras implementadas e validadas

- **Baralho:** um baralho completo (52 cartas), sem coringa.
- **Jogadores:** 4 pessoas. Todas as cartas são divididas entre elas, 13 pra cada.
- **Quem começa:** quem tem o **3 de ouros**, a *visão dourada*, a menor carta do jogo, o arranjo de abertura tem que incluir o 3♦ (pode ser carta solta, dru-dru/trio de 3 com o 3♦, ou um arranjo de 5 com ele).
- **Ordem:** depois do primeiro, cada um joga na sequência de onde está sentado.
- **Arranjos:** pode-se jogar arranjos de **2 e 3 cartas de igual valor numérico* ou *5 cartas**, assim como **só uma** carta.
- **Arranjos de 5 cartas:** Os arranjos de 5 são, em ordem de valor **sequência < flush < full house < quadra mais descarte < straight flush**, Arranjo de 5 de um tipo mata arranjo de 5 de outro. (retificado em 18/12/2026).
- **Valores:** a ordem de valores é 3 < 4 < 5 < 6 < 7 < 8 < 9 < 10 < J < K < Q < A < 2.
- **Naipes:** em empate de valor, a ordem é ♦ < ♥ < ♠ < ♣. Em cartas soltas e duplas, compara-se o naipe da carta mais alta; em arranjos de 5 do mesmo tipo, comparam-se os valores primeiro e, se empatarem, o naipe da carta mais alta. Trincas de mesmo valor não empatam durante a partida, pois as cartas de um trio possível impedem outro jogador de ter outro trio igual.
- **Como matar:** vai se matando dentro da sequência proposta, sempre do mesmo tipo. Ex.: *dupla (dru-dru) só mata com dupla*. Pode-se passar mesmo possuindo carta ou arranjo que mata. Quando todos os outros 3 passam. Quem jogou por último lidera a próxima rodada com qualquer arranjo
- **Online:** mesas com 4 pessoas; 1, 2 ou 3 podem ser humanos, o resto joga no computador.
- **Jargão:** *dru-dru* = dupla; *visão dourada* = 3♦; *Ronaldo* = dama de paus (Q♣), *mambaia* = Menor carta ainda não jogada

## 2. Decisões de implementação, pendentes de retificação.

Legenda: **Hoje** = como o app tá programado. 

| # | Pergunta | Hoje no app | Onde mexe |
|---|----------|-------------|-----------|
| 1 | Quem passa pode voltar a jogar na mesma rodada? | **Não.** Deve ser facultado ao jogador voltar a jogar após passar | `game.py` (`_advance`) |
| 2 | Naipes desempatam? | **Sim.** Primeiro compara-se o valor; em empate, vale ♦ < ♥ < ♠ < ♣. Cartas soltas e duplas usam o naipe da carta mais alta; arranjos de 5, os valores primeiro e depois o naipe da carta mais alta | `rules.py` (`beats`) |
| 3 | O 2 pode entrar em sequência? | **Sim**, como carta mais alta (ex.: J-Q-K-A-2). A menor sequência é 3-4-5-6-7, tal assunto é controverso e demanda explicação ou possibilidade de seleção prévia ao início| `rules.py` (flag `allow_two_in_straight`) |
| 4 | Como desempata full house / flush? | Full house: pelo valor do trio, depois do par e, em empate, pelo naipe da carta mais alta. Flush: pelas cartas em ordem decrescente de valor e, em empate, pelo naipe do flush | `rules.py` (`classify`) |
| 5 | Quando a partida acaba? | Quando alguém esvazia a mão, **vence na hora**. Não continua pra decidir 2º e 3º lugar, deve-se implementar sistema de pontuação com valor de 30 pontos, a ser apresentado futuramente | `game.py` (`play`) |
| 6 | Existe pontuação/placar? | **Não** ainda. O fim de jogo mostra só quem bateu e quantas cartas sobraram pra cada um, vide retificação proposta acima| `server.py` / `web/app.js` |
| 7 | Empate de quem começa? | atualmente impossível: só existe um 3♦, deve-se implementar sistema de desempate por naipe | `game.py` (`deal`) |

### Termos que o app usa (ajustar se o jargão da mesa for outro)

- **Mesada limpa**: rodada encerrada porque todos passaram.
- **Bateu / PELUDINHOS!**: alguém esvaziou a mão e venceu.
- **Caiu, CPU segura as pontas**: jogador desconectou e o computador joga a mão até ele voltar.

## 3. Ata de validação com o Jaspion e turma da China

Preenche aqui conforme o Jaspion for confirmando/corrigindo (ou abre uma issue):

- [ ] #7 e #10 sem quadra: arranjos de 5 são sequência, flush, full house e straight flush (Jaspion, 17/12/2026)
- [X] #1 ordem dos valores (2 é a mais alta?)
- [X] #2 primeira jogada contém três de ouros
- [X] #3 pode passar tendo jogo
- [ ] #4 quem passou sai da rodada
- [X] #6 naipes desempatam depois do valor: ♦ < ♥ < ♠ < ♣ (29/12/2026)
- [ ] #8 arranjos de 5: hierarquia de pôquer entre tipos
- [X] #9 o 2 entra em sequência
- [ ] #12 fim de jogo e pontuação
- [ ] #14 Ronaldo tem poder?
- [ ] existe algum valor originário do truco? (p.ex.: 7 de ouros ou zap têm valor especial?)
- [Pendente] Jargões e nomes de jogadas (o que mais a mesa fala?)
- [Pendente] Regras que faltaram (algo sobre "bomba", "mambaia", contagem de cartas, revanche?)

_Última atualização: 29/12/2026 - naipes desempatarão depois do valor
