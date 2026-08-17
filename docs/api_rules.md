# Pulse API Rules

## 1. API Style

The backend exposes an HTTP REST API.

Base path:

```text
/api/v1
```

Do not create unversioned business endpoints.

Use resource-oriented routes and HTTP semantics consistently.

---

## 2. Authentication

Protected endpoints require a bearer access token.

```http
Authorization: Bearer <access-token>
```

The backend is responsible for validating the token and constructing the authenticated user identity.

Never accept `userId` from the client as the authority for ownership.

The server obtains the authenticated user ID from the authenticated principal.

---

## 3. Authorization

Authentication answers:

> Who is this?

Authorization answers:

> Is this user allowed to perform this operation?

Every protected operation must perform server-side authorization.

Examples:

- A user may list only an inventory item they own.
- A user may cancel only their own listing.
- A user may view their own private inventory.
- A developer may modify only games belonging to that developer.
- An administrator may perform administrative operations according to explicit policies.

---

## 4. DTOs

Do not expose EF Core entities directly from API endpoints.

Use request/response DTOs.

Never accept domain entities as HTTP input models.

---

## 5. Validation

Validate at the API/application boundary.

Also enforce domain invariants inside the domain/application layer.

Client-side validation improves UX but is never a security boundary.

---

## 6. Errors

Use consistent HTTP status codes.

Suggested baseline:

```text
200 OK       successful read/update
201 Created  resource created
204 NoContent successful command with no response body
400 BadRequest invalid request
401 Unauthorized missing/invalid authentication
403 Forbidden authenticated but not allowed
404 NotFound resource not found or intentionally hidden
409 Conflict business/state conflict
422 UnprocessableEntity semantically invalid input when appropriate
429 TooManyRequests rate limited
500 InternalServerError unexpected server error
```

Use a consistent problem-details response format.

Do not return stack traces or sensitive implementation details to clients.

---

## 7. Pagination

Collection endpoints must support pagination when a collection can grow without a fixed small upper bound.

At minimum define:

```text
page
pageSize
```

or a cursor-based equivalent.

The API must enforce a maximum page size.

---

## 8. Filtering

Filtering must be explicit and documented.

Example:

```text
GET /api/v1/inventory?gameId={gameId}
```

The `gameId` filter limits the user's own inventory.

---

## 9. Money

Never accept floating-point money values.

Use:

```json
{
  "amountMinor": 1999,
  "currency": "USD"
}
```

The server validates currency and calculates authoritative totals.

Never trust a client-supplied total price for a purchase.

---

## 10. Purchases

Purchase commands must be protected against replay and duplicate submission.

Where a command can create a financial transaction, support idempotency.

Example:

```http
Idempotency-Key: <unique-client-generated-key>
```

The backend must define which operations require idempotency.

At minimum:

- game purchase
- market purchase
- payment-related commands

---

## 11. Marketplace

For a market purchase:

1. Load the authoritative listing.
2. Verify it is active.
3. Verify the item is still eligible.
4. Verify the seller/listing state.
5. Calculate the authoritative price.
6. Process/authorize payment.
7. Transfer item ownership.
8. Mark listing as sold.
9. Record the purchase.
10. Commit the transaction.

The operation must be atomic from the application's point of view.

Never trust these client values:

- seller ID
- owner ID
- item owner
- listing price
- game ID
- inventory status

---

## 12. Ownership

The server is authoritative for:

- game ownership
- inventory ownership
- listing ownership
- purchase state

The Flutter client may display cached information but cannot grant ownership.

---

## 13. API Documentation

All public endpoints must have:

- purpose
- authentication requirement
- authorization requirement
- request schema
- response schema
- error behavior
- example request/response

Use OpenAPI/Swagger for generated API documentation.

---

## 14. Future SDK

The Phase 2 SDK must consume documented public API contracts.

Do not expose internal EF Core models or internal application services to the SDK.

The SDK boundary must remain stable even if backend internals change.
