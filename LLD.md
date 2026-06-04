# LLD.md

## Purpose

This Low Level Design translates the Phase 1 architecture into implementable backend and frontend design details for the KCPL Hospitality Platform.

## 1. Scope

This LLD covers Phase 1 core modules:

- auth and RBAC
- org and outlet setup
- menu
- POS and billing
- inventory and recipes
- purchases and approvals
- CRM
- aggregator inbox
- audit
- reporting projections
- sync and offline support

## 2. Codebase Structure

## Backend package layout

```text
com.kcpl.platform
  |- common
  |   |- api
  |   |- auth
  |   |- config
  |   |- errors
  |   |- events
  |   |- ids
  |   |- money
  |   |- tenancy
  |   |- util
  |
  |- modules
      |- auth
      |- org
      |- menu
      |- pos
      |- inventory
      |- purchases
      |- crm
      |- aggregator
      |- audit
      |- reporting
      |- integration
```

## Module internal pattern

Each module should follow:

```text
module-name
  |- controller
  |- dto
  |- service
  |- domain
  |- repository
  |- mapper
  |- events
  |- projection
```

## Frontend package layout

```text
src
  |- app
  |- components
  |- features
      |- auth
      |- menu
      |- pos
      |- inventory
      |- purchases
      |- crm
      |- cockpit
      |- aggregator
  |- lib
      |- api
      |- auth
      |- db
      |- offline
      |- print
      |- sync
  |- routes
  |- styles
```

## 3. Common Backend Building Blocks

### 3.1 Base entity fields

Most mutable entities should include:

- `id`
- `createdAt`
- `updatedAt`
- `createdBy`
- `updatedBy`
- `version`
- `active`

Transactional entities should additionally carry:

- `organizationId`
- `outletId`
- `deviceId`
- `businessDayKey`

### 3.2 Request context

Every operational request should resolve:

- authenticated user
- acting staff user
- outlet
- device
- correlation ID

Represent with:

```java
public record RequestContext(
    UUID userId,
    UUID actorUserId,
    UUID organizationId,
    UUID outletId,
    UUID deviceId,
    String correlationId
) {}
```

### 3.3 Money value object

Use a value object instead of raw doubles:

```java
public record Money(BigDecimal amount, Currency currency) {}
```

### 3.4 Domain event interface

```java
public interface DomainEvent {
    UUID eventId();
    String eventType();
    UUID aggregateId();
    String aggregateType();
    Instant occurredAt();
}
```

## 4. Auth and RBAC LLD

## Responsibilities

- password login
- PIN re-auth
- role resolution
- permission evaluation
- outlet access enforcement

## Main entities

- `User`
- `Role`
- `Permission`
- `UserRoleAssignment`
- `UserOutletAccess`
- `AuthSession`
- `Device`

## Main services

- `AuthenticationService`
- `PinAuthenticationService`
- `PermissionService`
- `OutletAccessService`
- `SessionService`

## Core flow: login

1. validate login and password
2. verify user active status
3. verify outlet eligibility if device-scoped login
4. create session/token pair
5. publish `user.logged_in`

## Core flow: permission check

1. resolve user's effective roles
2. gather permissions by scope
3. match required permission
4. verify outlet scope
5. allow or deny

## 5. Org and Config LLD

## Main entities

- `Organization`
- `Outlet`
- `OutletGroup`
- `OutletGroupMembership`
- `BusinessDayRule`
- `TaxRule`
- `ApprovalThresholdRule`
- `ChannelPricingRule`

## Main services

- `OutletService`
- `OutletGroupService`
- `BusinessDayService`
- `TaxRuleService`
- `RuleResolutionService`

## Rule resolution order

1. outlet-specific rule
2. outlet-group rule
3. organization default rule
4. error if unresolved for mandatory rule

## 6. Menu LLD

## Main entities

- `Category`
- `Item`
- `ItemVariant`
- `AddonGroup`
- `Addon`
- `ChannelPricing`
- `ItemAvailability`
- `PrinterRoutingRule`

## Main services

- `CategoryService`
- `ItemService`
- `PricingService`
- `AvailabilityService`
- `MenuQueryService`

## Core rules

- inactive items never return in active POS menu queries
- pricing resolves by outlet, channel, and variant
- item availability can override general active state

## Core flow: fetch POS menu

1. identify outlet and channel
2. load cached menu snapshot if available
3. apply item availability
4. resolve channel-specific price
5. return grouped menu payload

## 7. POS and Billing LLD

## Main entities

- `ServiceTable`
- `Order`
- `OrderItem`
- `OrderItemModifier`
- `KotTicket`
- `KotTicketLine`
- `Bill`
- `BillItem`
- `Payment`
- `Refund`
- `DiscountEvent`
- `DayCloseRecord`

## Suggested order state machine

`OPEN -> KOT_SENT -> BILLING_READY -> SETTLED`

Auxiliary states:

- `HELD`
- `VOIDED`
- `REFUNDED`

## Suggested bill state machine

`DRAFT -> GENERATED -> SETTLED`

Alternative terminal states:

- `VOIDED`
- `REFUNDED_PARTIAL`
- `REFUNDED_FULL`

## Main services

- `OrderCommandService`
- `OrderQueryService`
- `KotService`
- `BillService`
- `PaymentService`
- `RefundService`
- `DayCloseService`

## Core flow: create order

1. validate user permission
2. resolve outlet and device
3. create order shell
4. create initial audit entry via event
5. return order

## Core flow: add item

1. validate order is editable
2. validate item and variant active
3. resolve channel price
4. create `OrderItem`
5. recompute order totals
6. publish `order.item_added`

## Core flow: send KOT

1. validate open order has unsent items
2. group items by printer route if needed
3. create `KotTicket` and lines
4. publish `kot.sent`
5. call print agent adapter asynchronously or enqueue local print

## Core flow: generate bill

1. validate order state
2. allocate bill number atomically
3. create bill and bill items snapshot
4. mark order billing-ready
5. publish `bill.created`

## Core flow: settle bill

1. validate bill not already settled
2. validate payment input
3. persist payment row
4. mark bill settled
5. publish `payment.recorded`
6. publish `bill.settled`
7. update CRM and projections asynchronously

## Core flow: void bill

1. validate permission and approval rule
2. capture reason
3. transition bill to voided
4. reverse downstream effects if required
5. publish `bill.voided`

## 8. Offline and Sync LLD

## Client-side IndexedDB stores

- `menu_snapshot`
- `orders_local`
- `command_outbox`
- `sync_checkpoint`
- `device_context`

## Command shape

```json
{
  "commandId": "uuid",
  "commandType": "ORDER_ADD_ITEM",
  "aggregateId": "uuid",
  "occurredAt": "2026-06-03T10:15:30Z",
  "outletId": "uuid",
  "deviceId": "uuid",
  "actorUserId": "uuid",
  "payload": {}
}
```

## Sync components

Frontend:

- `OfflineCommandStore`
- `SyncRunner`
- `ConnectivityMonitor`
- `ConflictBannerStore`

Backend:

- `SyncCommandController`
- `IdempotencyService`
- `SyncCommandDispatcher`
- `SyncConflictService`

## Backend sync execution flow

1. receive command with `commandId`
2. check `idempotency_keys`
3. if already processed, return stored result
4. dispatch by command type
5. persist result and idempotency record
6. return success payload

## 9. Inventory and Recipes LLD

## Main entities

- `Unit`
- `RawMaterial`
- `Recipe`
- `RecipeLine`
- `StockBalance`
- `StockMovement`
- `StockCount`
- `WastageLog`
- `StockTransfer`

## Main services

- `RecipeService`
- `StockBalanceService`
- `StockMovementService`
- `StockDeductionService`
- `StockCountService`

## Core flow: deduct stock on sale

1. listen to KOT or bill event based on configured trigger
2. load recipe for each sold variant
3. compute quantity deduction
4. append stock movements
5. update stock balances
6. publish `stock.deducted`

## Stock movement types

- `PURCHASE_RECEIPT`
- `SALE_DEDUCTION`
- `COUNT_ADJUSTMENT`
- `WASTAGE`
- `TRANSFER_OUT`
- `TRANSFER_IN`
- `REFUND_REVERSAL`

## 10. Purchases and Approvals LLD

## Main entities

- `Vendor`
- `PurchaseOrder`
- `PurchaseOrderLine`
- `GoodsReceipt`
- `GoodsReceiptLine`
- `ApprovalRequest`
- `ApprovalStep`
- `InvoiceDocument`

## Main services

- `VendorService`
- `PurchaseOrderService`
- `GoodsReceiptService`
- `ApprovalWorkflowService`
- `PriceVarianceService`

## Suggested approval state machine

`PENDING -> APPROVED`

Alternative path:

`PENDING -> REJECTED`

Optional multi-step path:

`PENDING_MANAGER -> PENDING_AUDITOR -> PENDING_OWNER -> APPROVED`

## Core flow: submit purchase order

1. validate vendor and line items
2. save PO in draft or submitted state
3. create approval request if threshold/rule demands it
4. publish `purchase_order.submitted`

## Core flow: receive goods

1. validate PO exists
2. record GRN lines
3. compare GRN price against PO price
4. create approval or variance flag if needed
5. create stock receipt movement
6. publish `goods_receipt.recorded`

## 11. CRM LLD

## Main entities

- `Customer`
- `CustomerTag`
- `CustomerTagAssignment`
- `CustomerVisit`
- `MemberProfile`
- `ManualRedemption`
- `CustomerMergeLog`

## Main services

- `CustomerService`
- `CustomerLookupService`
- `CustomerMergeService`
- `CustomerProjectionService`
- `ManualRedemptionService`

## Identity rule

- `phoneNormalized` is unique for customers

## Core flow: auto-create customer on bill settlement

1. consume `bill.settled`
2. read phone from bill payload
3. if customer exists, update metrics
4. else create customer
5. append customer visit
6. update `customer_profile_projection`

## Core flow: manual redemption

1. validate customer/member exists
2. capture benefit text and value
3. link to bill if available
4. persist manual redemption
5. publish `manual_redemption.recorded`

## 12. Aggregator Inbox LLD

## Main entities

- `AggregatorOrder`
- `AggregatorOrderLine`
- `AggregatorStatusLog`

## Main services

- `AggregatorWebhookService`
- `AggregatorOrderService`
- `AggregatorStatusPushService`

## Core flow: receive aggregator order

1. validate webhook signature if supported
2. map vendor payload to internal schema
3. store aggregator order
4. publish `aggregator.order_received`
5. expose in unified inbox query

## 13. Audit LLD

## Main entities

- `AuditLogEntry`

## Main services

- `AuditService`
- `AuditQueryService`

## Required fields

- event type
- actor
- subject type
- subject ID
- outlet
- device
- reason if required
- before/after snapshots where relevant

## Write strategy

- primary business action commits
- outbox event persists in same transaction
- audit subscriber writes immutable audit row

## 14. Reporting Projection LLD

## Projection tables

- `outlet_live_state_projection`
- `customer_profile_projection`
- `sales_summary_projection`
- `inventory_alert_projection`

## Main services

- `SalesProjectionUpdater`
- `CustomerProjectionUpdater`
- `InventoryProjectionUpdater`
- `CockpitQueryService`

## Projection update strategy

- consume domain events
- apply upsert logic
- keep handlers idempotent
- permit replay rebuild

## 15. Database Concurrency Rules

- use optimistic locking on frequently edited masters
- use database transactions for order and billing commands
- use `SELECT ... FOR UPDATE` or equivalent for bill number allocator
- approval transition methods must verify current state before update

## 16. Error Handling Design

## Standard domain exceptions

- `PermissionDeniedException`
- `ValidationException`
- `BusinessRuleConflictException`
- `ResourceNotFoundException`
- `IdempotencyConflictException`
- `OfflineSyncConflictException`

## API mapping

- permission denied -> `403`
- invalid input -> `422`
- stale state -> `409`
- missing resource -> `404`

## 17. Security Filters

Spring filter chain should include:

1. correlation ID filter
2. authentication filter
3. device context filter
4. outlet context filter
5. authorization interceptor
6. audit-sensitive request marker

## 18. Testing Design

### Unit tests

- pricing rules
- permission checks
- tax calculation
- stock deduction logic
- approval transitions

### Integration tests

- login flow
- create order to bill settlement
- outbox event publish
- bill settle creates CRM projection
- stock deduction on sale
- manual redemption persistence

### Offline sync tests

- duplicate command replay
- FIFO order preservation
- reconnect after crash
- sync conflict surfacing

## 19. First Implementation Sequence

1. common package, auth, org, device context
2. Flyway schema and core entities
3. outbox and audit infrastructure
4. menu and pricing
5. order and billing thin slice
6. offline command sync
7. inventory deduction
8. CRM auto-create
9. purchases and approvals
10. projections and cockpit
