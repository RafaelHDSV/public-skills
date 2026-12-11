<p align="center">
  <strong>readme</strong>
</p>

<p align="center">
  <strong>README vendável no padrão da casa: pt-BR com espelho completo em inglês.</strong><br>
  Lockup, badges, tela principal em claro e escuro, galeria recolhida e setup curto, com telas capturadas por script e números conferidos no código.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-readme-0ea5e9">
  <img alt="Idiomas" src="https://img.shields.io/badge/pt--BR%20%2B%20English-espelho-informational">
  <img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-green">
</p>

<p align="center">
  🇧🇷 Português · <a href="README.en.md">🇺🇸 English</a> · <a href="../README.md">← Catálogo de skills</a>
</p>

## 🤔 O problema

README de projeto costuma falhar de dois jeitos: vira manual de instalação sem dizer o que o produto é, ou ganha capturas de tela quebradas que ninguém percebe por semanas. Números inventados e a versão em inglês desatualizada completam o quadro.

**readme** impõe um esqueleto fixo, em que o visitante entende **o que é, por que importa e como parece** antes de rolar a página, e o desenvolvedor acha **como rodar** em um bloco curto.

## ✨ O que só ela garante

| | |
|---|---|
| 🧱 **Esqueleto fixo** | 13 seções em ordem: lockup, tagline, badges, tela, problema, garantias, como usar, galeria, rodar, comandos, docs, licença |
| 📸 **Telas capturadas por script** | `capturar-telas.mjs` usa Chrome (DevTools Protocol), viewport 1440×900, nunca página inteira, temas claro e escuro |
| 🔢 **Número contado hoje** | Todo número do README vem de uma contagem feita no código ou nos dados; se não dá para contar, não entra |
| 🌐 **Espelho completo** | `README.md` e `README.en.md` com as mesmas seções, imagens e comandos, traduzidos e não resumidos |
| 🧹 **Ambiente fora do README** | Variáveis, deploy e troubleshooting ficam em `docs/ambiente-e-operacao.md`, com link |

## 🧭 Como usar

1. **Peça** com frases como "melhora o README", "README no padrão", "README em inglês".
2. **A skill lê** o projeto: contexto, `package.json`, logos, scripts e documentação existente.
3. **Ela captura** as telas com dados fictícios e **olha cada PNG** antes de linkar.
4. **Você recebe** `README.md` e `README.en.md`, mais um checklist de entrega conferido.

### Captura de telas

```bash
node "$SKILL_DIR/scripts/capturar-telas.mjs" \
  --base http://localhost:3333 --saida assets/screenshots --tema ambos \
  --rota /=inicio --esperar main
```

No Git Bash do Windows, prefixe com `MSYS_NO_PATHCONV=1`. Segredos (senhas, tokens) vão em variáveis de ambiente, nunca em argumentos.

## 📦 Instalar

```bash
npx skills add RafaelHDSV/public-skills --skill readme
```

**Requisitos:** Node e Chrome (para as capturas).

## 🗂️ O que tem na pasta

| Caminho | Para quê |
|---|---|
| [`SKILL.md`](SKILL.md) | O fluxo: reunir, escrever, capturar, espelhar, conferir |
| [`references/`](references) | Modelos `modelo.pt-BR.md` e `modelo.en.md` do esqueleto |
| [`scripts/`](scripts) | `capturar-telas.mjs` |

## ⚠️ Limites

- Não escreve a documentação interna do projeto (`docs/`), nem cria marca.
- Sem logo no projeto, usa o título em texto e sugere [`logo`](../logo); não desenha um.
- Não faz commit nem push do README.

## 🔗 Combina com

- [`logo`](../logo): fornece o lockup do topo.
- [`branding`](../branding): define a paleta usada nos badges.

## 📄 Licença

MIT (c) 2026 Rafael Vieira. Veja [LICENSE](../LICENSE).
