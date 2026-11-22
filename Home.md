# Corral-Lite

**Corral-Lite** is an open-source (Apache-2.0), zero-dependency deterministic AST and pattern static verification gate for AI-generated Python and Rust code.

Designed for fast local checks and CI/CD pipelines, Corral-Lite runs deterministically across Python (`PY001`–`PY008`) and Rust (`RS001`–`RS002`) source files and emits terminal, JSON, or SARIF v2.1.0 diagnostics.

## Quickstart

```bash
git clone https://github.com/NatthaphongY/corral-lite.git
cd corral-lite
pip install -e .
```

Run the verification gate against your project:

```bash
corral-lite check .
```

Emit SARIF v2.1.0 results for CI/CD and GitHub Code Scanning:

```bash
corral-lite check . --format sarif
```

## Documentation

- [[Rules-Reference]] — Complete table of the 10 built-in Python and Rust rules (`PY001`–`PY008`, `RS001`–`RS002`).
- [[AI-Agent-Integration]] — Using `AGENTS.md`, `llms.txt`, AI coding agents (Antigravity, Cursor, Claude Code), and GitHub Actions SARIF uploads.
