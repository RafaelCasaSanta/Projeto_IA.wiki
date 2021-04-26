## 2. Ilustre um subconjunto do espaço de estados de seu jogo. Para tal, siga o roteiro:

---
> Crie outra linguagem, agora para representar ações possíveis para o jogador. Explique em prosa o que representa cada ação, e indique as restrições para aplicação de cada uma.
#### Andar:
 - o agente pode se mover dentro do labirinto nas direções frente, trás, esquerda e direita;
 - quando, na direção de movimentação do agente há uma caixa, esta desencadeia a ação empurrar;

#### Empurrar:
  - o agente pode empurrar a caixa, desde que haja um quadrante sobressalente a frente da mesma;
  - quando há mais de uma caixa sequencialmente não é possível empurrar;

---

> Utilizando grafos, represente o espaço de estados de seu jogo a partir de um estado inicial, indique todas as ações válidas para este primeiro estado, e também para seus filho, mas se restrinja a no máximo 10 vértices para este grafo.

<img src="hhttps://github.com/RafaelCasaSanta/Projeto_IA/blob/main/Sokoban/wiki/img/grafo_01.jpeg " width="300">

---

> Repita a atividade, porém agora partindo de um estado objetivo qualquer, caminhando no sentido inverso das ações.

<img src="https://github.com/RafaelCasaSanta/Projeto_IA/blob/main/Sokoban/wiki/img/grafo_02.jpeg" width="300">
