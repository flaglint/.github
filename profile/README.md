<p align="center">
  <img src="https://flaglint.dev/assets/logo.png" alt="FlagLint" width="360" />
</p>

<p align="center">
  <strong>Flag debt governance for engineering teams.</strong>
</p>

<p align="center">
  <a href="https://flaglint.dev/docs/">Docs</a> ·
  <a href="https://flaglint.dev/docs/quickstart">Quickstart</a> ·
  <a href="https://flaglint.dev/blog/">Blog</a> ·
  <a href="https://github.com/flaglint/flaglint-js/issues">Issues</a>
</p>

---

## Welcome to FlagLint 👋

FlagLint is a free, open-source static analysis CLI that makes LaunchDarkly SDK usage **visible, measurable, and safer to migrate to OpenFeature**. No API key. Runs entirely in your local checkout.

```bash
npx flaglint audit ./src
```

```
✓ Audit complete: 13 unique flags across 19 call sites — 3 high risk, 10 medium risk

Migration readiness: 53/100 · moderate
10 of 19 call sites safely automatable · 9 require manual review
```

---

## Language SDKs

| Language | Repo | Status | Install |
|----------|------|--------|---------|
| JavaScript / TypeScript | [flaglint-js](https://github.com/flaglint/flaglint-js) | ✅ Stable | `npm install -g flaglint` |
| Go | [flaglint-go](https://github.com/flaglint/flaglint-go) | 🧪 Early access | `brew install flaglint/tap/flaglint-go` |

---

## What FlagLint does

| Command | What it does |
|---------|-------------|
| `flaglint audit` | Risk-ranked flag debt report with readiness score |
| `flaglint scan` | Structured flag usage inventory (JSON / Markdown / HTML / SARIF) |
| `flaglint migrate` | Safe OpenFeature migration plan with `--dry-run` and `--apply` |
| `flaglint validate` | CI enforcement gate — exits 1 if direct LD calls found |

---

## Getting involved

- 📖 Read the [docs](https://flaglint.dev/docs/)
- 🐛 Open an issue — [flaglint-js](https://github.com/flaglint/flaglint-js/issues) or [flaglint-go](https://github.com/flaglint/flaglint-go/issues)
- 🤝 Contribute — [flaglint-js](https://github.com/flaglint/flaglint-js/blob/main/CONTRIBUTING.md) or [flaglint-go](https://github.com/flaglint/flaglint-go/blob/main/CONTRIBUTING.md)
- 🔒 Report security issues via the [security policy](https://github.com/flaglint/flaglint-js/blob/main/SECURITY.md)

---

## Repositories

| Repo | Description |
|------|-------------|
| [flaglint-js](https://github.com/flaglint/flaglint-js) | JavaScript / TypeScript CLI |
| [flaglint-go](https://github.com/flaglint/flaglint-go) | Go CLI |
| [flaglint.dev](https://github.com/flaglint/flaglint.dev) | Website and documentation |
