# AI Agent Integration

Corral-Lite is built to act as a fast, deterministic verification gate for AI coding agents such as **Antigravity**, **Cursor**, and **Claude Code**.

## Machine-Readable Context (`AGENTS.md` & `llms.txt`)

Corral-Lite ships repository-level agent instructions so coding assistants know how to run the verification gate before finishing a task:

- **`AGENTS.md`**: Documents the deterministic verification workflow and instructs agents to run `corral-lite check .` after modifying Python or Rust files and resolve any `BLOCKING` findings (`PY001`–`PY008`, `RS001`–`RS002`).
- **`llms.txt`**: Provides a concise, LLM-friendly summary of the CLI commands, output formats, and rule IDs for context-efficient ingestion.

## Configuring Coding Agents

### Antigravity / Cursor / Claude Code

Add a verification instruction to your project's `AGENTS.md`, `.cursorrules`, or `CLAUDE.md`:

```markdown
Before finalizing any Python or Rust change, run:
`corral-lite check .`
Fix all BLOCKING findings (exit code != 0) prior to reporting completion.
```

For structured agent parsing, run with JSON output or SARIF v2.1.0 output:

```bash
corral-lite check . --format json
corral-lite check . --format sarif
```

## GitHub Actions SARIF Upload

Integrate Corral-Lite into CI/CD and upload SARIF v2.1.0 results directly to **GitHub Code Scanning**:

```yaml
name: Corral-Lite Verification Gate

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  corral-lite:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
      contents: read
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install corral-lite
        run: pip install -e .

      - name: Run deterministic verification gate (SARIF)
        run: corral-lite check . --format sarif > corral-lite.sarif

      - name: Upload SARIF to GitHub Code Scanning
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: corral-lite.sarif
```

## See Also

- [[Home]]
- [[Rules-Reference]]
