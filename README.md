# English 4 Tech — Keyblade Console

Jogo de cartas para estudar **inglês do dia a dia em tecnologia**. Você enfrenta 5 fases
de "Heartless" respondendo desafios de vocabulário e frases, sempre escolhendo entre
quatro cartas — com pronúncia em áudio disponível a qualquer momento.

Interface em português, conteúdo em inglês. Visual inspirado em consoles portáteis.

**▶️ Jogar agora:** https://digitalinnovationone.github.io/english-card-game/

---

## O que é

Um único arquivo `index.html` — HTML, CSS e JavaScript puros, sem dependências, sem build,
sem servidor. Abrir o arquivo no navegador já é suficiente para jogar.

- **53 palavras** do vocabulário real de trabalho em tech, organizadas em categorias
  (Planning, Meetings, Development, Data, Security, Support, Infrastructure, Product,
  Agile, Business, Quality, Communication, HR, Daily Work).
- Cada palavra vem com tradução, frase de exemplo em inglês e a mesma frase em português.
- **Pronúncia** gerada pela Web Speech API do navegador (voz `en-US`, em velocidade reduzida).
- **Recorde salvo** no `localStorage` do navegador.

## Como jogar

Clique em **Iniciar aventura**. A cada rodada aparece um desafio e **quatro cartas** —
escolha a correta antes do tempo acabar.

### Os três tipos de desafio

| Desafio | O que aparece | O que você escolhe |
| --- | --- | --- |
| **Word Match** | Uma palavra em português | A palavra equivalente em inglês |
| **Phrase Fill** | Uma frase em inglês com lacuna (`_____`) | A palavra que completa a frase |
| **Sentence Meaning** | Uma frase completa em inglês | A tradução correta em português |

O tipo é sorteado a cada rodada (Word Match aparece um pouco mais).

### Hearts e tempo

- Você começa com **3 hearts** (♥).
- **Errar** a carta ou **deixar o tempo acabar** custa 1 heart. Sem hearts, o jogo termina.
- O timer começa em **18 segundos** e fica mais curto conforme você avança: −1s a cada
  5 respostas, até o mínimo de 9 segundos.
- Ao errar ou estourar o tempo, a carta correta é revelada antes da próxima rodada.

### As 5 fases

Cada fase é um inimigo com barra de vida. Acertos causam dano; zerar a vida libera a fase seguinte.

| Fase | Mundo | Inimigo | Vida |
| --- | --- | --- | --- |
| 1 | World 1 · Tech Town | Shadow Memo | 60 |
| 2 | World 1 · Tech Town | Meeting Wisp | 75 |
| 3 | World 2 · Code District | Branch Phantom | 90 |
| 4 | World 3 · Data Bastion | Query Eater | 110 |
| 5 | World 4 · Production Core | Critical Heartless | 140 |

Ao completar uma fase você ganha **+400 pontos, +1 dica e recupera 1 heart**.
Vencer as 5 fases é a vitória: *Vocabulary Master!*

### Itens de apoio

- **Dica** (botão ou tecla `H`) — remove duas cartas erradas. Você começa com 2 e ganha
  mais uma por fase concluída.
- **Escudo** (botão ou tecla `S`) — o próximo erro não tira heart. Você tem 1 por partida.
- **Ouvir** (botão ou tecla `P`) — toca a pronúncia da palavra da rodada atual. O botão
  fica sempre visível, inclusive depois de responder.

### Combo, pontos e nível

- Acertos consecutivos aumentam o **combo**, que amplia o dano no inimigo e a pontuação.
  Errar ou estourar o tempo zera o combo.
- Pontuação por acerto: **80 + (combo × 10) + (segundos restantes × 3)** — responder rápido
  vale mais.
- Cada acerto rende XP. A cada **100 XP** você sobe de nível e ganha **+250 pontos**.

### Codex

Toda palavra que aparece na partida entra no **Codex**, no painel lateral, com a frase de
exemplo em inglês e português. Acertos marcam a palavra com `✓`; palavras que você errou
ficam com `◌` para revisar. **Clique em qualquer item do Codex para ouvir a pronúncia.**

## Atalhos de teclado

| Tecla | Ação |
| --- | --- |
| `1` `2` `3` `4` | Escolher a carta correspondente |
| `H` | Usar dica |
| `S` | Ativar escudo |
| `P` | Ouvir a pronúncia |

## Rodando localmente

Não há instalação. Clone e abra:

```bash
git clone https://github.com/digitalinnovationone/english-card-game.git
cd english-card-game
start index.html          # Windows  (macOS: open index.html)
```

Se preferir servir por HTTP:

```bash
python -m http.server 8000
# depois acesse http://localhost:8000
```

## Compatibilidade

Funciona em qualquer navegador moderno. A pronúncia depende da **Web Speech API** — se o
navegador não oferecer suporte ou não tiver voz em inglês instalada, o jogo continua
funcionando normalmente, apenas sem áudio.

O layout foi desenhado para telas largas (desktop/notebook).
