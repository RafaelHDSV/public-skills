# Arquitetura

> **Para que serve:** estrutura do repositório, ciclo de request e fronteiras de empacotamento/deploy
> **Fonte da verdade:** layout de pastas, entrypoints, `vercel.json` / scripts de build
> **Relacionados:** [context](context.md) · [api](api.md) · [ambiente-e-operacao](ambiente-e-operacao.md)

## Visão

public-skills é tooling. Estrutura típica: scripts/`package.json` na raiz; sem monorepo de produto salvo indicação em `context.md`.

## Fronteiras

| Fronteira | Nota |
|---|---|
| App vs docs | `docs/` é contrato de living docs (board#7), não runtime |
| Segredos | Só `.env` / painel do provedor — nunca no Git |

## Estrutura do pacote: repositório único vs. segregado

Decisão em 2026-11-28 ([issue #3](https://github.com/RafaelHDSV/public-skills/issues/3)): **cenário A — manter `public-skills` como repositório único** com as 8 skills. Instalação por skill continua via `npx skills add RafaelHDSV/public-skills --skill <nome>` ([ambiente-e-operacao](ambiente-e-operacao.md)).

### Levantamento (fatos, 2026-11-28)

| Skill | Arquivos | Referencia outras skills |
|-------|----------|--------------------------|
| `pr-review` | 28 | nenhuma |
| `logo` | 26 | `branding` |
| `branding` | 15 | `logo`, `frontend-design` |
| `ui-audit` | 8 | `logo`, `branding`, `frontend-design`, `pr-review` |
| `readme` | 4 | `logo`, `branding`, `frontend-design`, `ui-audit` |
| `daily-standup` | 4 | nenhuma |
| `cherry-pick-env-prs` | 2 | `pr-review` |
| `frontend-design` | 1 | `logo`, `branding` |

Métricas do repositório (API GitHub Insights, janela ~14 dias): 1 star, 0 forks, topics vazios, ~14 views / 10 uniques, ~120 clones / 40 uniques. Paths populares (volume baixo): Overview, `daily-standup`, `pr-review`. **Lacunas:** não há métrica oficial de instalação `npx skills add` por skill; Insights não segmentam clones por pasta; stars/forks não existem por skill dentro do mono-repo.

### Comparação

| Critério | A. Repositório único (escolhido) | B. Um repo por skill | C. Repos por grupo de afinidade |
|----------|----------------------------------|----------------------|--------------------------------|
| Descoberta | Pitch do pacote; topics ainda vazios | Melhor nicho por repo | Meio-termo (design / git / standup) |
| Posicionamento | Catálogo conjunto | Pitch por skill | Pitch por família |
| Dependências | Instalação conjunta natural | Pior: `branding` sem `logo` etc. | Design permanece junto; git junto |
| Manutenção | 1 README/docs/CI | ×8 | ×3 (aprox.) |
| Consistência | Contratos compartilhados num só lugar | Divergência alta | Divergência média |
| Instalação | Comandos atuais estáveis | Quebra links/comandos publicados | Migrar comandos por grupo |
| Reversibilidade | Status quo | Difícil | Média |

Grupos candidatas se C fosse reaberto: **design** (`logo`, `branding`, `frontend-design`, `readme`, `ui-audit`), **git/review** (`pr-review`, `cherry-pick-env-prs`), **avulsa** (`daily-standup`). Exceção: `ui-audit` referencia `pr-review` e cruza grupos.

### Justificativa

1. Cluster design fortemente acoplado; B fragmenta o grafo de dependências.
2. A CLI já isola instalação por skill a partir do repo único.
3. Métricas atuais não justificam o custo de manutenção de B ou C.
4. Consistência de contratos (ex. locks read-only) é mais barata no mono-repo.
5. B/C quebram links e comandos já publicados; A é reversível no papel até alguém migrar.

### Gatilho de revisão

Reabrir a decisão quando **qualquer** um ocorrer:

1. Stars do repositório ≥ 20, ou
2. ≥ 3 skills novas no catálogo, ou
3. Demanda explícita de topic/nicho por skill em feedback

Se a revisão escolher B ou C, a migração é **card próprio** (criar repos, mover pastas e alterar instalação não fazem parte desta decisão).


