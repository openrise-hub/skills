# Strict AI-Guardrail Linting Rules (Python / Ruff + Mypy / Pyright)

Apply these rules in `pyproject.toml` across all executable Python code (`src/`, `app/`, `scripts/`) so future edits and coding agents cannot reintroduce complexity, untyped `Any`, bare `except`, mutable default arguments, or unsafe shell/SQL patterns.

## Core Rule Set (`pyproject.toml`)

```toml
[tool.ruff]
target-version = "py312"
line-length = 100

[tool.ruff.lint]
select = [
  "E", "W", "F", "I", "N", "UP",
  "B", "A", "C4", "SIM", "RET", "ARG", "PIE", "PT", "RUF",
  "C90", "PL", "S", "BLE", "T20", "TRY", "ERA", "PERF", "ANN",
]
ignore = [
  "E501",
  "TRY003",
]

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.ruff.lint.pylint]
max-args = 5
max-branches = 10
max-statements = 50
max-nested-blocks = 3

[tool.ruff.lint.per-file-ignores]
"tests/**/*.py" = ["S101", "PLR2004", "ANN", "ARG", "PLR0913", "PLR0915"]

[tool.mypy]
python_version = "3.12"
strict = true
warn_unreachable = true
warn_unused_ignores = true
disallow_any_explicit = true
no_implicit_reexport = true
enable_error_code = ["ignore-without-code", "redundant-expr", "truthy-bool"]

[tool.pyright]
typeCheckingMode = "strict"
reportUnnecessaryTypeIgnoreComment = "error"
```

## Making Illegal States Unrepresentable in Python

- Model domain states and Result types with `@dataclass(frozen=True, slots=True)` plus `Literal[...]` tags and `typing.assert_never` in `match` blocks.
- Validate untrusted external data (HTTP payloads, CLI args, env vars, JSON files) once at the boundary with `pydantic` v2 or typed parsers, never deep inside pure functions.
- Never use `eval()`, `exec()`, `pickle.loads()` on untrusted data, or `subprocess.run(..., shell=True)` with interpolated strings.
- Always preserve error context with `raise DomainError(...) from exc` and never swallow exceptions with bare `except:` or silent `except Exception: pass`.

## Verification Commands

```bash
uv run ruff check .
uv run ruff format --check .
uv run mypy src
uv run pytest
```
