<p align="center">
  <strong>branding</strong>
</p>

<p align="center">
  <strong>An interactive brand guide in a single HTML file: name, palette, type, voice and logo.</strong><br>
  Names with real availability signals, actual SVG marks and an example product screen.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-branding-7c3aed">
  <img alt="Requires" src="https://img.shields.io/badge/requires-logo-2563eb">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <a href="README.md">🇧🇷 Português</a> · 🇺🇸 English · <a href="../README.en.md">← Skill catalog</a>
</p>

## 🤔 The problem

Product identity often ends up as a PDF of adjectives: a name picked without checking it is free, a palette with no contrast test, a "logo" that is only a prompt. When someone goes to implement it, nothing in it decides anything for them.

**branding** produces a single artifact, `docs/BRAND.html`, that opens in the browser and shows the brand at work, plus the real SVG files in `assets/logos/`.

## ✨ What only it guarantees

| | |
|---|---|
| 🏷️ **A name with evidence** | 4 candidates, one per quadrant (generic/coined, product language/English), each checked on domain, GitHub and npm |
| 🎨 **Contrast as a gate** | `check-contrast.mjs` must exit 0 in both themes; its output never goes into the page |
| 🖼️ **Logo proven, not displayed** | The logo section is a proof sheet: clicking an alternative promotes it through every test |
| 🗣️ **Concrete voice** | A lexicon and three real microcopies, not adjectives |
| 🧪 **Example screen with an archetype** | Names the product's core job and picks one of 16 archetypes, with a justification |
| 🔁 **Live rename** | Picking a candidate renames the title, lockups, tables and prose; the symbol stays |

## 🧭 How it's used

1. **Describe** the new idea (flow A, greenfield) or point at an existing repository or site (flow B, evolve).
2. **Decide** positioning, name and visual direction; the skill calls [`logo`](../logo/README.en.md) to produce the marks.
3. **Open** the generated `docs/BRAND.html`, in light and dark themes.
4. **Hand off** the `:root` tokens to `docs/DESIGN.md` when you go to implement.

| Situation | Flow |
|---|---|
| New product, a loose idea | **A — Greenfield**: positioning → name → direction → colour and type → logos → voice → example screen → shell |
| A repository with a UI to audit or redo | **B — Evolve**: inventory → audit → scope → improve |
| Marks only | Use [`logo`](../logo/README.en.md) directly |
| Tweaking one button colour | Neither; that is UI work |

## 📦 Install

```bash
npx skills add RafaelHDSV/public-skills --skill logo
npx skills add RafaelHDSV/public-skills --skill branding
```

**Install `logo` too.** Without it the skill stops and asks you to install it, instead of delivering a logo brief with no SVG.

**Network:** the name check queries `rdap.org`, `api.github.com`, `registry.npmjs.org` and the home page of registered domains; the guide loads fonts from Google Fonts. No credentials.

## 🗂️ What's in the folder

| Path | What for |
|---|---|
| [`SKILL.md`](SKILL.md) | The contract the agent follows |
| [`references/`](references) | Flows A and B, name validation, voice section, example screen, logo proof sheet, anti-generic checks and the HTML template |
| [`scripts/`](scripts) | `check-name.mjs` (availability) and `check-contrast.mjs` (WCAG in both themes) |

## ⚠️ Limits

- Trademarks: the skill flags obvious conflicts and links the registry, with **no legal clearance**.
- A markdown-only guide is not delivered unless you ask for one.
- It never writes "signal not verified": a row with no real check becomes a gap with a manual link.

## 🔗 Pairs with

- [`logo`](../logo/README.en.md): required, draws the marks.
- [`frontend-design`](../frontend-design/README.en.md): implements the UI from the guide's tokens.
- [`readme`](../readme/README.en.md): uses the lockup in the project README.

## 📄 License

MIT (c) 2026 Rafael Vieira. See [LICENSE](../LICENSE).
