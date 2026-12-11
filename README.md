<p align="center">
  <strong>public-skills</strong>
</p>

<p align="center">
  <strong>Skills de agente prontas para instalar, cada uma com seu próprio README.</strong><br>
  Marca, UI, README, auditoria, standup, cherry-pick de ambiente e review de PR, com contratos explícitos do que o agente pode e não pode fazer.
</p>

<p align="center">
  <img alt="Skills" src="https://img.shields.io/badge/skills-8-2563eb">
  <img alt="Formato" src="https://img.shields.io/badge/formato-SKILL.md-7c3aed">
  <img alt="Instalação" src="https://img.shields.io/badge/npx-skills%20add-cb3837?logo=npm&logoColor=white">
  <img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-green">
</p>

<p align="center">
  🇧🇷 Português · <a href="README.en.md">🇺🇸 English</a>
</p>

## 🤔 O problema

Repetir o mesmo briefing de logo, review ou standup em todo chat desperdiça contexto, e o resultado varia a cada vez. **public-skills** empacota esses briefings como skills: um `SKILL.md` com o contrato, referências e scripts, instaláveis com um comando.

Cada skill é uma pasta autocontida. Abra a pasta e o README dela mostra, sem ler código, o que ela faz, como se usa e o que ela se recusa a fazer.

## 🧩 As skills

Clique no nome para abrir o README da skill (cada pasta tem também um espelho `README.en.md`).

| Skill | Em uma frase | Combina com |
|---|---|---|
| [**logo**](logo) | Marcas SVG, favicon e wordmark a partir de um brief curto, com portão de olhar | `branding`, `readme` |
| [**branding**](branding) | Guia de marca interativo em `docs/BRAND.html`: nome, paleta, tipo, voz | `logo` (obrigatória) |
| [**frontend-design**](frontend-design) | Telas com identidade própria, ancoradas em `docs/DESIGN.md` | `ui-audit`, `branding` |
| [**readme**](readme) | README.md + README.en.md vendáveis, com telas capturadas por script | `logo` |
| [**ui-audit**](ui-audit) | Auditoria de UI/UX em claro e escuro, medida e vista, só leitura | `frontend-design` |
| [**daily-standup**](daily-standup) | Standup curto, todos os nomes, cards linkados, até 2000 caracteres | |
| [**cherry-pick-env-prs**](cherry-pick-env-prs) | Porta PR mergeado para branches de ambiente sem poluição | `pr-review` |
| [**pr-review**](pr-review) | Review em markdown local; GitHub só com `--comment`, e só como pendente | `cherry-pick-env-prs` |

## 📦 Instalar

```bash
npx skills add RafaelHDSV/public-skills --skill <nome>
```

Por exemplo, `--skill logo`. Instale `logo` junto com `branding`; `readme` combina com `logo` (lockup) e `ui-audit` com `frontend-design` (auditar, depois corrigir).

Sem GitHub, aponte o agente a esta pasta ou copie a pasta da skill para `~/.claude/skills/` ou `~/.cursor/skills/`.

## 🧭 Como funciona

```text
npx skills add RafaelHDSV/public-skills --skill <nome>
        ↓
SKILL.md + references/ (+ scripts) no diretório de skills do agente
        ↓
O prompt cita a skill  →  o agente segue o contrato
```

## 📐 Posicionamento

| public-skills é | public-skills não é |
|---|---|
| Pacote instalável de skills | Conjunto de rules privadas de um time |
| Contratos explícitos (ex.: `pr-review` é somente leitura) | Agente que aprova ou faz merge de PR |
| Uma pasta, uma skill | Monólito de prompts |

## 🤝 Contribuir

[`CONTRIBUTING.md`](CONTRIBUTING.md) · [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) · [`CHANGELOG.md`](CHANGELOG.md)

## 📄 Licença

MIT (c) 2026 Rafael Vieira. Veja [LICENSE](LICENSE).
