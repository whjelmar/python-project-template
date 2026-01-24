# ADR0003: FastAPI as Default Web Framework

## Status
Accepted

## Context
We need a default web framework recommendation for Python API projects in this template. The choice should:
- Support modern Python async patterns
- Provide excellent developer experience
- Have strong community and ecosystem
- Work well with type hints

## Decision
Use FastAPI as the default web framework for API projects.

## Decision Made
2025 by Walter Hjelmar

## Consequences

### Positive
- **Modern Python**: First-class async/await support
- **Type hints**: Native Pydantic integration for validation
- **Auto-documentation**: OpenAPI/Swagger UI generated automatically
- **Performance**: One of the fastest Python frameworks
- **Ecosystem**: Growing community, many extensions
- **Learning resources**: Excellent official documentation

### Negative
- **Not batteries-included**: Must assemble auth, admin, etc.
- **Async learning curve**: Requires understanding of async patterns
- **Pydantic v2 migration**: Some libraries still on v1

### Why Not Alternatives

**Django REST Framework**
- Better for full-stack applications needing admin, ORM, etc.
- Less suitable for pure API projects
- Sync-first design

**Flask**
- Good for simple applications
- No built-in async support
- Manual validation setup

**Litestar**
- Promising alternative
- Smaller community/ecosystem

## References
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Pydantic Documentation](https://docs.pydantic.dev/)
