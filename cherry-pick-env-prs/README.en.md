<p align="center">
  <strong>cherry-pick-env-prs</strong>
</p>

<p align="center">
  <strong>Takes an already merged PR from main to the environment branches, without pollution.</strong><br>
  Cherry-pick with <code>-m 1</code>, draft PRs and, if you ask, a divergence analysis against main.
</p>

<p align="center">
  <img alt="Skill" src="https://img.shields.io/badge/skill-cherry--pick--env--prs-ef4444">
  <img alt="Git" src="https://img.shields.io/badge/git-cherry--pick%20%2Dm%201-F05032?logo=git&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <a href="README.md">🇧🇷 Português</a> · 🇺🇸 English · <a href="../README.en.md">← Skill catalog</a>
</p>

## 🤔 The problem

Porting a PR from `main` to `production`, `staging` and the like looks mechanical, but it is where junk gets in: a conflict resolved with the wrong block drags in code from other PRs or erases what the environment branch already had. The PR passes review because the diff looks plausible.

**cherry-pick-env-prs** ports to one environment branch at a time, keeps only the original PR's delta, and checks the result.

## ✨ What only it guarantees

| | |
|---|---|
| 🌿 **One phase to port, another to analyze** | Phase A opens the PRs; Phase B only reads and writes a markdown report |
| 🧼 **Anti-pollution** | After resolving a conflict it compares the diff with the base and removes hunks that are not from the original PR |
| 📝 **Draft by default** | PRs open as drafts, with the repository's template and an origin line, `cherry-pick of #N` |
| 🔐 **Explicit authorization** | Push and `gh pr create` only if you asked to open the PRs; analysis never writes to GitHub |
| ❓ **No invented list** | Environment branches are per repository: if you did not say, it asks |

## 🧭 How it's used

1. **Provide** the merged PR and the repository's environment branches.
2. **The skill ports** one at a time:

```text
git checkout -B <environment> origin/<environment>
git checkout -b <new-branch>
git cherry-pick <mergeSha> -m 1
git push -u origin HEAD
gh pr create --draft --base <environment> ...
```

3. **You receive** a table: repository, environment, branch, draft URL, and whether the cherry-pick was clean or had a resolved conflict.
4. **Optional:** ask "compare with main" for Phase B, with each difference classified as necessary, adaptation, cosmetic or **pollution**.

Default conventions: branch `{issue}-{slug}---{environment}`, title `[{issue}] {summary} - {environment}`.

## 📦 Install

```bash
npx skills add RafaelHDSV/public-skills --skill cherry-pick-env-prs
```

**Requirements:** `git` and an authenticated `gh`.

## 🗂️ What's in the folder

| Path | What for |
|---|---|
| [`SKILL.md`](SKILL.md) | Authorization, Phase A (port), conflict handling and Phase B (divergence) |
| [`reference.md`](reference.md) | Why `-m 1`, the anti-pollution checklist and PowerShell tips |

## ⚠️ Limits

- It never merges, approves, comments or adds reviewers without an explicit request.
- Phase B is not a code review; for that use [`pr-review`](../pr-review/README.en.md).

## 🔗 Pairs with

- [`pr-review`](../pr-review/README.en.md): reviewing one of the ported PRs.

## 📄 License

MIT (c) 2026 Rafael Vieira. See [LICENSE](../LICENSE).
