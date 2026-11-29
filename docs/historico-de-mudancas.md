# Histórico de mudanças

> **Para que serve:** registro datado de mudanças notáveis — não é estado atual
> **Fonte da verdade:** o que entrou/saiu do produto em cada data
> **Relacionados:** [context](context.md) · [especificacao](especificacao.md) · [CHANGELOG](../CHANGELOG.md)

Use `CHANGELOG.md` na raiz para releases Keep a Changelog. Este arquivo guarda o detalhe por data.

## 2026-11-28

### Estrutura do pacote (issue #3)

- Decisão: manter repositório único (cenário A); não segregação por skill nem por grupo.
- Registro em [arquitetura](arquitetura.md) (levantamento, comparação A/B/C, justificativa, gatilho de revisão).
- Sem criação de repositórios, move de pastas ou mudança nos comandos `npx skills add`.

## 2026-11-20

### Skill readme

- Pasta `readme/` com `SKILL.md`, `references/modelo.*` e `scripts/capturar-telas.mjs`.
- Catálogo atualizado (README, especificacao, ambiente-e-operacao, context).

### Skill ui-audit

- Pasta `ui-audit/` com `SKILL.md`, `references/`, `scripts/auditar-telas.mjs` e testes.
- Catálogo atualizado (README, especificacao, ambiente-e-operacao, context).

## 2026-11-03

### Living docs (board#7)

- Conjunto canônico de 12 documentos em `docs/` alinhado ao padrão forge.
- Arquivos de comunidade e README vendável.

## Extraído do CHANGELOG

# Changelog

Todas as mudanças notáveis deste projeto serão documentadas neste arquivo.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e este projeto adere ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [Unreleased]

### Adicionado

- Living docs (hub `docs/context.md`), arquivos de comunidade e README no padrão board#7.
