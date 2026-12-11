<p align="center">
  <strong>daily-standup</strong>
</p>

<p align="center">
  <strong>A team standup ready for the board, in two bullets per person.</strong><br>
  The date, every name, each card linked once and a 2000-character limit.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-daily--standup-10b981">
  <img alt="Limit" src="https://img.shields.io/badge/limit-2000%20characters-informational">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <a href="README.md">🇧🇷 Português</a> · 🇺🇸 English · <a href="../README.en.md">← Skill catalog</a>
</p>

## 🤔 The problem

Turning each person's draft into a single text for Discord or the board is repetitive and full of traps: forgetting someone, blowing the character limit, inventing a card number, or linking the same card three times.

**daily-standup** formats the team's draft into a paste-ready block, and learns from the text the board actually published.

## ✨ What only it guarantees

| | |
|---|---|
| 👥 **Nobody left out** | Everyone in the draft is included, in the draft's order, each with exactly 2 bullets (done and plan) |
| 🔗 **Card resolved, never invented** | Looks up the official title in `references/issues.md` and, if missing, in the repository search; unresolved, it writes short text with no `#NNNN` |
| ✂️ **Character budget** | At most 2000 (the Discord limit); if over, it trims the done bullet first, never a person |
| 🧠 **Team memory** | When you return the published text, the skill updates issues, patterns and examples |
| 📋 **Only the block** | The output is the board markdown, with no preamble or commentary |

## 🧭 How it's used

1. **Paste** each person's draft and, if you have one, the team's issue repository.
2. **Receive** the formatted daily:

```markdown
*26/06/2026*
**ana**
- In the morning she closed [Header adjustment](https://github.com/example/board/issues/120). In the afternoon she started [Inactivity lock](https://github.com/example/board/issues/121)
- Today she will stay on the same card

**bruno**
- He opened the [Presentation PDF](https://github.com/example/board/issues/118) PRs for `production`
- Today he will continue on **Presentation PDF** and wait for the test in `production`
```

3. **Publish** and then return the final text so the skill can learn.

Names, titles and numbers above are only a sample of the format. The output language follows the draft's.

### Format rules

- First line: `*DD/MM/YYYY*`.
- The first mention of a card is a link; repeats are the short title in **bold** only.
- People named inside a bullet are in italics; repositories and environments, in backticks.
- No semicolons. An absence becomes a blockquote (`>`) right before the name.

## 📦 Install

```bash
npx skills add RafaelHDSV/public-skills --skill daily-standup
```

## 🗂️ What's in the folder

| Path | What for |
|---|---|
| [`SKILL.md`](SKILL.md) | Mandatory workflow, output checklist and format |
| [`references/issues.md`](references/issues.md) | Official card title → number |
| [`references/patterns.md`](references/patterns.md) | Phrasing the board kept or cut |
| [`references/examples.md`](references/examples.md) | Published dailies, newest last |

The three reference files **start empty**: they are your team's memory and grow with each published daily.

## 📄 License

MIT (c) 2026 Rafael Vieira. See [LICENSE](../LICENSE).
