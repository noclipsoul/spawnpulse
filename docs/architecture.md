# Pulse Architecture

## 1. System Goal

Pulse is a game platform.

A user can:

- create and authenticate an account
- browse games
- buy paid games
- claim free games
- own games in a Library
- install and launch owned games
- own digital items/skins in an Inventory
- filter Inventory by game
- browse Pulse Market
- buy eligible skins/items
- list eligible owned items for sale
- manage profile

Phase 2 adds a developer platform and SDK for external games.

---

## 2. Core Domain Model

### User

Represents a Pulse account.

A user may own many games and many inventory items.

### Game

Represents a game published on Pulse.

A game may be free or paid and belongs to a developer.

### GameOwnership

Represents the relationship "User owns Game".

This is the source of truth for Library membership.

### Library

Library is a user-facing projection/query of games for which the user has GameOwnership.

Library is not a separate ownership entity.

### ItemDefinition

Defines a type/template of a digital item for a specific game.

Example:

`AK-47 Red`

### InventoryItem

Represents a concrete instance of an ItemDefinition owned by a user.

Example:

`AK-47 Red #83921`

A user may own multiple InventoryItems that reference the same ItemDefinition.

### MarketListing

Represents an offer to sell one specific InventoryItem.

A listing does not create a second copy of the item.

---

## 3. Phase 1 Architecture

Pulse uses a modular monolith.

The backend is one deployable ASP.NET Core application, internally divided into modules.

Initial modules:

- Identity
- Games
- Library / Ownership
- Inventory
- Market
- Payments
- Administration

Do not split these into microservices in Phase 1.

A modular monolith keeps transactions and deployment simple while preserving module boundaries for future extraction if the system later requires it.

---

## 4. Flutter Architecture

Use feature-first organization.

Suggested structure:

```text
lib/
  core/
    networking/
    routing/
    storage/
    errors/
    authentication/
  features/
    auth/
    games/
    library/
    inventory/
    market/
    profile/
```

Each feature may contain:

```text
feature/
  data/
  domain/
  presentation/
```

Responsibilities:

### Presentation

Screens, widgets and UI state.

Must not contain server communication or core business rules.

### Domain

Feature entities, value objects, repository contracts and use-case logic that genuinely belongs on the client.

### Data

Repository implementations, API clients, DTOs and local persistence.

---

## 5. Backend Architecture

Suggested solution structure:

```text
backend/
  Pulse.Api/
  Pulse.Application/
  Pulse.Domain/
  Pulse.Infrastructure/
  Pulse.Tests/
```

The application may also be organized by module inside these projects.

### API

HTTP endpoints, authentication/authorization integration, request/response DTOs and HTTP concerns.

### Application

Use cases, commands, queries, validation and orchestration.

### Domain

Entities, value objects, domain rules, domain events and domain contracts.

### Infrastructure

EF Core, database mappings, repository implementations, external services and payment integrations.

---

## 6. Module Boundaries

### Identity

Owns account identity, credentials, authentication and profile identity data.

### Games

Owns game catalog and game metadata.

### Library / Ownership

Owns GameOwnership and operations that grant/revoke game ownership when legally/business-wise allowed.

### Inventory

Owns InventoryItem and item ownership/state.

### Market

Owns MarketListing and marketplace workflows.

Market must use Inventory's application/domain contract to validate and transfer inventory ownership. It must not directly manipulate Inventory database rows through a hidden dependency.

### Payments

Owns payment orchestration and payment provider integration.

Payment success must be verified server-side.

---

## 7. Ownership Rules

Game ownership and item ownership are different.

```text
User
 ├── GameOwnership ──> Game
 │
 └── InventoryItem ──> ItemDefinition ──> Game
```

Buying/claiming a game creates GameOwnership.

Buying a skin creates/transfers an InventoryItem.

---

## 8. Installation Rules

Installation is client/device state, not ownership.

A user may:

- own a game and not have it installed
- own a game and have it installed
- uninstall a game while continuing to own it

Do not put installation state into GameOwnership.

---

## 9. Marketplace Rules

A MarketListing references exactly one InventoryItem.

Listing flow:

```text
Active InventoryItem
        ↓
Create Listing
        ↓
Listed InventoryItem
        ↓
   ┌────┴────┐
   ↓         ↓
Cancelled   Sold
   ↓         ↓
 Active    Buyer owns item
```

The server must prevent duplicate listings and double sales.

Market purchase must be transactional.

---

## 10. Money

Use a Money value object:

```text
Money
  amountMinor: integer
  currency: ISO-4217 code
```

Example:

```text
1999 + USD = $19.99
```

Do not use `double` or `float` for monetary amounts.

---

## 11. API

The Flutter application communicates with the backend through the documented HTTP API.

Use versioned routes:

```text
/api/v1/...
```

The API is the only supported boundary between Flutter and the backend.

---

## 12. Authentication

Phase 1 uses ASP.NET Core Identity for user identity/credential management with bearer-token authentication suitable for the Flutter client.

Authentication details must remain behind an authentication abstraction so the implementation can later move to a standards-based external identity provider/OIDC setup without changing the domain model.

Protected API requests carry a bearer access token.

Authentication is a prerequisite for protected operations; it is not modeled as an `include` relationship inside every business use case.

---

## 13. Phase 2 Developer Platform

Phase 2 introduces:

- Developer accounts/roles
- Developer portal
- Game registration
- Game publishing workflow
- Developer credentials
- Pulse Game SDK
- Game authentication/integration
- Game inventory APIs
- Game services APIs
- Developer documentation

External games communicate with Pulse through public API/SDK contracts.

The SDK must not have direct database access.

Phase 2 is intentionally outside the Phase 1 implementation boundary.

---

## 14. Architectural Principle

The dependency direction is:

```text
Flutter UI
    ↓
Feature Presentation
    ↓
Feature Domain Contracts
    ↓
Feature Data / API
    ↓
Pulse HTTP API
    ↓
Backend API
    ↓
Application
    ↓
Domain
    ↓
Infrastructure
    ↓
Database / External Services
```

The domain must not depend on Flutter, HTTP, EF Core or database implementation details.
