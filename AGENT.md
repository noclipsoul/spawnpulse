# AGENTS.md

# Pulse Platform

Pulse is a game distribution platform with a digital-item inventory and marketplace.

## Technology

- Frontend: Flutter / Dart
- Backend: ASP.NET Core / C#
- Database: Relational SQL database through Entity Framework Core
- Backend architecture: Modular monolith with Clean Architecture boundaries
- Phase 2: Public developer platform and Pulse Game SDK

---

# 1. SOURCE OF TRUTH

Before making architectural changes, read:

1. `docs/domain_rules.md`
2. `docs/architecture.md`
3. `docs/coding_rules.md`
4. `docs/api_rules.md`
5. `docs/decisions.md`
6. `docs/folder_structure.md`
7. Relevant files under `docs/diagrams/`

Use this priority when resolving conflicts:

1. Direct user requirements
2. `docs/domain_rules.md`
3. `docs/architecture.md`
4. `docs/api_rules.md`
5. `docs/coding_rules.md`
6. UML diagrams
7. Existing implementation

The documentation describes the intended system.

Code must not silently redefine domain rules or architecture.

If implementation conflicts with the documentation, stop and explain the conflict before making a breaking architectural change.

---

# 2. DEVELOPMENT WORKFLOW

For every feature:

1. Understand the requirement.
2. Identify affected domain concepts.
3. Read the relevant documentation.
4. Read the relevant UML diagrams.
5. Determine whether the feature fits the existing architecture.
6. If it fits, implement the smallest appropriate solution.
7. Add or update tests.
8. Run the relevant validation commands.
9. Verify code, domain rules, API rules and diagrams remain consistent.
10. Update documentation only when the architecture or domain actually changes.

Do not redesign the system unnecessarily.

Do not introduce new architectural patterns to solve a local problem.

---

# 3. PHASE 1 BOUNDARY

Phase 1 is the core Pulse platform.

Phase 1 includes:

- Authentication
- User profile
- Game catalog
- Game ownership
- Library
- Game installation/launch metadata
- Inventory
- Pulse Market
- Payments
- Basic administration

Phase 1 backend is a modular monolith.

Do NOT introduce microservices unless explicitly requested.

Do NOT implement the public Game SDK or developer platform in Phase 1.

---

# 4. CORE DOMAIN MODEL

Never confuse these concepts.

## User

A user owns a Pulse account.

A user can own multiple games.

A user can own multiple inventory items.

## Game

Represents a game available on Pulse.

A game may be:

- Paid
- Free

A game belongs to a developer.

## GameOwnership

Represents that a user owns a game.

GameOwnership is the source of truth for Library ownership.

## Library

Library = games owned by the user.

Buying a paid game creates GameOwnership.

Claiming a free game creates GameOwnership.

Installing a game does NOT create ownership.

Uninstalling a game does NOT remove ownership.

A user can own a game without installing it.

## ItemDefinition

Represents an item type/template defined for a game.

Example:

`AK-47 Red`

## InventoryItem

Represents a concrete owned instance of an ItemDefinition.

Example:

`AK-47 Red #83921`

A user can own multiple InventoryItems based on the same ItemDefinition.

Every InventoryItem belongs to a specific game through its ItemDefinition.

## Inventory

Inventory = concrete digital item instances owned by the user.

Inventory can be filtered by game.

Example:

User

- InventoryItem A → Game A
- InventoryItem B → Game A
- InventoryItem C → Game B
- InventoryItem D → Game A

## Pulse Market

Pulse Market allows users to buy and sell eligible InventoryItems.

A MarketListing represents an offer to sell one specific InventoryItem.

A listed item remains owned by the seller until the sale completes.

A listed item must be protected from duplicate listing or sale operations.

A successful sale transfers ownership atomically.

---

# 5. MARKETPLACE SAFETY

All marketplace operations must be authorized and validated by the backend.

Never trust from the Flutter client:

- Owner ID
- Buyer ID
- Seller ID
- Price
- Inventory ownership
- Game ownership
- Item eligibility
- Listing status

The backend must verify these values.

A listed item cannot:

- Be listed twice
- Be sold twice
- Be transferred through an unauthorized operation
- Be sold after the listing has become invalid

A successful marketplace purchase must atomically:

1. Validate the listing.
2. Validate the buyer.
3. Validate the item.
4. Process/authorize payment.
5. Transfer item ownership.
6. Complete the listing.
7. Record the transaction.

If any required step fails, the operation must not leave partial ownership or listing state.

---

# 6. MONEY

Never use floating-point types for monetary values.

Use:

- Integer minor units + ISO currency code

or an equivalent strongly typed `Money` value object.

Example:

`1099 USD`

means:

`1099` cents = `$10.99`

Do not represent money as:

`10.99` using `double`/floating point.

---

# 7. FLUTTER ARCHITECTURE

Use feature-first organization.

Core features include:

- `auth`
- `games`
- `library`
- `inventory`
- `market`
- `profile`

Shared infrastructure belongs in `core`.

UI must not:

- Call HTTP clients directly
- Access databases directly
- Contain domain/business rules
- Perform marketplace ownership decisions

Repositories are the feature boundary for data access.

Networking belongs in the data/infrastructure side of the feature.

Keep dependencies one-way.

Avoid circular dependencies.

---

# 8. BACKEND ARCHITECTURE

Phase 1 backend is a modular monolith.

Use ASP.NET Core / C#.

Use Clean Architecture boundaries:

```text
API
 ↓
Application
 ↓
Domain
 ↑
Infrastructure