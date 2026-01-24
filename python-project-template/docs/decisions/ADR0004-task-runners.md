# ADR0004: Makefile + Just for Task Running

## Status
Accepted

## Context
Development workflows benefit from standardized commands for common tasks (testing, linting, building, etc.). We need a task runner that:
- Provides consistent interface across projects
- Works in CI/CD environments
- Supports command arguments
- Is easy for developers to use

## Decision
Provide both Makefile (universal compatibility) and justfile (better DX) for all projects.

## Decision Made
2025 by Walter Hjelmar

## Consequences

### Why Both?
- **Makefile**: Available on virtually all Unix systems and CI runners
- **justfile**: Superior developer experience for daily use

### Just Advantages
- Clean syntax (no tab sensitivity)
- First-class argument support: `just test unit`
- Built-in `--list` for documentation
- Native dotenv loading
- Cross-platform without additional tools
- Better error messages

### Makefile Advantages
- Universal availability
- No installation required in CI
- Familiar to most developers
- Proven reliability

### Usage Pattern
- Developers use `just` locally for better experience
- CI/CD uses `make` for reliability
- Commands are kept in sync between both files

## Other Solutions Considered

### Make only
**Pros**:
- Universal
- One file to maintain

**Cons**:
- Tab sensitivity causes errors
- Arguments are awkward
- Windows requires extra setup

### Just only
**Pros**:
- Better DX
- One file to maintain

**Cons**:
- Requires installation
- Less familiar to some developers

### invoke (Python)
**Pros**:
- Python native
- Can import project code

**Cons**:
- Another Python dependency
- Slower startup

### Task (go-task)
**Pros**:
- YAML-based
- Cross-platform

**Cons**:
- Yet another tool
- Less adoption than Just

## References
- [Just Manual](https://just.systems/man/en/)
- [Make Manual](https://www.gnu.org/software/make/manual/)
