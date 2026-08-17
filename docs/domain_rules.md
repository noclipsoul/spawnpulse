# Pulse Domain Rules

## User

A User owns a Pulse account.

A user can own multiple games.

A user can own multiple inventory items.

## Game

A Game can be:

- paid
- free

A Game belongs to a developer.

## Library

Library means the set of Games for which the current User has GameOwnership.

A game enters Library when:

- the user purchases it, or
- the user claims it when free.

Installing a game does not create ownership.

Uninstalling a game does not remove ownership.

A user can own a game without installing it.

## Inventory

Inventory contains concrete digital item instances owned by the user.

An InventoryItem belongs to a Game through ItemDefinition.

A user can own multiple InventoryItems from the same game.

Inventory supports filtering by Game.

## ItemDefinition

ItemDefinition is the type/template of an item.

Example:

`AK-47 Red`

## InventoryItem

InventoryItem is a concrete owned instance.

Example:

`AK-47 Red #83921`

Multiple InventoryItems may reference the same ItemDefinition.

## Market

Pulse Market allows eligible InventoryItems to be listed for sale.

A MarketListing references one InventoryItem.

When an item is listed:

- the seller remains the owner
- the item becomes unavailable for conflicting inventory operations
- the item cannot be listed twice
- the item cannot be sold twice

When a listing is cancelled:

- the item returns to normal active inventory state

When a listing is successfully purchased:

- payment succeeds
- ownership transfers to the buyer
- listing becomes Sold
- item becomes Active under the buyer
- purchase record is created

These operations must be atomic.

## Money

Money is represented by:

- integer minor units
- ISO currency code

Do not use floating point for money.

## Installation

Installation is client/device state.

Ownership and installation are independent.

## Authentication

Authentication identifies the user.

Authorization determines whether the authenticated user may perform an operation.

Authentication is a prerequisite for protected operations, not a domain relationship that must be included in every use case.

## Phase 2

External developers must use supported Pulse API/SDK contracts.

External games must never access the Pulse database directly.
