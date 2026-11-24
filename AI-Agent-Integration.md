# AI Agent Integration

Corral-Lite `v0.4.0` is built as a fast, zero-dependency deterministic verification gate for AI coding agents such as **Antigravity**, **Cursor**, and **Claude Code**.

## Machine-Readable Context (`AGENTS.md` & `llms.txt`)

Corral-Lite ships repository-level context files so coding assistants can run the gate and parse structured findings deterministically:

- **`AGENTS.md`**: Documents the verification workflow and instructs agents to run `corral-lite check .` after modifying code or repository configs and resolve all `BLOCKING` findings (`PY001`–`PY010`, `RS001`–`RS003`, `GO001`, `TS001`, `AGT001`).
- **`llms.txt`**: Upgraded in `v0.4.0` with a concise, context-efficient specification covering:
  - **`Finding` Schema & Attributes**: `rule_id`, `severity` (`BLOCKING` / `ADVISORY`), `file`, `line`, `message`, and remediation context.
  - **`--format json` Output Schema**: Structured JSON keys (`version`, `files_scanned`, `blocking_count`, `advisory_count`, `findings`) for deterministic machine parsing.
  - **v0.4.0 Scope & Exit Codes**: Supported languages and configuration surfaces (19 rules across Python, Rust, Go, TypeScript/JS, `.cursorrules` / `.claude/settings.local.json`, `package.json`, `Dockerfile`, and Shell scripts) plus exit code semantics (`0` when clean or advisory-only; `1` when any `BLOCKING` finding is present).

## Configuring Coding Agents

Add a verification instruction to your project's `AGENTS.md`, `.cursorrules`, or `CLAUDE.md`:

```markdown
Before finalizing any code or configuration change, run:
`corral-lite check . --format json`
Fix all BLOCKING findings before completing the task.
```

> **Tip:** Rule `AGT001` also guards `.cursorrules` and `.claude/settings.local.json` against hardcoded API tokens and wildcard permissions.

## Pre-commit Integration (`.pre-commit-hooks.yaml`)

Corral-Lite includes a plug-and-play `.pre-commit-hooks.yaml` manifest. Add it to your repository's `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/NatthaphongY/corral-lite
    rev: v0.4.0
    hooks:
      - id: corral-lite
```

## GitHub Actions & SARIF (`examples/github-action-sarif.yml`)

Use the reference workflow in `examples/github-action-sarif.yml` to run `corral-lite check . --format sarif` in CI and upload SARIF v2.1.0 diagnostics to GitHub Code Scanning:

```yaml
name: Corral-Lite Gate
on: [push, pull_request]
jobs:
  verify:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install .
      - run: corral-lite check . --format sarif > results.sarif
      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: results.sarif
```