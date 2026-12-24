# Revisão de interfaces

Use estes critérios ao conceber, revisar ou implementar uma tela. Percorra a tarefa principal e, para cada elemento, confira se ele ajuda a pessoa a entender, decidir, agir ou se recuperar de um erro. Quando houver conflito, siga as regras de design do projeto.

## Texto

- Mostre cada fato uma vez por tela. Use o vocabulário dos clientes e mantenha o mesmo termo por conceito em todas as superfícies. Preserve termos técnicos que façam parte da tarefa. Remova jargão interno desnecessário, slogans, títulos enfeitados, frases de contraste, rótulos decorativos acima de títulos, numeração decorativa com zeros à esquerda e texto corrido em caixa alta.
- Escreva ações específicas nos botões, como “Criar projeto”. Quando duas informações precisarem aparecer juntas, agrupe-as pelo layout em vez de uni-las com separadores como `·` ou `|`.
- Use um rótulo persistente por campo. Dispense subrótulos de rotina. Mostre junto ao campo a orientação indispensável, a mensagem de correção e o código de erro quando útil. Use tooltip acessível por foco e disponível por toque para explicações secundárias.

## Composição e consistência

- Remova contagens, datas, indicadores e controles de compartilhamento que não ajudem na tarefa. Oculte seções que não se aplicam. Se o estado vazio ajudar a descobrir a funcionalidade, descreva o que ela entrega. Inclua uma ação para adicionar dados quando a pessoa puder executá-la. Quando a descoberta de um recurso bloqueado ou uma oferta fizer parte da tela, mantenha o recurso visível e indique como obter acesso. Nesses casos, cor e repetição da chamada para ação podem ajudar a destacar a oferta.
- Use o mínimo de bordas, sem aninhá-las ou usar borda lateral colorida como enfeite. Reserve badges para exceções que mereçam atenção e cores para significados reconhecíveis. Estabeleça a hierarquia primeiro com tamanho e peso da fonte. Dispense brilhos, gradientes, pontos pulsantes e ícones decorativos. Quando um ícone tiver função, escolha um símbolo específico em vez de `IconSparkles`.
- Dê à tela um elemento dominante. Aproxime itens relacionados, aumente o espaço entre grupos e coloque o controle junto ao que ele altera. Mantenha um alinhamento por seção e dimensões consistentes entre controles do mesmo nível. Aplique o espaçamento interno compartilhado no contêiner pai.
- Use o contêiner compartilhado do projeto, quando houver, e aproveite a largura disponível antes de quebrar ou truncar texto. Formulários curtos e cartões isolados podem ter largura máxima. Confira a primeira tela em uma viewport típica de notebook de 14 polegadas e teste larguras estreitas. Mantenha o conteúdo principal visível cedo no fluxo.
- Reutilize componentes existentes e confira as telas equivalentes dentro do escopo. Prefira logotipos reconhecíveis, com nome acessível, para marcas, dependências e integrações. Use monoespaçada apenas para conteúdo literal de máquina, como código, comandos e IDs. Use a fonte de corpo nas opções de menus e seletores.
- Em gráficos de linhas, ligue os valores com segmentos retos, use marcadores quadrados e mantenha visíveis os pontos isolados.

## Comportamento

- Quando uma linha levar a um destino ou executar uma ação principal, faça da linha inteira um alvo com indicação visível antes do hover, sem interferir em controles independentes. Garanta acionamento por teclado.
- Apresente um resumo primeiro. Limite listas longas que não precisam aparecer inteiras de saída e ofereça “Mostrar mais”.
- Use um botão primário preenchido por tela quando houver ação principal. Para ações iniciadas em um diálogo, prefira etapas no mesmo diálogo ou uma tela dedicada a empilhar modais.
- Quando houver skeleton, use um único estado de carregamento que reserve o espaço do layout final. Evite exibir o estado vazio enquanto os dados estão chegando. Preserve a geometria no hover e na seleção, inclusive o peso da fonte.
- Na web, registre na URL as abas e os filtros que definem a visualização. Confira recarga, compartilhamento e navegação pelo histórico.

## Antes de apresentar

- Na pesquisa de produto, aproveite as ferramentas de design já conectadas quando forem úteis. Consulte fluxos comparáveis no Mobbin ou em fonte equivalente. Em redesenhos grandes sem estrutura já definida, se houver uma ferramenta de design disponível, prototipe cerca de três opções com estruturas distintas e aguarde a escolha antes de implementar.
- Revise sua própria tela a partir da tarefa principal. Faça uma segunda passada para tirar duplicações e elementos dispensáveis, preservando instruções de recuperação e informações necessárias à decisão.
- Ao remover UI do código, confira suas dependências e limpe a lógica, os estados e os estilos que ficaram sem uso.
