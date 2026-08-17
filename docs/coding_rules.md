# Pulse Coding Rules

## General

Prefer simple, explicit code.

Do not over-engineer.

Do not introduce microservices during Phase 1.

Do not introduce a technology only because it is popular.

## Flutter

Use feature-first structure.

Keep widgets focused on presentation.

Do not make HTTP calls directly from widgets.

Do not put server-side business rules in Flutter.

Use repositories for feature data access.

Use typed models/DTOs.

Keep API models separate from domain models when the mapping is meaningful.

## Backend

Use ASP.NET Core and C#.

Use EF Core for relational persistence.

Controllers/endpoints are thin.

Application services/use cases orchestrate operations.

Domain code owns invariants that must always hold.

Infrastructure contains EF Core and external service implementations.

Do not access DbContext from controllers.

Do not return EF Core entities directly from API endpoints.

## Modules

Respect module boundaries.

Do not create direct database-table dependencies between modules.

Cross-module operations use explicit contracts/application interfaces or domain events.

## Tests

Business-critical rules require tests.

At minimum test:

- game ownership
- free-game claiming
- duplicate ownership handling
- inventory ownership
- inventory filtering
- listing ownership validation
- duplicate listing prevention
- market purchase
- ownership transfer
- listing state transitions
- authorization failures
- money calculations

## Security

Never trust client ownership or prices.

Never store plaintext passwords.

Never commit secrets.

Never log passwords, access tokens or payment secrets.

## Documentation

If a change alters a domain rule, update `domain_rules.md`.

If it changes architecture, update `architecture.md` and the relevant UML.

If it changes an API contract, update `api_rules.md` and API documentation.

If a major architectural choice changes, add an ADR to `decisions.md`.
