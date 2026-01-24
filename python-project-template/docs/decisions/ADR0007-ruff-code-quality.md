# ADR0007: Ruff for Linting and Formatting

## Status
Accepted

## Context
Python code quality tooling has traditionally required multiple tools:
- flake8 for linting
- isort for import sorting
- black for formatting
- pylint for advanced linting
- pyupgrade for syntax modernization

This creates complexity in configuration and CI/CD.

## Decision
Use Ruff as the single tool for both linting and formatting.

## Decision Made
2025 by Walter Hjelmar

## Consequences

### Positive
- **Single tool**: Replaces flake8, isort, black, pyupgrade, and more
- **Extreme speed**: 10-100x faster than traditional tools (written in Rust)
- **Drop-in replacement**: Compatible with existing configurations
- **Active development**: Backed by Astral (same team as uv)
- **Comprehensive**: 800+ lint rules from multiple sources
- **Auto-fix**: Many issues fixed automatically

### Negative
- **Newer tool**: Less historical track record
- **Black compatibility**: Not 100% identical to Black's formatting
- **Rule changes**: Active development means occasional rule changes

### Configuration

In `pyproject.toml`:
```toml
[tool.ruff]
target-version = "py312"
line-length = 100
src = ["src", "tests"]

[tool.ruff.lint]
select = ["E", "W", "F", "I", "B", "C4", "UP", "ARG", "SIM"]
ignore = ["E501"]  # Line length handled by formatter

[tool.ruff.lint.isort]
known-first-party = ["my_package"]
```

### Pairing with mypy
Ruff handles style and common errors, but type checking still requires mypy:
- Ruff: Linting, formatting, import sorting
- mypy: Static type analysis

## Other Solutions Considered

### flake8 + black + isort
**Pros**: Mature, well-known
**Cons**: Slower, multiple configs, multiple tools

### pylint
**Pros**: Very thorough
**Cons**: Slow, noisy, complex configuration

### pyflakes only
**Pros**: Fast, simple
**Cons**: Limited rule set

## References
- [Ruff Documentation](https://docs.astral.sh/ruff/)
- [Ruff Rules](https://docs.astral.sh/ruff/rules/)
- [Astral Blog](https://astral.sh/blog)
