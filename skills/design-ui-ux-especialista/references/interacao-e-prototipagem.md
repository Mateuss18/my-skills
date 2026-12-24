# Interação, estados e prototipagem

## Descreva a mudança de estado

Para cada interação relevante, registre a condição inicial, o gatilho, a resposta percebida, o que persiste e como sair, voltar ou tentar novamente. Inclua o destino e o contexto que volta com a pessoa quando houver navegação. Cubra estados como carregamento, vazio, sucesso, erro, seleção, foco e indisponibilidade conforme o fluxo exigir. Escreva os rótulos e mensagens que aparecerão e verifique se a recuperação é possível no sistema.

Use a intenção para escolher quanto contexto preservar.

| Intenção | Possível solução | O que verificar |
| --- | --- | --- |
| Ir para outra tarefa ou destino | Navegação com destino identificável | A pessoa prevê o que abre e recupera a posição ao voltar quando o fluxo exige. |
| Consultar algo dentro da tarefa | Revelação no local, painel ou cartão ancorado | A relação com o gatilho fica clara e o conteúdo permanece disponível durante a leitura e a ação. |
| Interromper para decidir | Diálogo quando a decisão exigir atenção dedicada | O efeito está claro, o foco cai onde faz sentido e o fechamento devolve acesso à tarefa. |
| Ir a outra área da mesma página | Âncora com destino reconhecível | O título de destino fica visível e o cabeçalho continua legível durante a rolagem. |

Em um mapa, posicione os dados em relação à unidade selecionada e teste marcadores nas bordas. Para conteúdo acionável, permita chegar do gatilho até o link com ponteiro e teclado e ofereça abertura explícita por toque. Ao dispensar um painel ou diálogo, confira a restauração de foco e contexto. Em uma coleção horizontal, dê sinais de que há mais itens e verifique se a pessoa consegue navegar, pausar a leitura e retomar a rolagem principal.

## Dê finalidade e custo proporcionais ao movimento

- **Indicação antes da ação.** Foco ou passagem do ponteiro podem sinalizar disponibilidade. Defina também a confirmação depois que a pessoa aciona o controle.
- **Transição entre estados.** Mantenha visível a relação entre o que mudou e o elemento que originou a mudança. Teste saída, reentrada, acionamentos rápidos e alternância entre itens.
- **Entrada ou ênfase contínua.** Preserve acesso à informação e aos controles durante a animação. Verifique se a repetição invade o tempo de leitura ou dificulta comparação. Respeite a preferência por movimento reduzido e mantenha os sinais de estado.

Ajuste duração pela distância, pelo tempo de leitura e pela resposta percebida. Avalie a execução no ambiente de entrega. Compare com uma versão mais simples quando o movimento competir com legibilidade, carregamento ou fluidez em dispositivos relevantes.

## Represente o que depende de regras e dados

Registre qual dado determina o estado, em que momento a regra é aplicada, o que a pessoa vê e o que muda quando a condição deixa de valer. Para uma regra comercial em aberto, documente a pergunta e seus efeitos possíveis. Use regras confirmadas na implementação.

| Situação | Decisão e teste |
| --- | --- |
| Mostrar ou ocultar senha | Mude a apresentação, preserve o valor e confira a alternância depois de editar. |
| Corrigir um campo inválido | Defina quando validar, onde explicar e como retomar. Digite um valor incompleto, corrija e apague parte dele novamente. |
| Carrinho com subtotal e desconto | Verifique adicionar, remover e combinar itens. Confira os subtotais, o total e as quantidades independentes. |
| Cupom ou entrega com valor mínimo | Defina qual total conta e o comportamento abaixo, no limite e acima. Cruze o limite nos dois sentidos e confira desconto, elegibilidade e explicação. |
| Falha no envio | Mostre o resultado real, preserve o trabalho quando possível e avalie nova tentativa e cliques repetidos. |

Use protótipo estático para decisões de estrutura ou estados conhecidos. Quando a entrada, a ordem das ações ou um cálculo mudar o resultado, escolha um protótipo que permita exercitar essas variações ou entregue uma especificação com exemplos e resultados esperados.
