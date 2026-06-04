# API_CONVENTIONS.md

## Purpose

This document defines API design rules for the KCPL Hospitality Platform backend.

## 1. API Style

- transport: HTTPS
- protocol: REST
- format: JSON
- base path: `/api/v1`

## 2. Resource Naming

Rules:

- use plural nouns for top-level resources
- use kebab-case or lowercase path segments consistently
- avoid verbs in path names unless calling a command-style action

Examples:

- `GET /api/v1/items`
- `POST /api/v1/orders`
- `GET /api/v1/customers/{customerId}`
- `POST /api/v1/bills/{billId}/settle`
- `POST /api/v1/orders/{orderId}/hold`

## 3. Authentication

- staff login returns access token and refresh token or secure session
- every request carries authenticated user identity
- POS device context must also be resolved on operational endpoints

Required contextual headers where applicable:

- `X-Outlet-Id`
- `X-Device-Id`
- `X-Correlation-Id`

## 4. Authorization

- all authorization is server-side
- endpoint access is permission-based
- outlet-scoped access is enforced on every query and write

Example:

- user may have `bill.read` globally but only for assigned outlets

## 5. Request and Response Shape

### Success response

```json
{
  "data": {},
  "meta": {
    "correlationId": "uuid"
  }
}
```

### Error response

```json
{
  "error": {
    "code": "BILL_ALREADY_SETTLED",
    "message": "Bill is already settled.",
    "details": [],
    "correlationId": "uuid"
  }
}
```

## 6. Status Code Rules

- `200 OK` for successful reads and command responses with body
- `201 Created` for new resource creation
- `202 Accepted` for async acceptance when processing will continue
- `204 No Content` for successful delete or simple state transition with no body
- `400 Bad Request` for malformed request
- `401 Unauthorized` for missing or invalid auth
- `403 Forbidden` for permission denied
- `404 Not Found` for unknown resource or inaccessible scoped resource
- `409 Conflict` for concurrency or business rule conflict
- `422 Unprocessable Entity` for validation or workflow rule failure

## 7. Idempotency

Required for all write commands originating from POS or unstable networks.

Use header:

- `Idempotency-Key`

Rules:

- client generates UUID per command
- backend stores key with request fingerprint and result
- replay with same key must return same effective result

Especially required for:

- order create
- add item
- settle bill
- record payment
- refund
- approval actions

## 8. Pagination

Use cursor or offset pagination depending on endpoint shape.

Standard query params:

- `page`
- `size`
- `sort`

For very large audit and transaction feeds, prefer cursor pagination:

- `cursor`
- `limit`

## 9. Filtering

Filtering must be explicit and outlet-aware.

Common query params:

- `outletId`
- `outletGroupId`
- `from`
- `to`
- `status`
- `q`

## 10. Date and Time Rules

- store all timestamps in UTC
- display to users in IST
- APIs exchange ISO 8601 timestamps
- business day is an explicit domain field when required

## 11. Money Rules

- send amounts in minor units where precision risk matters, or fixed decimal strings consistently
- include currency explicitly when leaving system boundaries
- tax breakdowns must be explicit

Recommended shape:

```json
{
  "amount": "1250.00",
  "currency": "INR"
}
```

## 12. Validation Rules

- validate at DTO boundary
- validate domain rules inside service layer
- return structured field errors for user-correctable issues

Example detail payload:

```json
[
  {
    "field": "phone",
    "code": "INVALID_PHONE",
    "message": "Phone number must be a valid Indian mobile number."
  }
]
```

## 13. Command vs Query Design

Use command-style endpoints for workflow transitions:

- `POST /orders/{id}/hold`
- `POST /orders/{id}/recall`
- `POST /bills/{id}/settle`
- `POST /approvals/{id}/approve`
- `POST /approvals/{id}/reject`

Use query endpoints for retrieval:

- `GET /reports/sales-summary`
- `GET /customers/{id}`
- `GET /audit/events`

## 14. Concurrency Rules

- use optimistic locking for mutable operational entities when appropriate
- return `409 Conflict` on stale version
- approvals and settlement operations must prevent double execution

Recommended request field:

- `version`

## 15. Audit Requirements

All audit-relevant commands must carry:

- actor context from auth
- device context
- outlet context
- reason when business flow requires it

Audit-sensitive commands include:

- void
- refund
- discount
- reprint
- override approval
- export
- customer merge

## 16. API Versioning

- current version path: `/api/v1`
- avoid breaking changes inside v1
- additive changes are preferred
- introduce `/api/v2` only for true breaking redesigns

## 17. Example Endpoint Inventory

### Auth

- `POST /api/v1/auth/login`
- `POST /api/v1/auth/pin-login`
- `POST /api/v1/auth/refresh`

### Menu

- `GET /api/v1/items`
- `POST /api/v1/items`
- `PATCH /api/v1/items/{itemId}`

### Orders and bills

- `POST /api/v1/orders`
- `POST /api/v1/orders/{orderId}/items`
- `POST /api/v1/orders/{orderId}/send-kot`
- `POST /api/v1/bills/{billId}/settle`
- `POST /api/v1/bills/{billId}/refund`

### Inventory

- `POST /api/v1/recipes`
- `POST /api/v1/stock-counts`
- `GET /api/v1/stock-balances`

### CRM

- `GET /api/v1/customers`
- `GET /api/v1/customers/{customerId}`
- `POST /api/v1/customers/{customerId}/merge`
- `POST /api/v1/manual-redemptions`

### Purchases

- `POST /api/v1/purchase-orders`
- `POST /api/v1/goods-receipts`
- `POST /api/v1/approvals/{approvalId}/approve`

## 18. Internal API Rule

Cross-module communication inside the modular monolith should go through service interfaces, not direct ad-hoc table reads, except for controlled read-model projections.
