# Jogo da Memória com cadastro

Jogo da memória para ações em eventos, feito como desafio técnico. O participante se cadastra, joga contra o tempo e vê o resultado no final.

**No ar:** https://memory-game-mailing.vercel.app

## Regras

- O tabuleiro só libera depois do cadastro (nome, e-mail, celular e cargo).
- A partida tem 1 minuto, com 9 pares de cartas.
- Quem termina antes do tempo vê a mensagem de vitória. Quem não termina é avisado de que ainda pode retirar o brinde no estande.

## Como foi feito

- **Embaralhamento:** algoritmo Fisher-Yates, que dá a mesma chance para todas as ordens. O `sort(() => Math.random() - 0.5)` não garante isso.
- **Cliques durante a comparação:** o tabuleiro fica bloqueado enquanto o par virado é comparado, para não abrir uma terceira carta.
- **Cronômetro:** o `setInterval` é limpo no retorno do `useEffect`, então não sobra timer rodando ao trocar de tela.
- **Telas:** cadastro, jogo e resultado são controlados por estado no `App.jsx`, sem biblioteca de rotas.

## Stack

React, Tailwind CSS e Vite.

## Rodando localmente

```bash
git clone https://github.com/gabriellyleitedev/memory-game-mailing
cd memory-game-mailing
npm install
npm run dev
```
