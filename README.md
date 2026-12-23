# ToolShield Audit — GitHub Action

A free, deterministic security scanner for **agent/MCP rule files** and
**GitHub Actions workflows**. No sign-up required. Runs entirely on
GitHub-hosted runners using two open npm packages.

---

## What it checks

| Scanner | Files scanned | Findings |
|---------|--------------|----------|
| [`agent-rules-lint`](https://www.npmjs.com/package/agent-rules-lint) | `CLAUDE.md`, `.cursor/rules`, `.github/copilot-instructions.md`, `AGENTS.md`, and similar agent rule files | Prompt-injection patterns, secret/credential leaks, overly broad tool permissions |
| [`actions-audit`](https://www.npmjs.com/package/actions-audit) | `.github/workflows/*.yml` | Workflow injection via `${{ github.event.* }}`, excessive `permissions`, pinned-action hygiene, secret exposure |

Both scanners are **offline and deterministic** — no data leaves your runner.

---

## Quick start

```yaml
# .github/workflows/toolshield.yml
name: ToolShield Security Audit

on:
  push:
    branches: [main]
  pull_request:

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: lazarus426666/toolshield-audit-action@v1
        with:
          agent-rules-path: "."          # scan whole repo for rule files
          workflows-path: ".github/workflows"
          fail-on: "high"                # critical | high | none
```

### With SARIF artifact

```yaml
      - uses: lazarus426666/toolshield-audit-action@v1
        with:
          fail-on: "high"
          sarif-file: "toolshield"       # produces toolshield.agent.sarif + toolshield.actions.sarif
```

---

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `agent-rules-path` | `.` | File or directory to scan for agent rule files |
| `workflows-path` | `.github/workflows` | Directory containing workflow YAML files |
| `fail-on` | `high` | Minimum severity for non-zero exit: `critical`, `high`, or `none` |
| `sarif-file` | *(empty)* | Base path for SARIF output files; leave empty for text output |

---

## Run it locally (no CI needed)

```bash
# Scan agent/MCP rule files in the current directory
npx -y agent-rules-lint@1.1.8 . --format text --fail-on high

# Scan GitHub Actions workflows
npx -y actions-audit@1.1.6 .github/workflows --format text --fail-on high

# JSON output
npx -y agent-rules-lint@1.1.8 . --format json
npx -y actions-audit@1.1.6 .github/workflows --format json

# SARIF output (for IDE integration)
npx -y agent-rules-lint@1.1.8 . --format sarif > agent-rules.sarif
npx -y actions-audit@1.1.6 .github/workflows --format sarif > actions.sarif
```

---

## Free online scanner & paid deep-audit packs

- **Free scan (no sign-up):** <https://app.toolshield-audit.workers.dev/#free-scan>  
  Paste a workflow or rule file and get instant findings in the browser.

- **Deep audit packs (one-time purchase):**  
  <https://app.toolshield-audit.workers.dev/#pro>  
  | Pack | Price | What's included |
  |------|-------|-----------------|
  | Starter | $9 | Full repo scan report, PDF, 30-day re-scan |
  | Pro | $19 | Starter + remediation guidance, priority fixes |
  | Team | $49 | Pro × 5 repos, CI badge, Slack summary |

---

## License

MIT — see [LICENSE](LICENSE).
