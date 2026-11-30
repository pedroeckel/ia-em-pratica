# Conselho de IA para decisões de negócio 0.2.0

Registro de 30/11/2026. Situação editorial **em avaliação**.

O exemplo desta revisão usa propostas fictícias. Com uma abertura em dez dias, A prevê entrega cinco dias após a abertura. B prevê entrega dois dias antes, com R$ 500 de folga no orçamento informado. A data efetiva de chegada e os custos de frete podem mudar a recomendação. Esses valores permitem conferir se a orientação leva em conta os dois critérios da compra.

Os testes de distribuição em `tests/native-council.test.mjs` conferem o conteúdo instalado nos destinos temporários de Codex e Claude Code, a reinstalação, o ZIP, a licença e a integridade. Os resultados de CI ficam associados ao commit desta edição. O manifesto do pacote está em [catalog/integrity.json](../catalog/integrity.json).

O [exercício anterior](native-llm-council-0.1.0.md) documenta o protocolo original com seis participantes. Ainda faltam um conselho completo com esta revisão nos dois clientes e observação de uso por pessoas que tomam decisões de negócio.

Na revisão independente desta edição, o verificador conferiu o exemplo da loja, os critérios para um conselho parcial e a busca pelo nome anterior e por termos como “fornecedores”. Os três testes específicos de distribuição passaram. Na validação local, passaram os 31 testes Node do catálogo e os 26 testes Python do exercício de regressão.
