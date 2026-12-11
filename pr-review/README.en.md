<p align="center">
  <strong>pr-review</strong>
</p>

<p align="center">
  <strong>Pull Request review as local markdown. The decision on GitHub stays yours.</strong><br>
  One file per PR, findings with citations and, only with <code>--comment</code>, a pending review that you submit yourself.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-pr--review-6366f1">
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-read--only-informational?logo=github&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <a href="README.md">🇧🇷 Português</a> · 🇺🇸 English · <a href="../README.en.md">← Skill catalog</a>
</p>

## 🤔 The problem

An agent reviewing a PR carries two risks: burning tokens re-analyzing the same code every time and, worse, approving, requesting changes or commenting in your name. A "looks good" from the analysis must not turn into a verdict on GitHub.

**pr-review** analyzes and writes to `.reviews/`. The preliminary verdict is for you; approving, requesting changes, submitting or merging **never** happens.

## ✨ What only it guarantees

| | |
|---|---|
| 🔒 **Read-only lock** | It does not approve, request changes, submit a review, merge, or send `event` in any value |
| 📄 **One file per PR** | `.reviews/<date>-<repo>-pr-<N>.md`, updated in place on each new round, with history |
| ♻️ **No pointless re-analysis** | Stores the `Head SHA`; if the tip has not moved, it reuses the artifact (unless `--force`) |
| 💬 **Pending review, optional** | With `--comment` in this prompt, it publishes the verified findings as a **pending** review, visible only to you, and you decide whether to submit |
| 🧪 **HML → production parity** | A PR on a productive branch is checked against the staging sibling PRs you approved (line coverage ≥ 90% narrows the review to the orphan lines) |
| 🗑️ **Scrutiny of removed code** | Deleted code is examined for provenance, age and originating PR |

## 🧭 How it's used

The three flows:

| Flow | When | Target |
|---|---|---|
| **A** | The prompt carries one or more PR URLs, or `owner/repo#N` | Only those PRs |
| **B** | The skill is cited without a PR | Every open PR with `review-requested:@me` |
| **C** | `self-review`, `calibration` | Compares your published reviews with the local artifacts and writes calibration into the skill itself |

Example (Flow A):

```text
skill pr-review

## Review requested
- **PR:** https://github.com/example/api/pull/4821
- **Focus:** business rules and tests
```

Result: `.reviews/<date>-api-pr-4821.md`. Nothing is published to GitHub.

Useful flags: `--force` (re-analyze), `--comment` (pending review), `--hml 9029,9116` (sets the sibling PRs by hand).

## 📦 Install

```bash
npx skills add RafaelHDSV/public-skills --skill pr-review
```

**Requirements:** `git` and an authenticated `gh`; Node for the helper scripts. Allowed tools: `Read, Write, Edit, Grep, Glob, Bash`.

## 🗂️ What's in the folder

| Path | What for |
|---|---|
| [`SKILL.md`](SKILL.md) | The contract: locks, flow routing, single artifact and early exit |
| [`references/`](references) | Artifact format, technical checklist, HML parity, publishing the pending review, calibration and examples |
| [`scripts/`](scripts) | `post-pending-review.mjs` (no code path that emits `event`), `diff-coverage.mjs`, `collect-reviews.mjs`, `build-calibration.mjs` |
| [`tests/`](tests) | Pressure and regression scenarios for the behaviour |
| [`calibration/`](calibration) | Flow C's accumulated profile |

## 🔗 Pairs with

- [`cherry-pick-env-prs`](../cherry-pick-env-prs/README.en.md): reviewing the PRs it ported.
- [`ui-audit`](../ui-audit/README.en.md): the visual side of a delivery.

## 📄 License

MIT (c) 2026 Rafael Vieira. See [LICENSE](../LICENSE).
