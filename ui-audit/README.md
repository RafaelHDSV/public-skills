<p align="center">
  <strong>ui-audit</strong>
</p>

<p align="center">
  <strong>A revisão rigorosa de UI/UX antes de dizer que "está quase pronto".</strong><br>
  Abre o app no Chrome em claro e escuro, mede, olha cada captura e entrega um relatório priorizado. Não altera nada.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-ui--audit-f59e0b">
  <img alt="Modo" src="https://img.shields.io/badge/modo-somente%20leitura-informational">
  <img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-green">
</p>

<p align="center">
  🇧🇷 Português · <a href="README.en.md">🇺🇸 English</a> · <a href="../README.md">← Catálogo de skills</a>
</p>

## 🤔 O problema

Revisão de interface costuma ser opinião sem prova: "a fonte está pequena", "o contraste ruim". Ou então é uma lista automática de 70 itens que ninguém corrige, sem ter olhado a tela.

**ui-audit** exige as duas coisas: **medir e ver**. Cada achado visual cita o PNG que o mostra, e a medida só vira achado depois que alguém abriu a captura.

## ✨ O que só ela garante

| | |
|---|---|
| 👁️ **Sem tela vista, sem achado** | Todo achado visual aponta a captura que o prova |
| 📏 **Medição como evidência** | Tamanho de texto, contraste, alinhamento, alvos de toque e overflow, em `medidas.json` por rota |
| 🌗 **Claro e escuro, desktop e celular** | Largura 1440 e 390, nos dois temas; avisa quando o app ignorou o tema pedido |
| 🎯 **Relatório priorizado** | Severidade alta, média e baixa, com no máximo 25 achados; o resto vai para um backlog agrupado |
| 🔒 **Somente leitura** | Não muda código, não faz commit, não comenta em issue; correções são da [`frontend-design`](../frontend-design) |
| 📂 **Um arquivo por rodada** | Nunca sobrescreve a auditoria anterior, que serve de base para ver se melhorou |

## 🧭 Como usar

1. **Peça** com "ui-audit", "auditoria de UI" ou "revisar a interface antes de publicar".
2. **A skill sobe o app** em portas próprias (sem tocar no seu `yarn dev`) ou usa a URL que você passar.
3. **Ela captura e mede** cada rota nos temas e larguras, e abre todos os PNGs.
4. **Você recebe** um relatório em `.reviews/<data>-<repo>-ui-audit.md`, com capturas em `.reviews/ui-audit/`. No chat vão só o caminho, a contagem por severidade e os três principais achados.

### Severidade

| Nível | Significa |
|---|---|
| **alta** | Bloqueia uso ou leitura: texto de 11–12 px em tabela densa, contraste que falha no fluxo principal, tema que mostra a superfície do outro, conteúdo cortado no celular |
| **média** | Atrapalha: controles lado a lado com alturas diferentes, alvo de toque de 30 px |
| **baixa** | Refinamento: microcópia que muda entre telas, nível de título pulado |

## 📦 Instalar

```bash
npx skills add RafaelHDSV/public-skills --skill ui-audit
```

**Requisitos:** Node e Chrome. Se o login for necessário, a senha de teste vai por variável de ambiente, e o `.env` do projeto nunca é lido.

## 🗂️ O que tem na pasta

| Caminho | Para quê |
|---|---|
| [`SKILL.md`](SKILL.md) | O contrato: travas, fluxo, severidade e anti-padrões |
| [`references/`](references) | Checklist por dimensão, passo a passo do navegador, modelo de relatório e referências de mercado |
| [`scripts/`](scripts) | `auditar-telas.mjs` (captura e medição) com testes e fixture |

## 🔗 Combina com

- [`frontend-design`](../frontend-design): implementa as correções que o relatório aponta.
- [`pr-review`](../pr-review): revisão de código de PR, outro escopo.

## 📄 Licença

MIT (c) 2026 Rafael Vieira. Veja [LICENSE](../LICENSE).
