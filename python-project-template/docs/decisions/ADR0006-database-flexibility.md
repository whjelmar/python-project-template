# ADR0006: Database Flexibility Pattern

## Status
Accepted

## Context
Different projects have different database needs:
- Relational data → PostgreSQL
- Document data → MongoDB
- Graph data → Neo4j
- Prototyping → SQLite

The template should support multiple databases while maintaining clean architecture.

## Decision
Support multiple database options through:
1. Copier prompts for database selection
2. Conditional dependency inclusion in `pyproject.toml`
3. Database-specific code modules generated based on choice
4. Consistent interface patterns regardless of database

## Decision Made
2025 by Walter Hjelmar

## Consequences

### Database Options

| Database | Driver | Use Case |
|----------|--------|----------|
| PostgreSQL | SQLAlchemy + asyncpg | Default for APIs, relational data |
| MongoDB | Motor | Document-oriented, flexible schema |
| Neo4j | neo4j-driver | Graph relationships, connected data |
| SQLite | aiosqlite | Development, embedded, simple apps |

### Architecture Pattern

Regardless of database choice, generated code follows:

```
db/
├── __init__.py      # Exports: init_db, close_db, get_session
├── session.py       # Connection management
├── models.py        # Data models (ORM or Pydantic)
└── repository.py    # Data access layer (optional)
```

### Consistency Guarantees
- All databases expose `init_db()` and `close_db()` lifecycle hooks
- All databases provide async session/connection access
- All databases include health check functions
- Repository pattern encouraged for data access

### Trade-offs
- More template complexity
- Each database path needs testing
- Some features are database-specific (e.g., migrations for SQL only)

## Other Solutions Considered

### Single database (PostgreSQL only)
**Pros**: Simpler template, one path to maintain
**Cons**: Forces PostgreSQL even when inappropriate

### No database support
**Pros**: Minimal template
**Cons**: Most apps need persistence, user must set up themselves

## References
- [SQLAlchemy 2.0](https://docs.sqlalchemy.org/)
- [Motor (MongoDB)](https://motor.readthedocs.io/)
- [Neo4j Python Driver](https://neo4j.com/docs/python-manual/)
