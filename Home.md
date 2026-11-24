# Corral-Lite (v0.4.0)

**Corral-Lite** is an open-source (Apache-2.0), zero-dependency deterministic AST and pattern static verification gate for AI-generated code and repository configurations.

Designed for fast local checks, pre-commit hooks, and CI/CD pipelines, Corral-Lite v0.4.0 runs **19 deterministic rules** across **Python, Rust, Go, TypeScript/JavaScript, AI agent configs (`.cursorrules`, `.claude/settings.local.json`), `package.json`, `Dockerfile`, and Shell scripts**, emitting terminal, JSON, or SARIF v2.1.0 diagnostics.

## Quickstart

```bash
git clone https://github.com/NatthaphongY/corral-lite.git
cd corral-lite
pip install -e .
corral-lite --version
```

Run the verification gate against your project:

```bash
corral-lite check .
```

Emit JSON or SARIF v2.1.0 results for CI/CD and GitHub Code Scanning:

```bash
corral-lite check . --format json
corral-lite check . --format sarif
```

## Pre-commit Setup

Use `.pre-commit-hooks.yaml` to run `corral-lite` automatically before every commit. Add to your `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/NatthaphongY/corral-lite
    rev: v0.4.0
    hooks:
      - id: corral-lite
```

## Documentation

- [[Rules-Reference]] — Complete table of all 19 built-in rules (`PY001`–`PY010`, `RS001`–`RS003`, `GO001`, `TS001`, `AGT001`, `DEPS001`, `DK001`, `SH001`).
- [[AI-Agent-Integration]] — Using `AGENTS.md`, `llms.txt` (`Finding` schema, `--format json` keys, scope & exit codes), `.pre-commit-hooks.yaml`, and `examples/github-action-sarif.yml`.