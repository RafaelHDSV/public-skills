<p align="center">
  <strong>public-skills</strong>
</p>

<p align="center">
  <strong>Ready-to-install agent skills, each with its own README.</strong><br>
  Branding, UI, README, audits, standup, environment cherry-picks and PR review, with explicit contracts for what the agent may and may not do.
</p>

<p align="center">
  <img alt="Skills" src="https://img.shields.io/badge/skills-8-2563eb">
  <img alt="Format" src="https://img.shields.io/badge/format-SKILL.md-7c3aed">
  <img alt="Install" src="https://img.shields.io/badge/npx-skills%20add-cb3837?logo=npm&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <a href="README.md">🇧🇷 Português</a> · 🇺🇸 English
</p>

## 🤔 The problem

Repeating the same logo, review or standup briefing in every chat wastes context, and the result changes each time. **public-skills** packages those briefings as skills: a `SKILL.md` with the contract, references and scripts, installable with one command.

Each skill is a self-contained folder. Open it and its README shows, without reading code, what it does, how to use it and what it refuses to do.

## 🧩 The skills

Click a name to open that skill's README. Each skill folder has a `README.md` (pt-BR) and a `README.en.md` mirror.

| Skill | In one sentence | Pairs with |
|---|---|---|
| [**logo**](logo) | SVG marks, favicon and wordmark from a short brief, with a look gate | `branding`, `readme` |
| [**branding**](branding) | Interactive brand guide in `docs/BRAND.html`: name, palette, type, voice | `logo` (required) |
| [**frontend-design**](frontend-design) | Screens with their own identity, anchored in `docs/DESIGN.md` | `ui-audit`, `branding` |
| [**readme**](readme) | Sellable README.md + README.en.md, with screens captured by script | `logo` |
| [**ui-audit**](ui-audit) | UI/UX audit in light and dark, measured and seen, read-only | `frontend-design` |
| [**daily-standup**](daily-standup) | Short standup, every name, linked cards, up to 2000 characters | |
| [**cherry-pick-env-prs**](cherry-pick-env-prs) | Ports a merged PR to environment branches without pollution | `pr-review` |
| [**pr-review**](pr-review) | Review as local markdown; GitHub only with `--comment`, and only as pending | `cherry-pick-env-prs` |

## 📦 Install

```bash
npx skills add RafaelHDSV/public-skills --skill <name>
```

For example, `--skill logo`. Install `logo` together with `branding`; `readme` pairs with `logo` (lockup) and `ui-audit` with `frontend-design` (audit, then fix).

Without GitHub, point the agent at this folder or copy the skill folder to `~/.claude/skills/` or `~/.cursor/skills/`.

## 🧭 How it works

```text
npx skills add RafaelHDSV/public-skills --skill <name>
        ↓
SKILL.md + references/ (+ scripts) in the agent's skills directory
        ↓
The prompt cites the skill  →  the agent follows the contract
```

## 📐 Positioning

| public-skills is | public-skills is not |
|---|---|
| An installable skill package | A set of a team's private rules |
| Explicit contracts (e.g. `pr-review` is read-only) | An agent that approves or merges PRs |
| One folder, one skill | A monolith of prompts |

## 🤝 Contributing

[`CONTRIBUTING.md`](CONTRIBUTING.md) · [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) · [`CHANGELOG.md`](CHANGELOG.md)

## 📄 License

MIT (c) 2026 Rafael Vieira. See [LICENSE](LICENSE).
