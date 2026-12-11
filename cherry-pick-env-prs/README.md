<p align="center">
  <strong>cherry-pick-env-prs</strong>
</p>

<p align="center">
  <strong>Leva um PR já mergeado na main para as branches de ambiente, sem poluição.</strong><br>
  Cherry-pick com <code>-m 1</code>, PRs em rascunho e, se você pedir, uma análise de divergência em relação à main.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-cherry--pick--env--prs-ef4444">
  <img alt="Git" src="https://img.shields.io/badge/git-cherry--pick%20%2Dm%201-F05032?logo=git&logoColor=white">
  <img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-green">
</p>

<p align="center">
  🇧🇷 Português · <a href="README.en.md">🇺🇸 English</a> · <a href="../README.md">← Catálogo de skills</a>
</p>

## 🤔 O problema

Portar um PR da `main` para `production`, `staging` e afins parece mecânico, mas é onde entra lixo: um conflito resolvido com o bloco errado traz código de outros PRs ou apaga o que já existia na branch de ambiente. O PR passa na revisão porque o diff parece plausível.

**cherry-pick-env-prs** faz o porte de uma branch de ambiente por vez, mantém só o delta do PR original e confere o resultado.

## ✨ O que só ela garante

| | |
|---|---|
| 🌿 **Uma fase para portar, outra para analisar** | Fase A abre os PRs; Fase B só lê e gera um relatório markdown |
| 🧼 **Anti-poluição** | Depois de resolver conflito, compara o diff com a base e remove hunks que não são do PR original |
| 📝 **Rascunho por padrão** | PRs abertos como draft, com template do repositório e a linha de origem `cherry-pick de #N` |
| 🔐 **Autorização explícita** | Push e `gh pr create` só se você pediu para abrir os PRs; análise nunca escreve no GitHub |
| ❓ **Sem lista inventada** | As branches de ambiente são por repositório: se você não disse, ela pergunta |

## 🧭 Como usar

1. **Informe** o PR mergeado e as branches de ambiente do repositório.
2. **A skill porta** uma de cada vez:

```text
git checkout -B <ambiente> origin/<ambiente>
git checkout -b <nova-branch>
git cherry-pick <mergeSha> -m 1
git push -u origin HEAD
gh pr create --draft --base <ambiente> ...
```

3. **Você recebe** uma tabela: repositório, ambiente, branch, URL do rascunho e se o cherry-pick foi limpo ou teve conflito resolvido.
4. **Opcional:** peça "compare com a main" para a Fase B, com cada diferença classificada como necessária, adaptação, cosmética ou **poluição**.

Convenções padrão: branch `{issue}-{slug}---{ambiente}`, título `[{issue}] {resumo} - {ambiente}`.

## 📦 Instalar

```bash
npx skills add RafaelHDSV/public-skills --skill cherry-pick-env-prs
```

**Requisitos:** `git` e `gh` autenticado.

## 🗂️ O que tem na pasta

| Caminho | Para quê |
|---|---|
| [`SKILL.md`](SKILL.md) | Autorização, Fase A (portar), tratamento de conflito e Fase B (divergência) |
| [`reference.md`](reference.md) | Por que `-m 1`, checklist anti-poluição e dicas de PowerShell |

## ⚠️ Limites

- Nunca faz merge, aprova, comenta nem adiciona revisores sem pedido explícito.
- A Fase B não é code review; para isso use [`pr-review`](../pr-review).

## 🔗 Combina com

- [`pr-review`](../pr-review): revisar um dos PRs portados.

## 📄 Licença

MIT (c) 2026 Rafael Vieira. Veja [LICENSE](../LICENSE).
