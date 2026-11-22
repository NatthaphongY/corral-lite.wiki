# Rules Reference

Corral-Lite `v0.1.0` includes **10 deterministic static verification rules** (`PY001`–`PY008` for Python and `RS001`–`RS002` for Rust).

## Summary Table

| Rule ID | Language | Severity | Description |
| :--- | :--- | :--- | :--- |
| `PY001` | Python | `BLOCKING` | Bare or broad exception swallowed with `pass` |
| `PY002` | Python | `BLOCKING` | Mutable default argument in function definition |
| `PY003` | Python | `BLOCKING` | Invocation of dynamic code execution (`eval` or `exec`) |
| `PY004` | Python | `ADVISORY` | Wildcard import (`from module import *`) |
| `PY005` | Python | `ADVISORY` | Unguarded `json.loads()` outside `try-except` |
| `PY006` | Python | `BLOCKING` | `subprocess` invocation with `shell=True` |
| `PY007` | Python | `BLOCKING` | `assert` statement in non-test source code |
| `PY008` | Python | `BLOCKING` | Hardcoded high-entropy secret assignment literal |
| `RS001` | Rust | `BLOCKING` | Unguarded `.unwrap()`, `.expect()`, or `panic!()` in non-test Rust code |
| `RS002` | Rust | `BLOCKING` | Identical execution paths across `if`/`else` conditional branches |

## Severity Semantics

- **BLOCKING**: Fails the verification gate (non-zero exit code) so AI-generated patches or CI pull requests cannot silently bypass safety and reliability invariants.
- **ADVISORY**: Emits a diagnostic warning in terminal, JSON, and SARIF v2.1.0 outputs without blocking execution.

## See Also

- [[Home]]
- [[AI-Agent-Integration]]
