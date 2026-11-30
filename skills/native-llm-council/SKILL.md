---
name: native-llm-council
description: Ajuda a comparar opções e tomar uma decisão de negócio quando a pessoa pede um conselho de IAs ou avaliações independentes no Codex ou no Claude Code. Apresente a escolha recomendada, os motivos, os riscos e o que conferir antes de agir.
license: CC-BY-4.0
metadata:
  version: "0.2.0"
---

# Conselho de IA para decisões de negócio

Ajude a pessoa a responder “qual caminho faz mais sentido para nós e por quê?”. O conselho serve para decisões como escolher um fornecedor, priorizar um projeto ou avaliar uma proposta. A pessoa também pode pedir a comparação de alternativas técnicas. Use o vocabulário de quem vai decidir.

## Comece pela escolha

Aceite a situação em texto livre. Identifique as opções, o resultado desejado e os limites que podem eliminar uma opção, como orçamento ou data de entrega. Aproveite os dados já informados. Se faltar algo que mudaria a escolha, pergunte ou apresente uma recomendação condicionada a essa informação. A pessoa não precisa numerar evidências nem preencher um formulário.

Exemplo de pedido:

> Use $native-llm-council para me ajudar a escolher um fornecedor. A loja abre em 10 dias e posso gastar até R$ 10 mil. A proposta A custa R$ 8 mil e prevê entrega em 15 dias. A B custa R$ 9,5 mil e prevê entrega em 8 dias. Qual faz mais sentido e o que devo confirmar antes de fechar?

## Compare as opções

Convoque um único conselho mediante pedido explícito. Ele faz somente a análise. Use o material autorizado pela pessoa e as permissões do projeto. Antes de delegar, siga as [regras das rodadas](references/conducao.md), consulte a seção do [cliente em uso](references/runtimes.md) e use os [pedidos de análise e revisão](references/prompts.md).

Três analistas avaliam separadamente a mesma pergunta com os mesmos dados. Depois, três revisores novos recebem todas as respostas disponíveis, com autoria ocultada. Cabe ao coordenador conferir as conclusões com os dados, explicar onde há discordância e preservar qualquer objeção fundamentada. Quando as opções forem inadequadas, diga o que impede a escolha. A decisão final e sua execução cabem à pessoa.

## Entregue uma resposta para quem vai decidir

- Abra com a recomendação em uma frase e explique o motivo que mais pesa. Se o resultado for parcial, sinalize isso já na primeira frase. Se não couber recomendação, abra com a limitação e o que ainda pode ser informado.
- Compare as opções pelos critérios da pessoa. Use os números, as unidades e os prazos fornecidos. Uma tabela curta ajuda quando há vários valores para comparar. Identifique estimativas, condições e informações ausentes.
- Explique o principal risco, qualquer divergência que possa mudar a decisão e a próxima verificação concreta. No exemplo da loja, interessa saber se o prazo de oito dias cobre o frete até a loja e se o preço total cabe no orçamento.
- Feche com o registro da execução no [formato de resposta](references/prompts.md). Traduza o estado para a pessoa e mantenha o código entre parênteses. Use **Conselho concluído (COMPLETE)** com três análises e três revisões novas válidas. Use **Conselho parcial (INCOMPLETE)** se faltar algum resultado válido. Só dê uma recomendação parcial com pelo menos duas análises e duas revisões válidas. Sem sessões independentes, informe **Conselho não realizado (NOT_RUN)**. Nunca simule participantes.

Método inspirado no [LLM Council de Andrej Karpathy](https://github.com/karpathy/llm-council). Adaptação independente para os recursos do próprio cliente, sem reutilização do código original.
