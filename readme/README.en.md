<p align="center">
  <strong>readme</strong>
</p>

<p align="center">
  <strong>A sellable README in the house pattern: pt-BR with a full English mirror.</strong><br>
  Lockup, badges, a hero screen in light and dark, a collapsed gallery and a short setup, with screens captured by script and numbers checked against the code.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-readme-0ea5e9">
  <img alt="Languages" src="https://img.shields.io/badge/pt--BR%20%2B%20English-mirror-informational">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <a href="README.md">🇧🇷 Português</a> · 🇺🇸 English · <a href="../README.en.md">← Skill catalog</a>
</p>

## 🤔 The problem

Project READMEs tend to fail in two ways: they become an install manual that never says what the product is, or they ship broken screenshots nobody notices for weeks. Made-up numbers and a stale English version complete the picture.

**readme** enforces a fixed skeleton in which a visitor learns **what it is, why it matters and what it looks like** before scrolling, and a developer finds **how to run it** in one short block.

## ✨ What only it guarantees

| | |
|---|---|
| 🧱 **Fixed skeleton** | 13 sections in order: lockup, tagline, badges, screen, problem, guarantees, how it's used, gallery, run, commands, docs, license |
| 📸 **Script-captured screens** | `capturar-telas.mjs` drives Chrome (DevTools Protocol) at a 1440×900 viewport, never full page, in light and dark themes |
| 🔢 **Numbers counted today** | Every number in the README comes from a count made in the code or data; if it cannot be counted, it does not go in |
| 🌐 **Full mirror** | `README.md` and `README.en.md` with the same sections, images and commands, translated and not summarized |
| 🧹 **Environment stays out** | Variables, deploy and troubleshooting live in `docs/ambiente-e-operacao.md`, with a link |

## 🧭 How it's used

1. **Ask** with phrases like "melhora o README", "README no padrão", "README em inglês" (or the English equivalent).
2. **The skill reads** the project: context, `package.json`, logos, scripts and existing docs.
3. **It captures** the screens with fictitious data and **looks at every PNG** before linking it.
4. **You receive** `README.md` and `README.en.md`, plus a checked delivery checklist.

### Screen capture

```bash
node "$SKILL_DIR/scripts/capturar-telas.mjs" \
  --base http://localhost:3333 --saida assets/screenshots --tema ambos \
  --rota /=inicio --esperar main
```

On Windows Git Bash, prefix it with `MSYS_NO_PATHCONV=1`. Secrets (passwords, tokens) go in environment variables, never in arguments.

## 📦 Install

```bash
npx skills add RafaelHDSV/public-skills --skill readme
```

**Requirements:** Node and Chrome (for the captures).

## 🗂️ What's in the folder

| Path | What for |
|---|---|
| [`SKILL.md`](SKILL.md) | The flow: gather, write, capture, mirror, check |
| [`references/`](references) | The `modelo.pt-BR.md` and `modelo.en.md` skeleton templates |
| [`scripts/`](scripts) | `capturar-telas.mjs` |

## ⚠️ Limits

- It does not write the project's internal documentation (`docs/`), and it does not create a brand.
- With no logo in the project it uses a text title and suggests [`logo`](../logo/README.en.md); it does not draw one.
- It does not commit or push the README.

## 🔗 Pairs with

- [`logo`](../logo/README.en.md): supplies the lockup at the top.
- [`branding`](../branding/README.en.md): defines the palette used in the badges.

## 📄 License

MIT (c) 2026 Rafael Vieira. See [LICENSE](../LICENSE).
