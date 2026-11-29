# Proposta — Avaliar segregação das skills em repositórios

> Card: https://github.com/RafaelHDSV/public-skills/issues/3  
> Worktree: `.worktrees/public-skills-3-avaliar-segregacao-das-skills-em-repos`  
> Branch: `chore/3-avaliar-segregacao-das-skills-em-repos`

## 1. Resumo executivo

Registrar em living docs a decisão de **manter ou segregar** o pacote `public-skills` (1 repo vs. 1 por skill vs. grupos de afinidade), com critérios explícitos de descoberta/distribuição. Entrega = documentação + (se segregação) rascunho/card de migração; **sem** criar repositórios, mover pastas ou alterar instalação neste card.

## 2. Contexto e referências

- Issue: [public-skills#3](https://github.com/RafaelHDSV/public-skills/issues/3)
- Épico: [public-skills#1](https://github.com/RafaelHDSV/public-skills/issues/1)
- Catálogo: `docs/especificacao.md`, `README.md`
- Instalação: `docs/ambiente-e-operacao.md` (`npx skills add RafaelHDSV/public-skills --skill <nome>`)
- Dono da decisão: `docs/arquitetura.md`

## 3. Regras de negócio

- Objetivo da decisão: **distribuição e descoberta** (não monetização).
- Resultado obrigatório: decisão escrita com justificativa e **gatilho de revisão**.
- Migração (criar/mover repos) **fora do escopo** deste card; se B ou C, abre card próprio.
- Não alterar conteúdo das skills existentes.
- Código/docs: living docs board#7; `docs/context.md` só se fato do hub mudar (ex.: decisão fixa nova).

## 4. Critérios de aceitação

- [x] Levantamento de tamanho, dependências e métricas registrado (lacunas declaradas)
- [x] Cenários A, B e C comparados nos critérios do card (descoberta, posicionamento, dependências, manutenção, consistência, instalação, reversibilidade)
- [x] Decisão + justificativa + gatilho em `docs/arquitetura.md` (seção "Estrutura do pacote…")
- [x] Entrada datada em `docs/historico-de-mudancas.md`
- [x] `docs/context.md` atualizado só se houver nova decisão fixa no hub
- [x] Nenhum repositório criado nem arquivo de skill movido
- [x] Se decisão B ou C: card/rascunho de migração conforme dúvida #3 — N/A (cenário A)

## 5. Análise do código existente

### Tamanho (28/11/2026, worktree atual)

| Skill | Arquivos | Notas |
|-------|----------|-------|
| `pr-review` | 28 | Maior; scripts + references + tests + calibration |
| `logo` | 26 | Scripts + references + calibration + templates |
| `branding` | 15 | references + 2 scripts |
| `ui-audit` | 8 | references + script + tests |
| `readme` | 4 | references + script |
| `daily-standup` | 4 | só references |
| `cherry-pick-env-prs` | 2 | `SKILL.md` + `reference.md` |
| `frontend-design` | 1 | só `SKILL.md` |

Confere o levantamento citado no card.

### Dependências (card + `SKILL.md` / `references/`)

| Skill | Referencia |
|-------|------------|
| `logo` | `branding` |
| `branding` | `logo`, `frontend-design` |
| `frontend-design` | `logo`, `branding` |
| `readme` | `logo`, `branding`, `frontend-design`, `ui-audit` |
| `ui-audit` | `logo`, `branding`, `frontend-design`, `pr-review` |
| `cherry-pick-env-prs` | `pr-review` |
| `daily-standup` | nenhuma |
| `pr-review` | nenhuma |

Cluster forte de design (`logo` ↔ `branding` ↔ `frontend-design` + consumidores `readme`/`ui-audit`). Cluster fraco git/review (`pr-review` ← `cherry-pick-env-prs`; `ui-audit` também aponta `pr-review`). `daily-standup` isolada.

### Métricas GitHub (API, 28/11/2026)

| Métrica | Valor | Por skill? |
|---------|-------|------------|
| Stars | 1 | Não |
| Forks | 0 | Não |
| Watchers (subscribers) | 0 | Não |
| Topics | `[]` (vazio) | N/A |
| Views (14 dias Insights) | 14 views / 10 uniques | Paths populares existem, mas volume baixo |
| Clones (14 dias) | 120 clones / 40 uniques | Agregado do repo; **não** por skill |
| Paths populares (amostra) | Overview; `daily-standup` (tree/SKILL/refs); `pr-review` (SKILL/calibration/refs) | Indício fraco de interesse relativo, não causa |

**Lacunas declaradas:** não há métrica oficial de instalação `npx skills add` por skill; Insights de tráfego não segmentam clones por pasta; stars/forks não existem por skill dentro do mono-repo.

### Instalação atual

`docs/ambiente-e-operacao.md` já documenta instalação **por skill** a partir do repo único. Docs avisam combinações (`logo`+`branding`, etc.).

## 6. Arquitetura proposta

Entrega documental apenas:

1. Completar comparação A/B/C na seção nova de `docs/arquitetura.md`.
2. Recomendação preliminar (sujeita a dúvidas #1–#2): **cenário A — repositório único**, com gatilho de revisão baseado em métricas/crescimento.
3. Justificativa-base (prévia): dependências cruzadas altas no cluster design; CLI já isola instalação; custo de 8 (ou 3) repos vs. 1 star e tráfego baixo; consistência de contratos (locks read-only etc.) mais barata no mono; reversibilidade de B/C é cara (histórico, links, topics).
4. Se aprovação confirmar B ou C → artefato de migração (issue GitHub ou markdown local — dúvida #3); **sem** `gh repo create` / move de pastas.

### Comparação preliminar (a fechar na implementação)

| Critério | A. Único | B. 1 por skill | C. Por grupo |
|----------|----------|----------------|--------------|
| Descoberta | Pitch do pacote; topics vazios hoje | Melhor nicho por repo | Meio-termo (design / git / standup) |
| Posicionamento | Catálogo conjunto | Pitch por skill | Pitch por família |
| Dependências | Instalação conjunta natural | Pior: `branding` sem `logo` etc. | Design permanece junto; git junto |
| Manutenção | 1 README/docs/CI | ×8 | ×3 (aprox.) |
| Consistência | Um lock compartilhado fácil | Divergência alta | Divergência média |
| Instalação | Comandos atuais estáveis | Quebra links/comandos publicados | Migrar comandos por grupo |
| Reversibilidade | N/A (status quo) | Difícil | Média |

Grupos candidatas para C (do levantamento): **design** (`logo`, `branding`, `frontend-design`, `readme`, `ui-audit`), **git/review** (`pr-review`, `cherry-pick-env-prs`), **avulsa** (`daily-standup`). Nota: `ui-audit` → `pr-review` cruza grupos — documentar como exceção.

## 7. Mudanças por arquivo

| Arquivo | Tipo | Descrição da mudança |
|---------|------|----------------------|
| `docs/arquitetura.md` | alterar | Nova seção com levantamento, tabela A/B/C, decisão, justificativa, gatilho |
| `docs/historico-de-mudancas.md` | alterar | Entrada datada 2026-11-28 da decisão |
| `docs/context.md` | alterar (condicional) | Só se a decisão virar "decisão fixa" no hub |
| `.issues/…` (este arquivo) | alterar | Status → implementado ao fim |
| Issue GitHub de migração | criar (condicional B/C) | Conforme dúvida #3 |

Estimativa: S (docs only).

## 8. Contratos e tipos

Não se aplica — sem mudança de API, schema ou código de skills. Contrato tocado: **decisão de empacotamento** documentada em `arquitetura.md` (e opcionalmente listada em `context.md` Decisões fixas).

## 9. Impactos colaterais e dependências

- Links/`npx skills add` já publicados: inalterados neste card.
- Posts LinkedIn / marketing que apontam o mono-repo: fora de escopo; migrar só em card futuro.
- Criar issue no GitHub exige pedido explícito (regra `git-github` Primary lock) — ver dúvida #3.
- Clone principal `DEV/public-skills`: **não tocar**; só este worktree.

## 10. Plano de execução em etapas

1. Resolver dúvidas #1–#3 e obter **"aprovado"** / **"pode implementar"**.
2. Redigir seção completa em `docs/arquitetura.md` (fatos + tabela + decisão + gatilho).
3. Entrada em `docs/historico-de-mudancas.md`.
4. Atualizar `docs/context.md` se a decisão for listada como fixa.
5. Se B ou C e autorizado: abrir/criar artefato de migração.
6. Marcar aceite neste `.issues/` como implementado. **Sem commit/push** até pedido explícito.

## 11. Riscos, trade-offs e alternativas consideradas

| Alternativa | Por que fica fora / trade-off |
|-------------|------------------------------|
| Migrar repos neste card | Exige auth explícita + decisão prévia; card próprio |
| Só A vs B | Ignora cluster de dependências → C existe |
| Monetização por skill | Fora do objetivo do card |
| Decidir sem dados | Card exige levantamento |
| Recomendação B agora | Alto custo, métricas baixas, deps cruzadas — pior fit atual |
| C agora | Melhora descoberta por família, mas ainda exige migração e quebra comandos; só vale se desempate priorizar descoberta sobre custo |

## 12. Plano de testes

- Checklist manual: seção existe; tabela cobre A/B/C e todos os critérios; decisão explícita; gatilho mensurável; histórico datado; nenhum path de skill alterado (`git status` só docs + `.issues`).
- Conferir contagens de arquivos no doc = levantamento desta proposta.
- Se card de migração: body cita decisão e não executa migração.

## 13. Observabilidade e rollback

Não se aplica runtime. Rollback = reverter commits de docs (quando existirem) / editar seção. Decisão é reversível no papel até alguém executar migração.

## 14. Dúvidas em aberto

1. **Desempate descoberta vs. manutenção.** ~~Resolvida 28/11/2026: **1A** — priorizar custo/consistência → cenário A.~~
2. **Gatilho de revisão (se A).** ~~Resolvida 28/11/2026: **2A** — stars ≥ 20 **ou** ≥ 3 skills novas **ou** demanda explícita de nicho.~~
3. **Card de migração se B/C.** Resposta **3B** (criar issue no GitHub), mas com decisão **A** o card de migração **não se aplica**. Interpretado como: override válido *somente se* a decisão mudasse para B/C; neste caminho (A) nenhum issue de migração será aberto. Confirmar na aprovação se essa leitura está ok.

## 15. Aprovação

Status: implementado em 2026-11-28 (aprovado pelo usuário; docs no worktree; comentário + close na issue #3).

Decisão: **cenário A — repositório único**, gatilhos 2A, sem card de migração.
