# Rules Reference

Corral-Lite `v0.4.0` includes **19 deterministic static verification rules** across Python, Rust, Go, TypeScript/JavaScript, AI agent configs, `package.json`, `Dockerfile`, and Shell scripts.

## Summary Table

| Rule ID | Language / Surface | Severity | Description |
| :--- | :--- | :--- | :--- |
| `PY001` | Python | `BLOCKING` | Bare or broad exception swallowed with `pass` |
| `PY002` | Python | `BLOCKING` | Mutable default argument in function definition |
| `PY003` | Python | `BLOCKING` | Invocation of dynamic code execution (`eval` or `exec`) |
| `PY004` | Python | `ADVISORY` | Wildcard import (`from module import *`) |
| `PY005` | Python | `ADVISORY` | Unguarded `json.loads()` outside `try-except` |
| `PY006` | Python | `BLOCKING` | `subprocess` invocation with `shell=True` |
| `PY007` | Python | `BLOCKING` | `assert` statement in non-test source code |
| `PY008` | Python | `BLOCKING` | Hardcoded high-entropy secret assignment literal |
| `PY009` | Python | `BLOCKING` | Insecure deserialization (`pickle.load/loads` or `torch.load` without `weights_only=True`) |
| `PY010` | Python | `BLOCKING` | Insecure `yaml.load()` without `SafeLoader`/`CSafeLoader` |
| `RS001` | Rust | `BLOCKING` | Unguarded `.unwrap()`, `.expect()`, or `panic!()` in non-test Rust code |
| `RS002` | Rust | `BLOCKING` | Identical execution paths across `if`/`else` conditional branches |
| `RS003` | Rust | `BLOCKING` | Lock guard held across `.await` before explicit `drop()` inside `async fn` |
| `GO001` | Go | `BLOCKING` | Discarded error assignment via blank identifier (`_ = err`, `_, _ = ...`, `, _ :=`) |
| `TS001` | TypeScript / JavaScript | `BLOCKING` | Vacant `catch` block without error handling |
| `AGT001` | Config (AI Agent) | `BLOCKING` | Hardcoded API token or wildcard permission in `.cursorrules` / `.claude/settings.local.json` |
| `DEPS001` | Config / Deps | `ADVISORY` | `package.json` defines `preinstall` or `postinstall` lifecycle scripts |
| `DK001` | Dockerfile | `ADVISORY` | `Dockerfile` pipes remote script directly to shell (`curl \| bash` / `wget \| sh`) |
| `SH001` | Shell | `ADVISORY` | Shell script lacking `set -e` or `set -euo pipefail` |

## Exit Codes

- **`0`**: Clean scan or only `ADVISORY` findings detected.
- **`1`**: One or more `BLOCKING` findings detected.