# Instalar e usar

> Esta página instala a edição v2.2.0. Ela mantém o estado “em avaliação”: os exercícios de agente não substituem testes com usuários. Preserve suas edições antes de atualizar uma skill 1.x; o instalador recusa sobrescrever conteúdo diferente.

## Qual cliente você usa?

| Cliente | Skill pessoal | Skill no projeto | Invocação |
| --- | --- | --- | --- |
| Codex local | `~/.agents/skills/nome/` | `<projeto>/.agents/skills/nome/` | `$nome` ou seleção de skills |
| Claude Code local | `~/.claude/skills/nome/` | `<projeto>/.claude/skills/nome/` | `/nome` |
| Claude Code via plugin | Gerenciado pelo marketplace Claude | Conforme escopo do cliente | `/produto-para-codigo:nome` |

Esses destinos são locais; não significam instalação em ChatGPT na nuvem ou em outro cliente. Plugins de plataformas diferentes não usam automaticamente o mesmo manifesto. [Skills no Codex](https://developers.openai.com/codex/skills/) · [Skills no Claude Code](https://code.claude.com/docs/en/skills) · [Marketplace Claude](https://code.claude.com/docs/en/plugin-marketplaces).

## Instalador local

Requisitos: Git e Node.js 22 ou superior. Baixe a versão da aula e entre na pasta:

```sh
git clone --branch v2.2.0 https://github.com/pedroeckel/ia-em-pratica.git
cd ia-em-pratica
node scripts/install.mjs --skill all --agent codex --scope user --dry-run
node scripts/install.mjs --skill all --agent codex --scope user
```

Não é necessário executar `npm install` para usar esse instalador. Suas operações usam apenas o Node. Ele não instala MCPs, não pede tokens, não modifica configurações de clientes e não executa scripts das skills.

Para Claude Code, troque `--agent codex` por `--agent claude-code`. Para instalar uma única skill, substitua `all` por `criar-prd`, `criar-spec`, `executar-spec` ou `native-llm-council`.

Para limitar ao projeto, execute da pasta do catálogo e indique um diretório já existente:

```sh
node scripts/install.mjs --skill criar-prd --agent codex --scope project --project /caminho/do/projeto --dry-run
node scripts/install.mjs --skill criar-prd --agent codex --scope project --project /caminho/do/projeto
```

No PowerShell, use por exemplo `--project "C:\Projetos\meu-projeto"`. No macOS, aliases do diretório temporário são resolvidos para a pasta real; um link simbólico dentro da árvore de destino continua sendo recusado.

## Instalação manual, sem Node

1. No [catálogo](https://pedroeckel.github.io/ia-em-pratica/), abra a skill e baixe seu ZIP.
2. Extraia o arquivo. Você terá uma pasta como `criar-prd`, contendo `SKILL.md`, referências e licença.
3. Copie **essa pasta inteira** para o destino do cliente na tabela acima. Não coloque duas pastas de mesmo nome aninhadas.
4. Preserve uma versão anterior antes de substituir; o processo manual não possui a proteção de conflito do instalador.
5. Confira o resultado na lista de skills do cliente. Se não aparecer, confira o caminho e reinicie/recarregue as skills conforme o cliente.

No Windows, `~` significa sua pasta de usuário, normalmente acessível por `%USERPROFILE%` no Explorer. No Codex, a estrutura de projeto é `.agents/skills`, não a pasta deste catálogo chamada `skills`.

## Conferir um download

Os arquivos distribuídos têm `SHA256SUMS` no mesmo local. Para conferir um ZIP:

```sh
shasum -a 256 criar-prd.zip
```

No PowerShell: `Get-FileHash .\criar-prd.zip -Algorithm SHA256`. Compare com o hash publicado junto do arquivo. O hash verifica correspondência de bytes; não é uma avaliação de qualidade do recurso.

## Atualizar, remover e resolver conflitos

- Reinstalar a edição idêntica não altera os arquivos.
- Uma pasta diferente já existente é um conflito explícito; nenhuma edição do aluno é sobrescrita. Preserve/renomeie essa pasta antes de instalar a nova versão.
- Para remover, exclua somente a pasta da skill instalada, depois de preservar mudanças suas. No plugin Claude, use o gerenciamento de plugins do cliente.
- Se uma skill aparecer duplicada, confira instalações em diferentes escopos e diretórios legados. O instalador não apaga cópias que não criou.
- Use `--dry-run` para ver o destino. Links simbólicos em `.agents`, `.claude` ou no destino da skill são recusados para evitar escrever em outro local sem perceber.

## Primeiro pedido

Para produzir diretamente, instale apenas `executar-spec` e use o [exemplo de pedido de CSV](../skills/executar-spec/SKILL.md). Você também pode percorrer as três etapas para desenvolver uma ideia.

No Codex: `Use $criar-prd para organizar a criação de um guia de boas-vindas para novos funcionários da minha loja.`
No Claude Code com pasta individual: `/criar-prd Ajude a organizar a criação de um guia de boas-vindas para novos funcionários da minha loja.`
No Claude Code com o plugin: `/produto-para-codigo:criar-prd Ajude a organizar a criação de um guia de boas-vindas para novos funcionários da minha loja.`

Continue no próprio chat para detalhar o plano e produzir o material: no Codex, use `$criar-spec` e `$executar-spec`; no Claude Code com pastas individuais, `/criar-spec` e `/executar-spec`; via plugin, `/produto-para-codigo:criar-spec` e `/produto-para-codigo:executar-spec`. Não é necessário saber programar ou informar caminhos de arquivos. Veja os [exemplos não técnicos](../examples/fluxo-generico/README.md). O [exercício de software](../examples/fluxo-completo/relatorio.md) é uma referência histórica das versões 1.x, não um pré-requisito. As regras do seu repositório e as permissões reais do cliente continuam valendo.

## Conselho de IA para decisões de negócio (opcional)

Instale apenas esta skill com `node scripts/install.mjs --skill native-llm-council --agent codex --scope user --dry-run` e repita sem `--dry-run` após conferir o destino. Para Claude Code individual, use `--agent claude-code`.

Acione com `$native-llm-council` no Codex, `/native-llm-council` no Claude Code individual ou `/produto-para-codigo:native-llm-council` no plugin. É necessário ter subagentes nativos isolados disponíveis. A instalação por pasta/ZIP não habilita essa capacidade nem concede permissões.

São três análises e três revisões novas, em duas rodadas. A síntese explicita divergências e evidências ausentes. Sem a capacidade necessária, a skill retorna `NOT_RUN`; participantes ausentes produzem `INCOMPLETE`. Ela não chama APIs externas de modelos, não implementa a recomendação e não altera configurações do cliente. A compatibilidade funcional no Claude Code ainda precisa ser exercitada.
