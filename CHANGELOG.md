# Histórico

## 2.2.0 — 2026-11-30

- “Produzir e conferir” 2.1.0 aceita um pedido direto, um rascunho ou uma SPEC. Reúne em uma única instrução o ciclo do TLC de produzir por partes, conferir pelo pedido e corrigir falhas. Inclui um primeiro pedido que funciona em conversa nova.

## 2.1.1 — 2026-11-30

- Conselho de IA para decisões de negócio 0.2.0. A pessoa pode descrever uma escolha em texto livre e receber a recomendação, os riscos e o que conferir antes de agir. Inclui um exemplo de escolha entre fornecedores com teto de gasto e prazo de abertura da loja.
- O identificador de instalação e os critérios de conclusão das análises e revisões continuam compatíveis com a edição anterior.

## 2.1.0 — 2026-11-17

- Adiciona Conselho de IAs Nativo 0.1.0 em português: três análises independentes, três revisões novas e síntese com divergências.
- Usa subagentes do cliente atual, sem APIs externas de modelo nem implementação automática; exige pedido explícito.
- Publica como em avaliação, com evidência sintética e limites de instalação e execução por cliente.
- Inclui a skill no catálogo, instalador, plugin Claude e downloads com integridade; preserva as versões 2.0.0 das três skills existentes.
- Cria a tag versionada da edição somente após a matriz de qualidade na main; o site aguarda a tag antes de publicar.

## 2.0.0 — 2026-11-16

- Reescreve as três skills para trabalhos técnicos e não técnicos, com entrada em linguagem comum e uso direto no chat.
- Mantém os nomes de invocação e a atribuição da executar-spec; remove perfis e convenções específicos de projeto.
- Reduz modelos e torna Git, código e verificações avançadas condicionais ao trabalho.
- Acrescenta exemplos de guia de boas-vindas e troca de livros, com pendências e limites de autorização explícitos.
- Atualiza metadados, catálogo, instalação, integridade e downloads; estado de curadoria permanece em avaliação.
- A evidência antiga pertence às skills 1.x; esta edição não reivindica teste com usuários nem execução em todos os clientes.

## 0.1.0 — 2026-11-12

- Primeira edição pública de IA em Prática: três skills próprias e exemplo reproduzível PRD → SPEC → implementação.
- Catálogo pesquisável, filtros e guias estáticos no GitHub Pages.
- Instalador para Codex/Claude Code local, simulação, integridade e proteção de conflitos; cópia exclusiva por arquivo compatível com Node recente.
- Distribuição em ZIP com SHA-256 e marketplace nativo Claude com um pacote das três skills.
- Evidência com primeira reprovação e correção confirmada; executar-spec 1.0.1.
- Esquema de curadoria e contribuição preparado para MCPs/plugins futuros; nenhum terceiro publicado nesta edição.

O uso em turma ainda não foi observado. Compatibilidade funcional e limites estão por recurso.
