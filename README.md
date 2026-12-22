# SpaceInavders

Jogo no estilo Space Invaders feito em Python com Pygame para a disciplina ATR (Automação em Tempo Real) da UFMG, em 2019. O foco do trabalho é programação concorrente: tela, jogador, alienígenas, obstáculos e comunicação rodam em threads separadas, e o jogo envia eventos (início, placar, dano, término) por UDP a um servidor local.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/invaders-dark.svg">
  <img src="docs/images/invaders-light.svg" width="560" alt="Duas fileiras de alienígenas, três barreiras e a nave do jogador">
</picture>

Ilustração dos elementos do jogo. Não é uma captura de tela.

**Status:** projeto acadêmico concluído, mantido como arquivo. O relatório do trabalho está em `Relatório Space Invaders ATR.pdf`, e as instruções originais estão em [`readme.txt`](readme.txt).

## Estrutura

- `gamestart.py` — ponto de entrada: cria a janela (300×500) e inicia as threads.
- `supdate.py`, `player.py`, `alien.py`, `obstacles.py` — threads de tela, nave do jogador, alienígenas (o número de threads de alienígenas cresce com o nível) e obstáculos.
- `udp.py` — thread que envia os eventos do jogo para `127.0.0.1:5000`.
- `servidor_udp.py` — servidor UDP que recebe e imprime esses eventos.
- `images/` — sprites.

## Como executar

Requer Python 3 (desenvolvido com 3.8) e Pygame:

```bash
python3 -m pip install -U pygame
python3 servidor_udp.py   # em um terminal
python3 gamestart.py      # em outro terminal
```

Controles: setas ← → movem a nave e Espaço atira. O jogo começa com 3 fichas no nível 1 e termina quando as fichas acabam ou no nível 20.

Limitação conhecida: os argumentos opcionais `python3 gamestart.py <fichas> <level>` descritos em `readme.txt` não são convertidos para número no código atual, então passar argumentos encerra o jogo com erro; rode sem argumentos.
