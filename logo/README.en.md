<p align="center">
  <strong>logo</strong>
</p>

<p align="center">
  <strong>SVG marks, favicon and wordmark from a short brief.</strong><br>
  A set of at least 6 hand-authored SVG marks, with a look gate and a wordmark set in real type, never drawn letters.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-logo-2563eb">
  <img alt="Scripts" src="https://img.shields.io/badge/scripts-Node%20stdlib-339933?logo=nodedotjs&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <a href="README.md">🇧🇷 Português</a> · 🇺🇸 English · <a href="../README.en.md">← Skill catalog</a>
</p>

## 🤔 The problem

Asking an agent to "make a logo" usually gets you a generic mark, redrawn three times in the same shape, or a wordmark whose letters come out wrong. No geometric checker notices, because no check reads a letter or a meaning.

**logo** replaces the competition between generators with a path built on a **concept**: a strategy you approve, authored SVG marks, a mandatory look at the result, and only then the final files.

## ✨ What only it guarantees

| | |
|---|---|
| 🎯 **Concept before drawing** | A strategy and 4 proposed directions; nothing is drawn until you approve the directions |
| 🧩 **A set, not one mark** | At least 6 marks across 3 silhouette families, each with its own route to the referent |
| 👀 **Look gate** | A contact sheet is rendered and the PNG is opened and looked at before any score counts |
| 🔤 **Real wordmark** | The lockup uses real type (a woff2 subset), never hand-drawn letters |
| 📦 **Consumable output** | `handoff.yaml` describes the recommended mark, alternatives and lockups for other skills to read |

## 🧭 How it's used

1. **Ask** for the mark by citing the skill: `/logo strategy` to start, or describe the product in one sentence.
2. **Approve** the directions (`approved directions A B C`) after the strategy workshop.
3. **Approve** the master (`approved master`) after seeing the contact sheet, the critic and the verifier.
4. **Receive** the set: marks, favicon, light and dark lockups and `handoff.yaml`.

### Modes

| Mode | Trigger | Delivers |
|---|---|---|
| `strategy` | `/logo strategy`, or `/logo` with no strategy yet | `strategy.yaml` and `logo-directions.md`, then a stop |
| `brief` | `/logo brief` | `mark-brief.md` (requires an approved strategy) |
| `roundtable` | `/logo roundtable` (optional) | A grid from image providers as a mood board |
| `master` | default continuation | Authored set, look, critic, verifier |
| `expand` | after the master is approved | Favicon, lockups and `handoff.yaml` |

With `--no-stop` the agent stands in for the human at the two stops. No step is skipped: the contact sheet, the critic and the verifier stay mandatory, and the result is marked `auto_approved` for human review.

## 📂 What the skill delivers

```text
<logo-dir>/
  strategy.yaml  logo-directions.md  mark-brief.md
  logo-v<N>-<family>.svg       ≥ 6 marks, ≥ 3 silhouette families
  favicon.svg
  logo-lockup.svg + logo-lockup-light.svg
  logo-critic.md  handoff.yaml
  contact-sheet.png  preview.png
```

## 📦 Install

```bash
npx skills add RafaelHDSV/public-skills --skill logo
```

Without GitHub, copy this folder to `~/.claude/skills/` or `~/.cursor/skills/`.

**Requirements:** Node (standard library only, no `npm install`). Chrome is optional; without it the scripts write the HTML and ask you to open it. Network only for the lockup, which downloads a font subset from Google Fonts. No credentials.

## 🗂️ What's in the folder

| Path | What for |
|---|---|
| [`SKILL.md`](SKILL.md) | The contract the agent follows |
| [`references/`](references) | Critic, mark construction, wordmark, mark proof, failure atlas and templates |
| [`scripts/`](scripts) | `render-contact-sheet`, `make-lockup`, `verify-logo`, `render-preview`, `stranger-prompt`, `write-handoff` |
| [`templates/`](templates) | Roundtable templates |
| [`calibration/`](calibration) | The critic's calibration profile |

## 🔗 Pairs with

- [`branding`](../branding/README.en.md): a brand guide that **requires** this skill and reads only `handoff.yaml`.
- [`readme`](../readme/README.en.md): uses the lockup at the top of a README.

## 📄 License

MIT (c) 2026 Rafael Vieira. See [LICENSE](../LICENSE).
