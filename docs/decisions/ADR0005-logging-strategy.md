# ADR0005: Logging Strategy (loguru vs structlog)

## Status
Accepted

## Context
Logging is essential for debugging and monitoring Python applications. We need to choose logging libraries that balance:
- Ease of use for development
- Production-readiness for deployed services
- Structured output for observability tools

## Decision
Offer two logging options based on use case:
- **loguru**: Default for simpler projects and development
- **structlog**: Recommended for production services needing observability

## Decision Made
2025 by Walter Hjelmar

## Consequences

### loguru (Default for most projects)
**When to use**: CLI tools, scripts, development, simpler APIs

**Pros**:
- Zero configuration needed
- Beautiful colored output
- Built-in rotation and compression
- Intuitive API (`logger.info()`)
- Exception handling with tracebacks

**Cons**:
- Non-standard format (not stdlib compatible)
- Less integration with observability tools
- JSON output requires configuration

### structlog (Recommended for production APIs)
**When to use**: Production services, microservices, when using observability platforms

**Pros**:
- Structured JSON output by default
- Excellent for log aggregation (ELK, Loki, etc.)
- Context binding (add fields to all logs)
- Processors for customization
- OpenTelemetry integration

**Cons**:
- More setup required
- Steeper learning curve
- Less pretty for development

### Template Implementation
- Projects select observability level during generation
- `observability_level: logging` → loguru
- `observability_level: metrics` or `full` → structlog
- Both configured with sensible defaults

## Other Solutions Considered

### Python stdlib logging
**Pros**: Universal, no dependencies
**Cons**: Verbose configuration, basic output

### Logbook
**Pros**: Better than stdlib
**Cons**: Less maintained, smaller community

## References
- [loguru Documentation](https://loguru.readthedocs.io/)
- [structlog Documentation](https://www.structlog.org/)
