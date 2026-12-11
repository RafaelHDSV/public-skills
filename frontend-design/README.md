<p align="center">
  <strong>frontend-design</strong>
</p>

<p align="center">
  <strong>Telas com identidade própria, ancoradas em um <code>docs/DESIGN.md</code>.</strong><br>
  Para React, Tailwind e shadcn sem cara de template genérico nem de "feito por IA".
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-frontend--design-db2777">
  <img alt="Stack" src="https://img.shields.io/badge/React%20%C2%B7%20Tailwind%20%C2%B7%20shadcn-UI-06b6d4">
  <img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-green">
</p>

<p align="center">
  🇧🇷 Português · <a href="README.en.md">🇺🇸 English</a> · <a href="../README.md">← Catálogo de skills</a>
</p>

## 🤔 O problema

Peça uma tela a um agente e você recebe o mesmo resultado de sempre: Inter, roxo `#6366f1`, hero com gradiente, três cards iguais, shadcn sem customizar. Funciona, mas não parece de ninguém.

**frontend-design** faz o agente decidir a identidade visual **antes** de codar, registrar a decisão em `docs/DESIGN.md` e só então derivar o CSS dela.

## ✨ O que só ela garante

| | |
|---|---|
| 📄 **Uma fonte de verdade visual** | `docs/DESIGN.md` manda; o código deriva dele, nunca o contrário |
| 🚫 **Autocrítica anti-genérica** | Compara o plano com 7 clusters de "cara de IA" e revisa se bater em 2 ou mais sem justificativa |
| ✍️ **Uma assinatura** | Um único elemento memorável, justificado pelo domínio do produto |
| 🧱 **shadcn customizado** | Variantes e raio próprios, em vez de instalar o componente e parar |
| 🗣️ **Texto da interface como design** | Vocabulário do usuário, voz ativa, erros que orientam a ação |

## 🧭 Como usar

1. **Dê o briefing**: produto, público e o trabalho da tela. Se faltar, a skill fixa isso em uma linha cada.
2. **Revise** o `docs/DESIGN.md` (direção, anti-padrões, cor, tipografia, espaçamento, layout, assinatura, movimento, componentes, mapa do código).
3. **Receba** o código implementado a partir dos tokens, com checagem visual quando o ambiente permite.

Fluxo: `briefing → DESIGN.md (rascunho) → autocrítica anti-IA → código → captura → refino`.

### O que entra no `docs/DESIGN.md`

Direção · Anti-padrões · Cor (4 a 8 tokens nomeados) · Tipografia · Espaçamento e raio · Layout · Assinatura · Movimento · Componentes · Mapa do código.

## 📦 Instalar

```bash
npx skills add RafaelHDSV/public-skills --skill frontend-design
```

## 🗂️ O que tem na pasta

| Caminho | Para quê |
|---|---|
| [`SKILL.md`](SKILL.md) | O contrato completo: processo, tabela de clichês, princípios e integração com a stack |

## ⚠️ Limites

- Não faz guia de marca nem nome: isso é [`branding`](../branding). Não desenha marcas: isso é [`logo`](../logo).
- Não audita uma UI pronta sem alterá-la: isso é [`ui-audit`](../ui-audit).
- Não cria um `DESIGN.md` gigante para um botão só; o escopo se calibra.

## 🔗 Combina com

- [`ui-audit`](../ui-audit): audita a tela, e esta skill implementa as correções.
- [`branding`](../branding): fornece os tokens que viram `DESIGN.md`.

## 📄 Licença

MIT (c) 2026 Rafael Vieira. Veja [LICENSE](../LICENSE).
