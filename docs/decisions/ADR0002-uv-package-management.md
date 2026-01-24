# ADR0002: uv for Package Management

## Status
Accepted

## Context
Python package management has historically been slow and fragmented. We need a tool that:
- Installs packages quickly
- Manages virtual environments
- Provides reproducible builds
- Works well in CI/CD

## Decision
Use uv as the primary package manager, with pip as fallback.

## Decision Made
2025 by Walter Hjelmar

## Consequences

### Positive
- **Speed**: 10-100x faster than pip for installations
- **Drop-in replacement**: Compatible with pip commands
- **Virtual env management**: Built-in `uv venv` command
- **Lock files**: Supports `uv pip compile` for reproducibility
- **Single binary**: Easy to install, no Python required
- **Resolver**: Fast, accurate dependency resolution
- **Growing adoption**: Backed by Astral (Ruff creators)

### Negative
- **Newer tool**: Released 2024, still maturing
- **Not universal**: Some users may not have it installed
- **Feature parity**: Some edge cases may differ from pip

### Mitigation
- Include pip-compatible commands in documentation
- `pyproject.toml` works with both uv and pip
- CI/CD installs uv as first step

## Other Solutions Considered

### pip + pip-tools
**Pros**:
- Universal, everyone has pip
- pip-tools for lock files

**Cons**:
- Slow installations
- No virtual env management

### Poetry
**Pros**:
- All-in-one solution
- Lock files built-in
- Publishing support

**Cons**:
- Slower than uv
- Custom lock file format
- Some dependency resolution issues

### Pipenv
**Pros**:
- Combines pip + virtualenv
- Lock files

**Cons**:
- Development stalled
- Very slow
- Complex behavior

### conda
**Pros**:
- Great for data science
- Handles non-Python deps

**Cons**:
- Separate ecosystem
- Heavy
- Not standard for web development

## References
- [uv GitHub](https://github.com/astral-sh/uv)
- [uv Documentation](https://github.com/astral-sh/uv#readme)
