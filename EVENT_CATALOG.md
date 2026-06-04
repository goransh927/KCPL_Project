# EVENT_CATALOG.md

## Purpose

This document defines the initial domain events for the KCPL Hospitality Platform Phase 1 build.

## 1. Eventing Principles

- every event has a stable event type
- events are durable before transaction commit completes
- subscribers must be idempotent
- events describe facts that already happened
- business identifiers are payload fields, not event identity

## 2. Event Envelope

All events follow this shape:

```json
{
  "eventId": "uuid",
  "eventType": "bill.settled",
  "aggregateType": "Bill",
  "aggregateId": "uuid",
  "occurredAt": "2026-06-03T10:15:30Z",
  "organizationId": "uuid",
  "outletId": "uuid",
  "actorUserId": "uuid",
  "deviceId": "uuid",
  "correlationId": "uuid",
  "idempotencyKey": "uuid",
  "payload": {}
}
```

## 3. Naming Convention

Pattern:

- `<entity>.<past_tense_action>`

Examples:

- `order.created`
- `kot.sent`
- `bill.settled`
- `stock.adjusted`

## 4. Phase 1 Core Events

### Auth and RBAC

- `user.logged_in`
- `user.login_failed`
- `user.locked`
- `role.assigned`
- `permission.changed`

Primary consumers:

- audit
- security monitoring

### Organization and config

- `outlet.created`
- `outlet.updated`
- `device.registered`
- `business_day_rule.changed`
- `pricing_rule.changed`
- `tax_rule.changed`

Primary consumers:

- audit
- cache invalidation
- admin projections

### Menu

- `category.created`
- `item.created`
- `item.updated`
- `item.activated`
- `item.deactivated`
- `variant.created`
- `variant.updated`
- `channel_pricing.changed`
- `item.availability_changed`

Primary consumers:

- cache invalidation
- owner cockpit
- audit

### POS and billing

- `order.created`
- `order.item_added`
- `order.item_removed`
- `order.held`
- `order.recalled`
- `kot.sent`
- `kot.cancelled`
- `bill.created`
- `bill.discount_applied`
- `bill.settled`
- `bill.reprinted`
- `bill.voided`
- `bill.refunded`
- `payment.recorded`
- `payment.refunded`
- `day_close.started`
- `day_close.completed`
- `day_close.locked`

Primary consumers:

- audit
- CRM projection
- owner cockpit projection
- reporting projection

### Inventory

- `recipe.created`
- `recipe.updated`
- `stock.deducted`
- `stock.count_recorded`
- `stock.adjusted`
- `stock.wastage_logged`
- `stock.transfer_created`
- `stock.low_alert_triggered`

Primary consumers:

- audit
- inventory projections
- owner cockpit alerts

### Purchases and approvals

- `vendor.created`
- `purchase_order.created`
- `purchase_order.submitted`
- `purchase_order.approved`
- `purchase_order.rejected`
- `goods_receipt.recorded`
- `invoice.uploaded`
- `approval.requested`
- `approval.approved`
- `approval.rejected`
- `price_variance.detected`

Primary consumers:

- audit
- owner cockpit
- notifications

### CRM

- `customer.created`
- `customer.updated`
- `customer.tagged`
- `customer.merged`
- `customer.exported`
- `member.enrolled`
- `manual_redemption.recorded`

Primary consumers:

- audit
- CRM projections
- cockpit metrics

### Aggregator inbox

- `aggregator.order_received`
- `aggregator.order_accepted`
- `aggregator.order_rejected`
- `aggregator.order_ready`
- `aggregator.stock_out_pushed`

Primary consumers:

- owner cockpit
- audit
- reporting

## 5. Initial Subscriber Map

### Audit subscriber

Subscribes to:

- all domain events

Writes to:

- `audit_log`

### CRM projection subscriber

Subscribes to:

- `bill.settled`
- `customer.created`
- `customer.updated`
- `customer.merged`
- `manual_redemption.recorded`

Writes to:

- `customer_profile_projection`

### Owner cockpit subscriber

Subscribes to:

- `order.created`
- `kot.sent`
- `bill.settled`
- `bill.voided`
- `price_variance.detected`
- `stock.low_alert_triggered`
- `aggregator.order_received`

Writes to:

- `outlet_live_state_projection`
- `sales_summary_projection`
- `inventory_alert_projection`

### Cache invalidation subscriber

Subscribes to:

- `item.updated`
- `item.availability_changed`
- `channel_pricing.changed`
- `business_day_rule.changed`
- `tax_rule.changed`

Actions:

- evict Redis keys

## 6. Event Payload Guidelines

Payloads must include enough data for downstream projections without forcing extra synchronous lookups on every subscriber.

Recommended payload fields:

- stable aggregate IDs
- outlet context
- business day
- operator summary
- customer ID when applicable
- display identifiers such as bill number

## 7. Idempotency Rules

- each event has one unique `eventId`
- subscribers record processed event IDs or use natural idempotent upserts
- replaying the same event must not duplicate writes

## 8. Outbox Processing Rules

- outbox rows are written in the same DB transaction as the business write
- background worker claims unpublished rows
- retries are exponential or scheduled with capped attempts
- poison events move to dead-letter state for manual review

## 9. Versioning Rules

- add fields compatibly when possible
- do not rename event types after publication
- if a breaking payload change is needed, publish a new event type version

Example:

- `bill.settled.v2`

## 10. Phase 1 Event Priorities

Must implement first:

- `order.created`
- `kot.sent`
- `bill.created`
- `bill.settled`
- `payment.recorded`
- `stock.deducted`
- `customer.created`
- `manual_redemption.recorded`
- `approval.requested`
- `approval.approved`
- `approval.rejected`
- `aggregator.order_received`
- `bill.voided`
- `bill.refunded`
