# Architecture Decision Record

This file records decisions that should not be casually reversed.

## ADR-001: Flutter frontend

**Decision:** Use Flutter/Dart for the Pulse client.

**Reason:** One client codebase for the initial desktop/client experience and a mature Dart UI ecosystem.

**Status:** Accepted.

---

## ADR-002: ASP.NET Core backend

**Decision:** Use ASP.NET Core with C# for the backend in Phase 1.

**Reason:** Strong ecosystem, mature authentication/authorization, EF Core, HTTP APIs and good long-term maintainability.

**Status:** Accepted.

---

## ADR-003: Modular monolith for Phase 1

**Decision:** Build one ASP.NET Core backend with explicit internal modules instead of microservices.

**Reason:** Phase 1 needs a simpler deployment and reliable transactional workflows, especially around ownership, inventory, market and payments.

**Status:** Accepted.

**Rule:** Do not split into microservices unless a concrete operational/scaling requirement justifies it.

---

## ADR-004: Feature-first Flutter structure

**Decision:** Organize Flutter code by feature, with data/domain/presentation responsibilities inside each feature where useful.

**Reason:** Keeps Library, Inventory, Market, Games and Auth understandable as the application grows.

**Status:** Accepted.

---

## ADR-005: Library is derived from game ownership

**Decision:** Library is the user-facing collection of games represented by GameOwnership.

**Reason:** Ownership and UI collection are separate concepts. Installation must not determine ownership.

**Status:** Accepted.

---

## ADR-006: Inventory uses item instances

**Decision:** Separate ItemDefinition from InventoryItem.

**Reason:** A game can define one skin type while a user can own multiple individual instances of that skin.

**Status:** Accepted.

---

## ADR-007: Market sells inventory instances

**Decision:** A MarketListing references one concrete InventoryItem.

**Reason:** Prevents ambiguity about which owned item is being sold and allows ownership transfer after purchase.

**Status:** Accepted.

---

## ADR-008: Transactional market ownership transfer

**Decision:** A successful market purchase must transfer the item and complete the listing atomically.

**Reason:** Prevent double-selling, lost ownership and inconsistent financial/item state.

**Status:** Accepted.

---

## ADR-009: Integer minor units for money

**Decision:** Monetary values use integer minor units plus currency, represented in code by a Money value object.

**Reason:** Avoid floating-point rounding errors.

**Status:** Accepted.

---

## ADR-010: API versioning

**Decision:** Public HTTP routes use `/api/v1`.

**Reason:** Allows future API evolution without breaking the client/SDK contract.

**Status:** Accepted.

---

## ADR-011: Authentication abstraction

**Decision:** Use ASP.NET Core Identity for Phase 1 user identity/credentials and bearer-token authentication for the Flutter client, while keeping authentication behind an abstraction.

**Reason:** Avoid coupling the domain to a specific token implementation and leave a clean migration path to an external OIDC/OAuth provider if the platform later requires it.

**Status:** Accepted.

---

## ADR-012: SDK is Phase 2

**Decision:** Do not implement the external developer SDK as part of the Phase 1 core build.

**Reason:** The core platform domain must stabilize before exposing a public developer contract.

**Status:** Accepted.

---

## ADR-013: Documentation is architecture contract

**Decision:** `domain_rules.md`, `architecture.md`, `coding_rules.md`, `api_rules.md`, `decisions.md` and the UML diagrams are maintained as project architecture documentation.

**Reason:** AI coding agents need explicit, version-controlled constraints instead of relying on conversation memory.

**Status:** Accepted.
