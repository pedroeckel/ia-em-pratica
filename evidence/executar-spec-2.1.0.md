# Produzir e conferir 2.1.0

Em 30/11/2026, dois agentes receberam separadamente a instrução da skill e um pedido fictício. Cada um trabalhou em um diretório temporário, sem as demais skills do catálogo, sem PRD, sem repositório Git e sem acesso a serviços externos. Os arquivos produzidos foram reabertos e conferidos a partir dos pedidos.

| Pedido | Resultado conferido |
| --- | --- |
| Gerar um CSV por canal de venda e informar a receita após devoluções, com a devolução de um canal ainda desconhecida. | O CSV continha as três linhas e o total de nove pedidos. O bruto somou R$ 280. Os canais com dados completos tiveram R$ 90 e R$ 100 líquidos. As células de líquido da Feira e do total ficaram vazias, com a pendência identificada. |
| Retomar um módulo de atendimento e seu guia. Preservar a mensagem dos pedidos normais, acrescentar a dos urgentes e rejeitar tipos desconhecidos. | A função devolveu as duas mensagens esperadas e lançou `ValueError` para um tipo desconhecido. O guia preservou os dois dias úteis da regra anterior e acrescentou as quatro horas da nova. |

O primeiro exercício partiu de uma pasta vazia. O segundo começou com uma função que respondia com o prazo normal para qualquer entrada e um guia que só descrevia esse prazo. A conferência exercitou diretamente a função após a alteração.

Uma revisão independente reabriu o CSV e exercitou as três entradas do módulo. Após os exercícios, foram explicitados os procedimentos de falha persistente, autorização para um novo compromisso externo e pausa. Esses trechos finais foram conferidos por leitura. O ZIP final foi comparado com o manifesto e instalado sozinho em diretórios temporários para os dois clientes.

A evidência cobre essas entregas e o uso da instrução isolada. A descoberta e a invocação pelos clientes Codex e Claude Code instalados, assim como o uso por pessoas do público-alvo, seguem em avaliação. Os [exercícios da edição anterior](fluxo-generico-2.0.0.md) estão registrados separadamente.
