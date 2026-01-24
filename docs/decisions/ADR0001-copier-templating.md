# ADR0001: Copier for Project Templating

## Status
Accepted

## Context
We need a tool for creating new Python projects from this template. The tool should support:
- Interactive prompts for customization
- Conditional file inclusion based on answers
- Template updates to existing projects
- Jinja2 templating for file contents

## Decision
Use Copier as the project templating engine.

## Decision Made
2025 by Walter Hjelmar

## Consequences

### Positive
- **Template updates**: Users can pull template improvements into existing projects with `copier update`
- **Modern and maintained**: Active development, Python-native
- **Jinja2 templating**: Familiar syntax, powerful conditionals
- **YAML configuration**: Clean, readable `copier.yaml`
- **Conditional includes**: Can exclude entire directories based on user choices
- **Answer file**: Stores user choices for reproducibility

### Negative
- **Less ecosystem**: Fewer templates available compared to Cookiecutter
- **Newer tool**: Less documentation and Stack Overflow answers
- **Update complexity**: Merge conflicts possible when updating

## Other Solutions Considered

### Cookiecutter
**Pros**:
- Mature, widely used
- Huge template ecosystem
- Well-documented

**Cons**:
- No built-in template update mechanism
- Hooks can be complex
- Less modern Python support

### cruft
**Pros**:
- Cookiecutter + update support
- Leverages Cookiecutter ecosystem

**Cons**:
- Wrapper around Cookiecutter
- Update mechanism less robust than Copier

### Manual scripts
**Pros**:
- Full control

**Cons**:
- Maintenance burden
- No standardization

## References
- [Copier Documentation](https://copier.readthedocs.io/)
- [Copier vs Cookiecutter](https://copier.readthedocs.io/en/latest/comparisons/)
