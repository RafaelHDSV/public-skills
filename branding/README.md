<p align="center">
  <strong>branding</strong>
</p>

<p align="center">
  <strong>Guia de marca interativo em um único HTML: nome, paleta, tipografia, voz e logo.</strong><br>
  Nomes com sinais reais de disponibilidade, marcas SVG de verdade e uma tela de exemplo do produto.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-branding-7c3aed">
  <img alt="Requer" src="https://img.shields.io/badge/requer-logo-2563eb">
  <img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-green">
</p>

<p align="center">
  🇧🇷 Português · <a href="README.en.md">🇺🇸 English</a> · <a href="../README.md">← Catálogo de skills</a>
</p>

## 🤔 O problema

Identidade de produto costuma virar um PDF de adjetivos: nome escolhido sem checar se está livre, paleta sem teste de contraste, "logo" que é só um prompt. Quando alguém vai implementar, não há nada que decida por ele.

**branding** produz um único artefato, `docs/BRAND.html`, que se abre no navegador e mostra a marca funcionando, mais os arquivos SVG reais em `assets/logos/`.

## ✨ O que só ela garante

| | |
|---|---|
| 🏷️ **Nome com evidência** | 4 candidatos, um por quadrante (genérico/cunhado, idioma do produto/inglês), cada um checado em domínio, GitHub e npm |
| 🎨 **Contraste como portão** | `check-contrast.mjs` precisa sair com 0 nos dois temas; o resultado nunca vai para a página |
| 🖼️ **Logo provado, não exposto** | A seção de logo é uma folha de prova: clicar numa alternativa a promove por todos os testes |
| 🗣️ **Voz concreta** | Um léxico e três microcópias reais, não adjetivos |
| 🧪 **Tela de exemplo com arquétipo** | Define o trabalho principal do produto e escolhe entre 16 arquétipos, justificado |
| 🔁 **Troca de nome ao vivo** | Escolher um candidato renomeia título, lockups, tabelas e a prosa; o símbolo permanece |

## 🧭 Como usar

1. **Descreva** a ideia nova (fluxo A, greenfield) ou aponte um repositório ou site existente (fluxo B, evoluir).
2. **Decida** posicionamento, nome e direção visual; a skill chama [`logo`](../logo) para produzir as marcas.
3. **Abra** o `docs/BRAND.html` gerado, nos temas claro e escuro.
4. **Entregue** os tokens `:root` para o `docs/DESIGN.md` quando for implementar.

| Situação | Fluxo |
|---|---|
| Produto novo, ideia solta | **A — Greenfield**: posicionamento → nome → direção → cor e tipo → logos → voz → tela exemplo → shell |
| Repositório com UI para auditar ou refazer | **B — Evolve**: inventário → auditoria → escopo → melhoria |
| Só marcas | Use [`logo`](../logo) direto |
| Ajuste de cor de um botão | Nenhuma das duas, é trabalho de UI |

## 📦 Instalar

```bash
npx skills add RafaelHDSV/public-skills --skill logo
npx skills add RafaelHDSV/public-skills --skill branding
```

**Instale `logo` junto.** Sem ela a skill para e pede a instalação, em vez de entregar um brief de logo sem SVG.

**Rede:** a checagem de nome consulta `rdap.org`, `api.github.com`, `registry.npmjs.org` e a página inicial de domínios registrados; o guia carrega fontes do Google Fonts. Nenhuma credencial.

## 🗂️ O que tem na pasta

| Caminho | Para quê |
|---|---|
| [`SKILL.md`](SKILL.md) | O contrato que o agente segue |
| [`references/`](references) | Fluxos A e B, validação de nome, seção de voz, tela exemplo, folha de prova do logo, anti-genérico e o template do HTML |
| [`scripts/`](scripts) | `check-name.mjs` (disponibilidade) e `check-contrast.mjs` (WCAG nos dois temas) |

## ⚠️ Limites

- Marca registrada: a skill aponta conflitos óbvios e linka o registro, **sem parecer jurídico**.
- Guia só em markdown não é entregue, a menos que você peça.
- Nunca escreve "sinal não verificado": linha sem checagem real vira lacuna com link manual.

## 🔗 Combina com

- [`logo`](../logo): obrigatória, desenha as marcas.
- [`frontend-design`](../frontend-design): implementa a UI a partir dos tokens do guia.
- [`readme`](../readme): usa o lockup no README do projeto.

## 📄 Licença

MIT (c) 2026 Rafael Vieira. Veja [LICENSE](../LICENSE).
