Continuar o projeto pyBoardGame

* Projeto em duplas.
* Obrigatório uso de GitHub, GitLab, Bitbucket ou similares.

Etapas de execução:



* Prefira utilizar seu código desenvolvido no Proj1 como ponto de partida.


1. Elabore uma ou mais heurísticas, regras de avaliação da qualidade de um estado, o quão distante ele deve estar do objetivo, sem que para isso seja necessário navegar pelo espaço de estados. Pesquise, para ter como exemplo, as heurísticas para o quebra-cabeças de 8 peças e o jogo das 8 rainhas.

2. Implemente a função heurística de avaliação em seu jogo. Ela deve retornar um valor numérico centrado em 0, onde `fa(s) = 0`, sendo `isObjetivo(s) = true`.

3. Utilizando a função de avaliação, implemente mais dois agentes, um utilizando a buscas gulosa com retrocesso e o outro a busca A*. Para ambas, a borda do algoritmo de busca deve ser uma _fila de prioridades_, portanto pesquise sobre a biblioteca `heapq` para você não precisar reinventar a roda neste caso.

4. Após terminar, crie uma tag no projeto chamada "entrega-proj2" e copie o link aqui no local de entrega. Entregue também um vídeo com até 2 minutos apresentando o que foi desenvolvido.