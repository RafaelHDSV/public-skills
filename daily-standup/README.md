<p align="center">
  <strong>daily-standup</strong>
</p>

<p align="center">
  <strong>Standup de time pronto para o board, em dois bullets por pessoa.</strong><br>
  Data, todos os nomes, cada card linkado uma vez e um limite de 2000 caracteres.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-daily--standup-10b981">
  <img alt="Limite" src="https://img.shields.io/badge/limite-2000%20caracteres-informational">
  <img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-green">
</p>

<p align="center">
  🇧🇷 Português · <a href="README.en.md">🇺🇸 English</a> · <a href="../README.md">← Catálogo de skills</a>
</p>

## 🤔 O problema

Transformar o rascunho de cada pessoa em um texto único para o Discord ou o board é trabalho repetitivo e cheio de armadilhas: esquecer alguém, estourar o limite de caracteres, inventar número de card ou linkar o mesmo card três vezes.

**daily-standup** formata o rascunho do time em um bloco pronto para colar, e aprende com o texto que o board realmente publicou.

## ✨ O que só ela garante

| | |
|---|---|
| 👥 **Ninguém fica de fora** | Todas as pessoas do rascunho entram, na ordem dele, cada uma com exatamente 2 bullets (feito e plano) |
| 🔗 **Card resolvido, nunca inventado** | Procura o título oficial em `references/issues.md` e, se faltar, na busca do repositório; sem resolução, texto curto sem `#NNNN` |
| ✂️ **Orçamento de caracteres** | Máximo de 2000 (limite do Discord); se estourar, corta primeiro o bullet de feito, nunca uma pessoa |
| 🧠 **Memória do time** | Quando você devolve o texto publicado, a skill atualiza issues, padrões e exemplos |
| 📋 **Só o bloco** | A saída é o markdown do board, sem preâmbulo nem comentário |

## 🧭 Como usar

1. **Cole** o rascunho de cada pessoa e, se houver, o repositório de issues do time.
2. **Receba** o daily formatado:

```markdown
*26/06/2026*
**ana**
- Pela manhã fechou o [Ajuste de cabeçalho](https://github.com/exemplo/board/issues/120). À tarde iniciou o [Bloqueio por inatividade](https://github.com/exemplo/board/issues/121)
- Hoje continua no mesmo card

**bruno**
- Abriu os PRs do [PDF de apresentação](https://github.com/exemplo/board/issues/118) para `production`
- Hoje segue no **PDF de apresentação** e aguarda o teste em `production`
```

3. **Publique** e, depois, devolva o texto final para a skill aprender.

Nomes, títulos e números acima são só um formato de exemplo. O idioma da saída segue o do rascunho.

### Regras de formato

- Primeira linha: `*DD/MM/AAAA*`.
- Primeira menção de um card é link; repetições são só o título curto em **negrito**.
- Pessoas citadas dentro de um bullet ficam em itálico; repositórios e ambientes, em crase.
- Sem ponto e vírgula. Ausência vira citação (`>`) logo antes do nome.

## 📦 Instalar

```bash
npx skills add RafaelHDSV/public-skills --skill daily-standup
```

## 🗂️ O que tem na pasta

| Caminho | Para quê |
|---|---|
| [`SKILL.md`](SKILL.md) | Fluxo obrigatório, checklist de saída e formato |
| [`references/issues.md`](references/issues.md) | Título oficial do card → número |
| [`references/patterns.md`](references/patterns.md) | Frases que o board manteve ou cortou |
| [`references/examples.md`](references/examples.md) | Dailies publicados, o mais novo por último |

Os três arquivos de referência **começam vazios**: são a memória do seu time e crescem a cada daily publicado.

## 📄 Licença

MIT (c) 2026 Rafael Vieira. Veja [LICENSE](../LICENSE).
