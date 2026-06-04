# ERD.md

## Purpose

This document lists the core Phase 1 entities and the relationships needed for the KCPL Hospitality Platform.

## 1. Modeling Rules

- every primary business entity uses a UUID primary key
- every transactional record includes `outlet_id`
- business identifiers like bill number are not primary keys
- configuration can be scoped by organization, outlet group, or outlet
- soft deactivation is preferred over hard delete for referenced records

## 2. Logical Schemas

- `identity`
- `org`
- `catalog`
- `orders`
- `inventory`
- `purchases`
- `crm`
- `config`
- `audit`
- `integration`
- `reporting`

## 3. Core Entities

### Organization and outlet

- `organizations`
- `outlets`
- `outlet_groups`
- `outlet_group_membership`
- `devices`
- `business_day_rules`

### Identity and access

- `users`
- `roles`
- `permissions`
- `role_permissions`
- `user_role_assignments`
- `user_outlet_access`
- `auth_sessions`

### Menu and catalog

- `categories`
- `items`
- `item_variants`
- `addon_groups`
- `addons`
- `item_addon_group_map`
- `channel_pricing`
- `tax_rules`
- `item_availability`
- `printer_routing_rules`

### POS and billing

- `service_tables`
- `orders`
- `order_items`
- `order_item_modifiers`
- `kot_tickets`
- `kot_ticket_lines`
- `bills`
- `bill_items`
- `payments`
- `refunds`
- `discount_events`
- `day_close_records`

### Inventory

- `units`
- `raw_materials`
- `recipes`
- `recipe_lines`
- `stock_balances`
- `stock_movements`
- `stock_counts`
- `wastage_logs`
- `stock_transfers`

### Purchases and approvals

- `vendors`
- `purchase_orders`
- `purchase_order_lines`
- `goods_receipts`
- `goods_receipt_lines`
- `approval_requests`
- `approval_steps`
- `invoice_documents`

### CRM

- `customers`
- `customer_tags`
- `customer_tag_assignments`
- `customer_visits`
- `member_profiles`
- `manual_redemptions`
- `customer_merge_log`

### Audit and integration

- `audit_log`
- `outbox_events`
- `inbox_events`
- `idempotency_keys`
- `sync_conflicts`

### Reporting projections

- `outlet_live_state_projection`
- `customer_profile_projection`
- `sales_summary_projection`
- `inventory_alert_projection`

## 4. Relationship Summary

### Organization and outlet relationships

- one `organization` has many `outlets`
- one `outlet_group` belongs to one `organization`
- one `outlet_group` has many `outlet_group_membership` rows
- one `device` belongs to one `outlet`
- one `business_day_rule` can be scoped to organization, outlet group, or outlet

### Identity relationships

- one `user` can have many `user_role_assignments`
- one `role` can have many `role_permissions`
- one `permission` can be assigned to many roles
- one `user` can have access to many outlets

### Menu relationships

- one `category` has many `items`
- one `item` has many `item_variants`
- one `item` can map to many `addon_groups`
- one `item_variant` can have many `channel_pricing` rows by channel and scope

### POS relationships

- one `order` has many `order_items`
- one `order_item` can have many modifiers
- one `order` can create many `kot_tickets`
- one `order` resolves to one `bill` in the normal case
- one `bill` has many `bill_items`
- one `bill` has many `payments`
- one `bill` can have many `refunds`

### Inventory relationships

- one `raw_material` belongs to one unit definition
- one `recipe` belongs to one `item_variant`
- one `recipe` has many `recipe_lines`
- one `stock_balance` is scoped by `raw_material` and `outlet`
- one `stock_movement` affects one `raw_material` at one `outlet`

### Purchases relationships

- one `vendor` has many `purchase_orders`
- one `purchase_order` has many `purchase_order_lines`
- one `goods_receipt` belongs to one `purchase_order`
- one `approval_request` can have many `approval_steps`

### CRM relationships

- one `customer` can have many `customer_visits`
- one `customer` can have many assigned tags
- zero or one `member_profile` belongs to one `customer`
- one `manual_redemption` belongs to one `customer`, optionally one `bill`

## 5. Text ER Diagram

```mermaid
erDiagram
    organizations ||--o{ outlets : has
    organizations ||--o{ outlet_groups : has
    outlet_groups ||--o{ outlet_group_membership : includes
    outlets ||--o{ devices : maps

    users ||--o{ user_role_assignments : has
    roles ||--o{ user_role_assignments : assigned
    roles ||--o{ role_permissions : grants
    permissions ||--o{ role_permissions : defined
    users ||--o{ user_outlet_access : scoped
    outlets ||--o{ user_outlet_access : allows

    categories ||--o{ items : groups
    items ||--o{ item_variants : offers
    items ||--o{ item_addon_group_map : supports
    addon_groups ||--o{ item_addon_group_map : attached
    item_variants ||--o{ channel_pricing : priced_by

    outlets ||--o{ orders : receives
    orders ||--o{ order_items : contains
    orders ||--o{ kot_tickets : emits
    kot_tickets ||--o{ kot_ticket_lines : has
    orders ||--|| bills : settles_to
    bills ||--o{ bill_items : contains
    bills ||--o{ payments : paid_by
    bills ||--o{ refunds : reversed_by

    item_variants ||--o{ recipes : recipe_for
    recipes ||--o{ recipe_lines : consumes
    raw_materials ||--o{ recipe_lines : ingredient
    raw_materials ||--o{ stock_balances : tracked_as
    raw_materials ||--o{ stock_movements : moves
    outlets ||--o{ stock_balances : scoped
    outlets ||--o{ stock_movements : scoped

    vendors ||--o{ purchase_orders : supplies
    purchase_orders ||--o{ purchase_order_lines : contains
    purchase_orders ||--o{ goods_receipts : fulfilled_by
    goods_receipts ||--o{ goods_receipt_lines : contains
    approval_requests ||--o{ approval_steps : reviewed_by

    customers ||--o{ customer_visits : makes
    customers ||--o{ customer_tag_assignments : tagged
    customer_tags ||--o{ customer_tag_assignments : assigns
    customers ||--o| member_profiles : may_have
    customers ||--o{ manual_redemptions : uses
    bills ||--o{ manual_redemptions : linked
```

## 6. Key Columns by Table Group

### Common columns

Use on most tables:

- `id UUID`
- `created_at TIMESTAMP WITH TIME ZONE`
- `updated_at TIMESTAMP WITH TIME ZONE`
- `created_by UUID`
- `updated_by UUID`
- `is_active BOOLEAN`

### Transactional tables

Also include where applicable:

- `outlet_id UUID`
- `device_id UUID`
- `business_day DATE` or business-day key
- `status`
- `version` for optimistic concurrency if needed

### Audit table

`audit_log` should include:

- `id`
- `event_type`
- `occurred_at`
- `actor_user_id`
- `subject_type`
- `subject_id`
- `outlet_id`
- `device_id`
- `reason`
- `before_json`
- `after_json`
- `ip_address`
- `correlation_id`

### Outbox table

`outbox_events` should include:

- `id`
- `aggregate_type`
- `aggregate_id`
- `event_type`
- `payload_json`
- `occurred_at`
- `published_at`
- `status`
- `retry_count`

## 7. Indexing Guidelines

Add indexes for:

- `users(login)`
- `customers(phone_normalized)`
- `bills(outlet_id, business_day)`
- `orders(outlet_id, status)`
- `payments(bill_id)`
- `stock_balances(outlet_id, raw_material_id)`
- `stock_movements(outlet_id, raw_material_id, created_at)`
- `audit_log(subject_type, subject_id)`
- `audit_log(outlet_id, occurred_at)`
- `outbox_events(status, occurred_at)`

## 8. Partitioning Guidelines

Partition by month from day one for:

- `audit_log`
- `bills`
- `payments`
- `stock_movements`
- `outbox_events`

## 9. Data Retention Notes

- audit retains 7 years minimum
- transactional history is never silently deleted
- referenced business entities are deactivated, not removed
