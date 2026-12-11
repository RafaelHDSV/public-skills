<p align="center">
  <strong>ui-audit</strong>
</p>

<p align="center">
  <strong>The strict UI/UX review before anyone says "it's almost ready".</strong><br>
  Opens the app in Chrome in light and dark, measures, looks at every capture and delivers a prioritized report. It changes nothing.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-ui--audit-f59e0b">
  <img alt="Mode" src="https://img.shields.io/badge/mode-read--only-informational">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <a href="README.md">🇧🇷 Português</a> · 🇺🇸 English · <a href="../README.en.md">← Skill catalog</a>
</p>

## 🤔 The problem

Interface review is often opinion without proof: "the font is small", "the contrast is bad". Or it is an automatic list of 70 items nobody fixes, produced without looking at the screen.

**ui-audit** demands both: **measure and see**. Every visual finding cites the PNG that shows it, and a measurement only becomes a finding after someone has opened the capture.

## ✨ What only it guarantees

| | |
|---|---|
| 👁️ **No screen seen, no finding** | Every visual finding points at the capture that proves it |
| 📏 **Measurement as evidence** | Text size, contrast, alignment, touch targets and overflow, in a per-route `medidas.json` |
| 🌗 **Light and dark, desktop and phone** | 1440 and 390 widths in both themes; warns when the app ignored the requested theme |
| 🎯 **A prioritized report** | High, medium and low severity, with at most 25 findings; the rest goes to a grouped backlog |
| 🔒 **Read-only** | It does not change code, commit or comment on issues; fixes belong to [`frontend-design`](../frontend-design/README.en.md) |
| 📂 **One file per run** | It never overwrites the previous audit, which is the baseline for "did it get better" |

## 🧭 How it's used

1. **Ask** with "ui-audit", "auditoria de UI" or "review the interface before publishing".
2. **The skill starts the app** on its own ports (without touching your `yarn dev`) or uses the URL you give.
3. **It captures and measures** each route across themes and widths, and opens every PNG.
4. **You receive** a report at `.reviews/<date>-<repo>-ui-audit.md`, with captures in `.reviews/ui-audit/`. The chat gets only the path, the count per severity and the top three findings.

### Severity

| Level | Means |
|---|---|
| **high** | Blocks use or reading: 11–12 px text in a dense table, contrast that fails on the main flow, a theme that renders the other theme's surface, content cut off on phone |
| **medium** | Gets in the way: controls side by side at different heights, a 30 px touch target |
| **low** | Refinement: microcopy that changes between screens, a skipped heading level |

## 📦 Install

```bash
npx skills add RafaelHDSV/public-skills --skill ui-audit
```

**Requirements:** Node and Chrome. If a login is needed, the test password goes in an environment variable, and the project's `.env` is never read.

## 🗂️ What's in the folder

| Path | What for |
|---|---|
| [`SKILL.md`](SKILL.md) | The contract: locks, flow, severity and anti-patterns |
| [`references/`](references) | Checklist per dimension, browser walkthrough, report template and market references |
| [`scripts/`](scripts) | `auditar-telas.mjs` (capture and measurement) with tests and a fixture |

## 🔗 Pairs with

- [`frontend-design`](../frontend-design/README.en.md): implements the fixes the report points to.
- [`pr-review`](../pr-review/README.en.md): code review of a PR, a different scope.

## 📄 License

MIT (c) 2026 Rafael Vieira. See [LICENSE](../LICENSE).
