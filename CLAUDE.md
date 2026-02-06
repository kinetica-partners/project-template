# Project Name

Brief description of what this project does.

## Structure

```text
src/     # Application code
tests/   # Unit and integration tests
docs/    # Documentation and ADRs
```

## Commands

```bash
pytest tests/                # Run tests
ruff check .                 # Lint
ruff format .                # Format
```

## Code Style

- Python 3.11+, type hints mandatory
- Ruff for linting and formatting (config in pyproject.toml)

## Conventions

- No `print()` — use `logging`
- No AI attribution in commit messages
- Commit prefixes: feat, fix, refactor, test, docs

## Cross-Platform (Windows/Linux) Rules

Files consumed by Linux containers must use LF line endings.
- Never use `Path.write_text()` for files read by Linux containers.
  Use `Path.write_bytes(content.encode("utf-8") + b"\n")` instead.
- `.gitattributes` enforces `eol=lf` for all committed text files.
- `.editorconfig` enforces `end_of_line = lf` for editor saves.
