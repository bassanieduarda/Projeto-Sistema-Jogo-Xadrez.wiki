A análise é uma etapa crucial no desenvolvimento do "Sistema Jogo de Xadrez". Durante essa fase, o escopo e os requisitos do projeto são claramente definidos para garantir que todas as necessidades sejam atendidas. Aqui estão alguns dos principais artefatos e resultados que podem ser derivados durante a análise:

## Lista de Requisitos

**Requisitos Funcionais:**

1. **Registrar Jogadores:** O sistema deve permitir que os jogadores se cadastrem com seus nomes.
2. **Iniciar Jogo:** Os jogadores podem iniciar um novo jogo de xadrez.
3. **Movimentar Peças:** Os jogadores podem mover as peças de acordo com as regras do xadrez.
4. **Capturar Peças:** O sistema deve permitir que as peças sejam capturadas de acordo com as regras do xadrez.
5. **Fim de Jogo:** O sistema deve detectar quando o jogo termina (xeque-mate, empate etc.) e declarar o vencedor.
6. **Salvar Jogo:** Os jogos em andamento devem ser salvos e retomados posteriormente.

**Requisitos Não Funcionais:**

1. **Usabilidade:** A interface do usuário deve ser intuitiva e fácil de usar.
2. **Desempenho:** O sistema deve responder rapidamente às ações dos jogadores.
3. **Segurança:** Os dados dos jogadores devem ser armazenados com segurança.
4. **Portabilidade:** O sistema deve ser acessível em diferentes dispositivos.
5. **Manutenção:** O código deve ser bem documentado para facilitar futuras atualizações.

**Regras de Negócio:**

1. **Regra de Movimento:** As peças devem se mover de acordo com as regras do xadrez (ex: peões se movem para frente, torres se movem em linha reta).
2. **Xeque e Xeque-Mate:** O sistema deve verificar se um jogador está em xeque ou xeque-mate.
3. **Empate:** O sistema deve reconhecer situações de empate, como empate por afogamento ou acordo mútuo.
4. **Promoção de Peão:** Se um peão alcançar a última fila do tabuleiro, ele deve ser promovido a outra peça (rainha, torre, bispo ou cavalo).


## Diagrama de Casos de Uso
####  Crie um diagrama de casos de uso que represente as interações entre os atores (jogadores) e o sistema de jogo de xadrez. Identifique os casos de uso principais, como "Fazer um movimento", "Verificar xeque-mate" e outros cenários de interação.

## Protótipo de Tela
#### Desenhe protótipos de tela que representem a interface do seu sistema. Você pode usar ferramentas como Adobe XD, Figma ou até mesmo papel e lápis para criar protótipos de tela que mostrem como os jogadores irão interagir com o jogo.

## Diagrama de Classes
#### Crie um diagrama de classes que modele a estrutura do seu sistema. Isso inclui representar as classes principais, como Peça, Tabuleiro, Jogador, etc., e os relacionamentos entre elas.

## Diagrama de Atividades
#### Use um diagrama de atividades para modelar o fluxo de atividades dentro do seu sistema de jogo de xadrez. Isso pode incluir o fluxo de um turno de jogo, a lógica de movimento das peças e a verificação de condições de vitória ou empate.

## Diagrama de Sequência
#### Crie diagramas de sequência para ilustrar a interação entre objetos ou classes em cenários específicos do jogo, como o processo de um jogador fazer um movimento.

## Diagrama de Comunicação (anteriormente conhecido como Diagrama de Colaboração)
#### O Diagrama de Comunicação é usado para mostrar como objetos interagem uns com os outros em um contexto específico. Você pode usá-lo para representar a colaboração entre as classes e objetos durante um turno de jogo, por exemplo.

## Diagrama de Estados
#### Modelar o comportamento das peças de xadrez como máquinas de estados pode ser útil. Crie diagramas de estados para as peças individuais (rei, rainha, cavalo, etc.) para mostrar como elas mudam de estado com base nas ações dos jogadores.

## Diagrama de Componentes
#### Este diagrama pode ser usado para representar os componentes físicos e lógicos do seu sistema, como a interface do usuário, o mecanismo de jogo e qualquer integração externa que você possa ter.
