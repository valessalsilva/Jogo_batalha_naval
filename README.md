# Batalha Naval - Jogo em C

Este é um projeto do clássico jogo **Batalha Naval** desenvolvido em linguagem C, usando matrizes para representar os tabuleiros e posicionamento dos navios.

## Descrição do jogo

O jogo simula a tradicional batalha naval, onde dois jogadores posicionam suas frotas em tabuleiros 10x10 e se alternam para atacar as coordenadas do adversário. O objetivo é afundar todos os navios inimigos antes que o seu seja destruído.

## Funcionalidades

- Tabuleiros 10x10 representados por matrizes.
- Posicionamento fixo de navios (planejado para expansão com posicionamento aleatório).
- Turnos alternados entre dois jogadores.
- Validação de entradas para garantir coordenadas válidas.
- Exibição dos tabuleiros com ocultação dos navios adversários.
- Checagem automática do fim de jogo.

## Como compilar e executar

Para compilar o projeto, use o compilador `gcc`:

```bash
gcc main.c tabuleiro.c navios.c jogador.c utils.c -o batalha-naval.exe
