# Python Project Template

A production-ready, customizable Python project template using Copier.

## Features

- 🐍 **Modern Python** - Python 3.11+ with full type hints
- 🚀 **FastAPI** - Optional async web framework with auto-docs
- 🖥️ **Typer CLI** - Beautiful command-line interfaces
- 🗄️ **Multiple Databases** - PostgreSQL, MongoDB, Neo4j support
- 📦 **uv** - Lightning-fast package management
- 🧪 **Testing** - pytest with async support, coverage, fixtures
- 🔍 **Code Quality** - Ruff + mypy for linting and type checking
- 🐳 **Docker** - Multi-stage Dockerfile and docker-compose
- 🔄 **CI/CD** - GitHub Actions workflows
- 📚 **Documentation** - MkDocs Material theme
- 🤖 **Claude Code** - Pre-configured for AI-assisted development

## Quick Start

### Install Copier

```bash
# Using pip
pip install copier

# Using uv (recommended)
uv tool install copier

# Using pipx
pipx install copier
```

### Create a New Project

```bash
# Interactive mode - answer questions to customize
copier copy gh:whjelmar/python-project-template my-project

# Or from local template
copier copy ./python-project-template my-project
```

### Update an Existing Project

When the template is updated, you can pull in changes:

```bash
cd my-project
copier update
```

## Template Options

| Option | Description | Default |
|--------|-------------|---------|
| `project_type` | API, CLI, Library, Data Pipeline, or Full Stack | API |
| `python_version` | 3.11, 3.12, or 3.13 | 3.12 |
| `use_database` | Include database support | Yes for API/Data |
| `database_type` | PostgreSQL, MongoDB, Neo4j, SQLite | PostgreSQL |
| `use_auth` | Include authentication | Yes for API |
| `use_docker` | Include Docker configuration | Yes |
| `use_github_actions` | Include CI/CD workflows | Yes |
| `include_docs` | Include MkDocs documentation | Yes |
| ... | See `copier.yaml` for all options | |

## Generated Project Structure

```
my-project/
├── src/my_project/
│   ├── __init__.py
│   ├── config.py          # Pydantic Settings
│   ├── api/               # FastAPI (if selected)
│   ├── cli/               # Typer CLI (if selected)
│   ├── db/                # Database layer (if selected)
│   └── core/              # Business logic
├── tests/
├── docs/
│   ├── decisions/         # ADRs
│   └── platform/          # Platform-specific docs
├── config/                # Setup guides
├── .claude/               # Claude Code config
├── pyproject.toml
├── Makefile
├── justfile
├── Dockerfile             # (if Docker selected)
├── docker-compose.yml     # (if Docker selected)
└── README.md
```

## Development Commands

Generated projects include both Make and Just commands:

```bash
# Setup
just setup              # or: make setup

# Development
just dev                # Run development server
just cli                # Run CLI

# Testing
just test               # Run tests
just test-cov           # Run with coverage

# Code Quality
just lint               # Run linting
just format             # Format code
just check              # All checks

# Database
just db-upgrade         # Run migrations
just db-migrate "msg"   # Create migration

# Docker
just docker-build       # Build image
just docker-up          # Start containers
```

## Tech Stack

### Core
- **uv** - Package management
- **Pydantic Settings** - Configuration
- **Ruff** - Linting and formatting
- **mypy** - Type checking
- **pytest** - Testing

### Web (if selected)
- **FastAPI** - Web framework
- **Uvicorn** - ASGI server

### CLI (if selected)
- **Typer** - CLI framework
- **Rich** - Terminal formatting
- **InquirerPy** - Interactive prompts

### Database (if selected)
- **SQLAlchemy 2.0** - PostgreSQL/SQLite ORM
- **Motor** - MongoDB async driver
- **neo4j** - Neo4j driver
- **Alembic** - Migrations

### Observability (if selected)
- **structlog** / **loguru** - Logging
- **OpenTelemetry** - Tracing
- **prometheus-client** - Metrics

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Template ADRs

Architecture decisions for this template itself are in [docs/decisions/](docs/decisions/).

## License

MIT License - See [LICENSE](LICENSE)
