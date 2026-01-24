# Contributing to Python Project Template

Thank you for your interest in contributing to this template!

## Ways to Contribute

1. **Report bugs** - Found an issue with generated projects? Let us know!
2. **Suggest features** - Have ideas for new template options?
3. **Improve documentation** - Help others use the template effectively
4. **Submit PRs** - Fix bugs or add features

## Development Setup

```bash
# Clone the repository
git clone https://github.com/whjelmar/python-project-template.git
cd python-project-template

# Install Copier for testing
pip install copier

# Test template generation
copier copy . ../test-project --vcs-ref HEAD
```

## Testing Changes

Before submitting a PR:

1. **Generate a test project** with various option combinations
2. **Verify the generated project** builds and tests pass
3. **Check conditional includes** work correctly
4. **Update documentation** if adding new options

### Test Matrix

Test these combinations at minimum:

| Project Type | Database | Auth | Docker |
|--------------|----------|------|--------|
| API | PostgreSQL | JWT | Yes |
| CLI | None | No | No |
| Data | MongoDB | No | Yes |
| Full | PostgreSQL | JWT | Yes |

## Code Style

- Use clear, descriptive variable names in `copier.yaml`
- Add help text for all prompts
- Include defaults where sensible
- Document new options in README

## ADRs

When making significant changes to the template:

1. Create an ADR in `docs/decisions/`
2. Follow the existing ADR format
3. Document alternatives considered

## Pull Request Process

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Update documentation
6. Submit PR with clear description

## Questions?

Open an issue for discussion before large changes.
