<p align="center">
  <strong>pr-review</strong>
</p>

<p align="center">
  <strong>Revisão de Pull Request em markdown local. A decisão no GitHub continua sua.</strong><br>
  Um arquivo por PR, achados com citação e, só com <code>--comment</code>, um review pendente que você mesmo envia.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-pr--review-6366f1">
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-s%C3%B3%20leitura-informational?logo=github&logoColor=white">
  <img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-green">
</p>

<p align="center">
  🇧🇷 Português · <a href="README.en.md">🇺🇸 English</a> · <a href="../README.md">← Catálogo de skills</a>
</p>

## 🤔 O problema

Agente revisando PR tem dois riscos: gastar tokens reanalisando o mesmo código toda vez e, pior, aprovar, pedir mudanças ou comentar em seu nome. Um "parece bom" da análise não pode virar um verdict no GitHub.

**pr-review** analisa e escreve em `.reviews/`. O veredito preliminar é para você; aprovar, pedir mudanças, enviar ou fazer merge **nunca** acontece.

## ✨ O que só ela garante

| | |
|---|---|
| 🔒 **Trava de leitura** | Não aprova, não pede mudanças, não envia review, não faz merge, não envia `event` em nenhum valor |
| 📄 **Um arquivo por PR** | `.reviews/<data>-<repo>-pr-<N>.md`, atualizado no lugar a cada nova rodada, com histórico |
| ♻️ **Sem reanálise inútil** | Guarda o `Head SHA`; se o tip não mudou, reaproveita o artefato (a menos que haja `--force`) |
| 💬 **Review pendente, opcional** | Com `--comment` neste prompt, publica os achados verificados como review **pendente**, visível só para você, que decide enviar |
| 🧪 **Paridade HML → produção** | PR de branch produtiva é conferido contra os PRs-irmãos de homologação que você aprovou (cobertura de linhas ≥ 90% reduz a revisão às linhas órfãs) |
| 🗑️ **Escrutínio de código removido** | Código apagado é examinado pela procedência, idade e PR de origem |

## 🧭 Como usar

Os três fluxos:

| Fluxo | Quando | Alvo |
|---|---|---|
| **A** | O prompt traz uma ou mais URLs de PR, ou `owner/repo#N` | Só esses PRs |
| **B** | A skill é citada sem PR | Todos os PRs abertos com `review-requested:@me` |
| **C** | `self-review`, `calibração` | Compara seus reviews publicados com os artefatos locais e grava calibração na própria skill |

Exemplo (Fluxo A):

```text
skill pr-review

## Review requested
- **PR:** https://github.com/exemplo/api/pull/4821
- **Focus:** regras de negócio e testes
```

Resultado: `.reviews/<data>-api-pr-4821.md`. Nada é publicado no GitHub.

Flags úteis: `--force` (reanalisar), `--comment` (review pendente), `--hml 9029,9116` (define os PRs-irmãos manualmente).

## 📦 Instalar

```bash
npx skills add RafaelHDSV/public-skills --skill pr-review
```

**Requisitos:** `git` e `gh` autenticado; Node para os scripts de apoio. Ferramentas permitidas: `Read, Write, Edit, Grep, Glob, Bash`.

## 🗂️ O que tem na pasta

| Caminho | Para quê |
|---|---|
| [`SKILL.md`](SKILL.md) | O contrato: travas, roteamento dos fluxos, artefato único e saída antecipada |
| [`references/`](references) | Formato do artefato, checklist técnico, paridade HML, publicação do review pendente, calibração e exemplos |
| [`scripts/`](scripts) | `post-pending-review.mjs` (sem caminho de código que emita `event`), `diff-coverage.mjs`, `collect-reviews.mjs`, `build-calibration.mjs` |
| [`tests/`](tests) | Cenários de pressão e regressão do comportamento |
| [`calibration/`](calibration) | Perfil acumulado do Fluxo C |

## 🔗 Combina com

- [`cherry-pick-env-prs`](../cherry-pick-env-prs): revisar os PRs que ela portou.
- [`ui-audit`](../ui-audit): a parte visual de uma entrega.

## 📄 Licença

MIT (c) 2026 Rafael Vieira. Veja [LICENSE](../LICENSE).
