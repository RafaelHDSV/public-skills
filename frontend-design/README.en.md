<p align="center">
  <strong>frontend-design</strong>
</p>

<p align="center">
  <strong>Screens with their own identity, anchored in a <code>docs/DESIGN.md</code>.</strong><br>
  For React, Tailwind and shadcn, without a generic template look or an "AI-made" feel.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-frontend--design-db2777">
  <img alt="Stack" src="https://img.shields.io/badge/React%20%C2%B7%20Tailwind%20%C2%B7%20shadcn-UI-06b6d4">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <a href="README.md">🇧🇷 Português</a> · 🇺🇸 English · <a href="../README.en.md">← Skill catalog</a>
</p>

## 🤔 The problem

Ask an agent for a screen and you get the same result as always: Inter, purple `#6366f1`, a gradient hero, three identical cards, stock shadcn. It works, but it does not look like it belongs to anyone.

**frontend-design** makes the agent decide the visual identity **before** coding, record the decision in `docs/DESIGN.md`, and only then derive the CSS from it.

## ✨ What only it guarantees

| | |
|---|---|
| 📄 **One visual source of truth** | `docs/DESIGN.md` rules; the code derives from it, never the reverse |
| 🚫 **Anti-generic self-critique** | Compares the plan against 7 "AI look" clusters and revises if it hits 2 or more without justification |
| ✍️ **One signature** | A single memorable element, justified by the product's domain |
| 🧱 **Customized shadcn** | Own variants and radius, instead of installing the component and stopping |
| 🗣️ **Interface copy as design** | The user's vocabulary, active voice, errors that guide the next action |

## 🧭 How it's used

1. **Give the brief**: product, audience and the screen's job. If any is missing, the skill pins it in one line each.
2. **Review** the `docs/DESIGN.md` (direction, anti-defaults, colour, typography, spacing, layout, signature, motion, components, code map).
3. **Receive** the code implemented from the tokens, with a visual check when the environment allows it.

Flow: `brief → DESIGN.md (draft) → anti-AI self-critique → code → screenshot → refine`.

### What goes in `docs/DESIGN.md`

Direction · Anti-defaults · Colour (4 to 8 named tokens) · Typography · Spacing and radius · Layout · Signature · Motion · Components · Code map.

## 📦 Install

```bash
npx skills add RafaelHDSV/public-skills --skill frontend-design
```

## 🗂️ What's in the folder

| Path | What for |
|---|---|
| [`SKILL.md`](SKILL.md) | The full contract: process, table of clichés, principles and stack integration |

## ⚠️ Limits

- It does not make brand guides or names: that is [`branding`](../branding/README.en.md). It does not draw marks: that is [`logo`](../logo/README.en.md).
- It does not audit a finished UI without changing it: that is [`ui-audit`](../ui-audit/README.en.md).
- It does not write a huge `DESIGN.md` for a single button; the scope is calibrated.

## 🔗 Pairs with

- [`ui-audit`](../ui-audit/README.en.md): audits the screen, and this skill implements the fixes.
- [`branding`](../branding/README.en.md): supplies the tokens that become `DESIGN.md`.

## 📄 License

MIT (c) 2026 Rafael Vieira. See [LICENSE](../LICENSE).
