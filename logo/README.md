<p align="center">
  <strong>logo</strong>
</p>

<p align="center">
  <strong>Marcas SVG, favicon e wordmark a partir de um brief curto.</strong><br>
  Um conjunto de pelo menos 6 marcas desenhadas à mão em SVG, com portão de olhar e wordmark em tipografia real, nunca letra desenhada.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-logo-2563eb">
  <img alt="Scripts" src="https://img.shields.io/badge/scripts-Node%20stdlib-339933?logo=nodedotjs&logoColor=white">
  <img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-green">
</p>

<p align="center">
  🇧🇷 Português · <a href="README.en.md">🇺🇸 English</a> · <a href="../README.md">← Catálogo de skills</a>
</p>

## 🤔 O problema

Pedir "faz um logo" a um agente costuma render uma marca genérica, redesenhada três vezes com o mesmo formato, ou um wordmark cujas letras saem erradas. Nenhum verificador geométrico percebe isso, porque nenhuma checagem lê uma letra ou um significado.

**logo** troca a competição entre geradores por um caminho com **conceito**: estratégia aprovada por você, marcas autorais em SVG, uma olhada obrigatória no resultado e só então os arquivos finais.

## ✨ O que só ela garante

| | |
|---|---|
| 🎯 **Conceito antes de desenho** | Estratégia e 4 direções propostas; nada é desenhado antes de você aprovar as direções |
| 🧩 **Conjunto, não uma marca** | No mínimo 6 marcas em 3 famílias de silhueta, cada uma com sua própria rota até o referente |
| 👀 **Portão de olhar** | Uma folha de contato é renderizada e o PNG é aberto e visto antes de qualquer nota |
| 🔤 **Wordmark real** | O lockup usa tipografia de verdade (subset woff2), nunca letra desenhada à mão |
| 📦 **Entrega consumível** | `handoff.yaml` descreve marca recomendada, alternativas e lockups para outras skills lerem |

## 🧭 Como usar

1. **Peça** a marca citando a skill: `/logo strategy` para começar, ou descreva o produto em uma frase.
2. **Aprove** as direções (`approved directions A B C`) depois do workshop de estratégia.
3. **Aprove** a master (`approved master`) depois de ver a folha de contato, o crítico e o verificador.
4. **Receba** o conjunto: marcas, favicon, lockups claro/escuro e `handoff.yaml`.

### Modos

| Modo | Gatilho | Entrega |
|---|---|---|
| `strategy` | `/logo strategy` ou `/logo` sem estratégia | `strategy.yaml` e `logo-directions.md`, depois pausa |
| `brief` | `/logo brief` | `mark-brief.md` (exige estratégia aprovada) |
| `roundtable` | `/logo roundtable` (opcional) | Grade de provedores de imagem como moodboard |
| `master` | continuação padrão | Conjunto autoral, olhar, crítico, verificador |
| `expand` | depois de aprovar a master | Favicon, lockups e `handoff.yaml` |

Com `--no-stop` o agente faz as vezes do humano nos dois pontos de pausa. Nenhuma etapa é pulada: a folha de contato, o crítico e o verificador continuam obrigatórios, e o resultado fica marcado como `auto_approved` para revisão humana.

## 📂 O que a skill entrega

```text
<logo-dir>/
  strategy.yaml  logo-directions.md  mark-brief.md
  logo-v<N>-<família>.svg      ≥ 6 marcas, ≥ 3 famílias de silhueta
  favicon.svg
  logo-lockup.svg + logo-lockup-light.svg
  logo-critic.md  handoff.yaml
  contact-sheet.png  preview.png
```

## 📦 Instalar

```bash
npx skills add RafaelHDSV/public-skills --skill logo
```

Sem GitHub, copie esta pasta para `~/.claude/skills/` ou `~/.cursor/skills/`.

**Requisitos:** Node (só biblioteca padrão, sem `npm install`). Chrome é opcional; sem ele os scripts gravam o HTML e pedem para você abrir. Rede só no lockup, que baixa um subset de fonte do Google Fonts. Nenhuma credencial.

## 🗂️ O que tem na pasta

| Caminho | Para quê |
|---|---|
| [`SKILL.md`](SKILL.md) | O contrato que o agente segue |
| [`references/`](references) | Crítico, construção de marca, wordmark, prova de marca, atlas de falhas e templates |
| [`scripts/`](scripts) | `render-contact-sheet`, `make-lockup`, `verify-logo`, `render-preview`, `stranger-prompt`, `write-handoff` |
| [`templates/`](templates) | Modelos do roundtable |
| [`calibration/`](calibration) | Perfil de calibração do crítico |

## 🔗 Combina com

- [`branding`](../branding): guia de marca que **exige** esta skill e lê só o `handoff.yaml`.
- [`readme`](../readme): usa o lockup no topo do README.

## 📄 Licença

MIT (c) 2026 Rafael Vieira. Veja [LICENSE](../LICENSE).
