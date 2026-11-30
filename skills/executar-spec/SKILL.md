---
name: executar-spec
description: "Produz e confere uma entrega a partir de um pedido direto, rascunho, plano ou SPEC. Use para criar ou terminar um documento, uma planilha, materiais de um processo ou evento, ou uma mudança de software. Também serve para retomar uma entrega iniciada."
license: CC-BY-4.0
metadata:
  version: "2.1.0"
  based-on: "tlc-spec-driven 3.2.0 — Felipe Rodrigues (github.com/felipfr)"
---

# Produzir e conferir

Pegue o pedido como ponto de partida. Se a pessoa já descreveu o que precisa, produza na mesma conversa. Só faça planejamento separado quando a pessoa pedir ou quando uma decisão de escopo realmente impedir a execução. A skill funciona por si só.

## Defina o que conta como pronto

Identifique o que a pessoa quer receber, em qual formato e o que ela precisa conseguir fazer com a entrega. Use os dados já fornecidos. Uma frase pode bastar. Se houver uma SPEC, use os critérios dela. Ao retomar, examine o material existente e preserve o trabalho que já atende ao pedido.

Para uma entrega simples, vá direto ao resultado. Se houver várias partes, ordene apenas as que dependem umas das outras. Por exemplo, em um relatório de vendas, confira os totais antes de escrever a conclusão. Explicite escolhas que possam mudar o resultado. Resolva detalhes reversíveis e prossiga. Se faltar um dado decisivo, pergunte por ele e adiante as partes independentes.

## Produza e confira cada parte

1. Escolha a próxima parte que já pode produzir. Defina um resultado observável a partir do pedido.
2. Crie ou edite a entrega com os meios disponíveis. Se a pessoa pediu um arquivo e você pode gerá-lo, salve-o no formato solicitado. Se pediu um texto para usar na conversa, entregue o texto ali.
3. Confira o resultado que a pessoa vai usar. Para um documento, reabra o arquivo e compare o conteúdo com os dados fornecidos. Para uma planilha, confira unidades, fórmulas e totais com um cálculo separado. Para um material visual, examine a versão renderizada quando possível. Para software, exercite o comportamento esperado e casos de limite pela entrada normal, usando os testes e comandos do projeto.
4. Se uma checagem falhar, corrija a causa e rode-a de novo, mantendo o resultado esperado. Se a falha persistir, registre o impedimento e avance nas partes independentes. Avance até completar todas as partes que o pedido permite.

Use o processo já adotado pelo projeto quando ele existir. Ferramentas específicas só são necessárias quando a própria entrega depende delas. Se houver uma exigência de revisão independente, siga-a e identifique quem conferiu. Para uma tarefa comum, confira você mesmo. Um plano, um script gerador ou instruções de montagem só constituem o produto final quando a pessoa pediu esse formato.

## Entregue algo que a pessoa possa usar

Comece pelo arquivo, texto ou mudança concluída. Informe brevemente o que conferiu e qual foi o resultado. Compare o conjunto final com o pedido original, inclusive formato e partes solicitadas.

Identifique exatamente o que ainda faltar. Um contato desconhecido pode ficar sinalizado em um rascunho. Esse mesmo contato pode impedir que um guia esteja pronto para distribuição. Se uma ferramenta falhar, tente uma alternativa compatível com o formato pedido. Se só conseguir outro formato ou uma parte do trabalho, entregue o que for útil e indique a diferença. Para enviar um convite, contratar ou publicar, use a autorização já concedida. Se ela cobrir apenas a preparação do material, entregue-o para revisão e peça autorização antes da ação externa.

Se o trabalho for interrompido, registre no chat ou no local já adotado o que foi conferido, o que está em aberto e por onde retomar.

**Exemplo de pedido direto**

> Use $executar-spec para criar um arquivo CSV com as colunas Item, Quantidade e Total. Vendi 3 cadernos a R$ 12 cada e 2 canetas a R$ 5 cada. Inclua uma linha com o total geral.

Nesse caso, entregue o CSV. Confira nele os valores de R$ 36 e R$ 10 e o total geral de R$ 46.

Adaptação de *Tech Lead’s Club — Spec-Driven Development* 3.2.0, de [Felipe Rodrigues](https://github.com/felipfr), sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Esta edição aplica o ciclo de definir o resultado, executar por partes e verificar cada entrega a trabalhos técnicos e de negócio.
