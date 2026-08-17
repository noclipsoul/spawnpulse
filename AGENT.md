# AGENT.md

# Pulse Platform

Pulse is a game distribution platform with a digital-item inventory and marketplace.

## Technology

- Frontend: Flutter / Dart
- Backend: ASP.NET Core / C#
- Database: relational SQL database through Entity Framework Core
- Backend architecture: modular monolith with Clean Architecture boundaries
- Phase 2: public developer platform and Pulse Game SDK

## SOURCE OF TRUTH

Read these files before making architectural changes:

1. `docs/domain_rules.md`
2. `docs/architecture.md`
3. `docs/coding_rules.md`
4. `docs/api_rules.md`
5. `docs/decisions.md`
6. relevant files under `docs/diagrams/`

The domain rules define what the system means and must do.
The architecture document defines the intended structure.
The UML files are the visual representation of that structure.

If implementation conflicts with these documents, do not silently change the architecture.

## DEVELOPMENT WORKFLOW

For every feature:

1. Understand the requirement.
2. Identify affected domain concepts.
3. Read the relevant documentation and diagrams.
4. Decide whether the feature fits the current architecture.
5. If it fits, implement it without introducing unnecessary architecture.
6. If it does not fit, explain the conflict and propose the smallest architectural change.
7. If the architecture is changed, update the relevant `.puml` and `.md` files before or together with the code change.
8. Implement the code.
9. Add/update tests.
10. Verify that code, domain rules, API rules and diagrams remain consistent.

## PHASE 1 BOUNDARY

Phase 1 is the core Pulse platform:

- Authentication and profile
- Games/catalog
- Game ownership / Library
- Game installation/launch metadata
- Inventory
- Pulse Market
- Payments
- Basic administration

Do not build the external Game SDK, public developer platform, or developer portal in Phase 1 unless explicitly requested.

## CORE DOMAIN DISTINCTIONS

Never confuse these concepts:

- Library = games the user owns.
- Game installation = whether the client has installed a game.
- Inventory = actual digital item instances owned by the user.
- ItemDefinition = the type/template of an item.
- InventoryItem = a concrete owned instance of an item.
- Pulse Market = marketplace for eligible InventoryItems.
- MarketListing = an offer to sell one InventoryItem.

Buying/claiming a game creates game ownership.
Installing a game does not create ownership.
Uninstalling a game does not remove ownership.

## ARCHITECTURE RULES

### Flutter

Use feature-first organization.

UI must not call HTTP clients directly.
UI must not contain business/domain rules.
Repositories are the feature boundary for data access.
Networking belongs in the data/infrastructure side of the feature.
Shared cross-feature code belongs in `core`, not arbitrary feature folders.

### Backend

Use a modular monolith for Phase 1.

Organize the backend into:

- API
- Application
- Domain
- Infrastructure

Business rules must not live in ASP.NET controllers.

Controllers/endpoints must not access EF Core directly.

Database access must go through application/infrastructure abstractions.

Modules communicate through explicit application contracts/interfaces or domain events; do not create hidden cross-module database coupling.

### Marketplace safety

Market purchase, listing and cancellation operations must enforce ownership and item state on the server.

A listed item cannot be listed twice or sold twice.

A successful market purchase must transfer ownership and complete the listing atomically.

Never trust price, owner ID, game ownership, inventory ownership, or item eligibility values supplied by the client.

### Money

Never use floating-point types for money.

Represent monetary amounts as integer minor units plus an ISO currency code, or an equivalent Money value object.

### Security

Never store plaintext passwords.
Never put secrets in source control.
Never trust authorization decisions made by the Flutter client.
All protected operations must be authorized by the backend.

## PHASE 2 RULE

The future SDK is a public integration boundary.

External games must communicate through supported SDK/API contracts.
External games must never access the Pulse database directly.

Do not design Phase 2 as a set of internal shortcuts around Phase 1 security or domain rules.

## WHEN UNCERTAIN

Do not invent a new architectural pattern just to solve a local problem.

Prefer the smallest change that preserves the documented architecture.
If a requirement creates a genuine domain or architectural conflict, stop and explain it before making a breaking change.
