# Yatzee em Rede Circular

Este é um jogo de Yatzee para 4 jogadores em uma rede circular. Cada jogador é um nó na rede e se comunica com o próximo jogador usando UDP.

## Como Jogar

Para jogar, você precisa abrir 4 terminais e executar o script `player.py` em cada um deles, com IDs de 1 a 4.

**Terminal 1:**
```bash
python3 player.py 1
```

**Terminal 2:**
```bash
python3 player.py 2
```

**Terminal 3:**
```bash
python3 player.py 3
```

**Terminal 4:**
```bash
python3 player.py 4
```

O jogador 1 iniciará o jogo. O jogo continuará até que um jogador perca todas as suas fichas.
