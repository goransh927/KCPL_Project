 # KCPL Hospitality Platform Phase 1 HLD and Build Plan

## 1. What the PRD is really asking for

Phase 1 is not a simple POS app. It is an operations platform with these hard requirements:

- Single PWA for all staff and owner surfaces
- Offline-first POS for up to 24 hours
- Multi-outlet-ready from day one
- Immutable audit log retained for 7 years
- Rules-as-data, not hardcoded business rules
- Event-driven module integration with read models

That means the safest architecture is:

- Frontend: one PWA
- Backend: modular monolith first, not microservices
- Database: PostgreSQL
- Cache: Redis
- Object storage: S3-compatible storage
- Async integration: transactional outbox plus background workers

## 2. Recommended stack

### Backend

- Java 21
- Spring Boot
- Spring Web
- Spring Security
- Spring Data JPA
- Flyway
- PostgreSQL driver
- Redis client
- Testcontainers

### Frontend

- React + TypeScript
- Vite
- PWA service worker
- IndexedDB for offline queue and local state

### Infra

- PostgreSQL as primary system of record
- Redis for cache, rate limiting, short-lived locks, OTP/session support
- Amazon S3 in Mumbai region or MinIO in India-hosted infra for files
- Docker for local development
- Nginx or cloud load balancer

## 3. Why this architecture

### Use a modular monolith first

For one month, microservices will slow you down.

Use one backend deployable with clear internal modules:

- auth-rbac
- pos-billing
- menu
- inventory
- purchases
- aggregator
- crm
- audit
- reporting
- admin-config

This gives:

- fast development
- one database transaction boundary where needed
- easier debugging
- simple deployment
- future option to extract services later

### Use PostgreSQL as the main database

PostgreSQL is the best fit because you need:

- strong ACID transactions
- relational integrity across POS, billing, inventory, CRM, approvals
- JSONB for flexible rules-as-data and audit before/after snapshots
- partitioning for large audit and transaction tables

Do not split into many databases on day one.

### Use Redis as cache, not as source of truth

Redis should be used for:

- menu and pricing cache
- owner cockpit read cache
- OTP and session data
- rate limiting
- short-lived approval and sync coordination

Do not store critical offline transactions only in Redis.

### Use object storage for files

Use object storage for:

- item images
- invoice uploads
- purchase invoice scans
- exported reports
- audit attachments if added later

Keep file metadata in PostgreSQL and binaries in object storage.

## 4. High-level design

```text
PWA Clients
  |- POS Terminal
  |- Captain App
  |- Manager Console
  |- Owner Cockpit
  |- Admin Console
       |
       v
API Gateway / Load Balancer
       |
       v
Spring Boot Modular Monolith
  |- Auth + RBAC
  |- POS + Billing
  |- Menu
  |- Recipes + Inventory
  |- Purchases + Approvals
  |- Aggregator Inbox
  |- Basic CRM
  |- Owner Cockpit APIs
  |- Audit Log
  |- Rules Configuration
  |- Outbox Worker / Scheduler
       |
       +--> PostgreSQL
       +--> Redis
       +--> S3 Object Storage
       +--> Aggregator Middleware
       +--> SMS/OTP Provider
       +--> Local Print Agent on POS devices
```

## 5. Data architecture

### Primary database choice

Use PostgreSQL with these logical schemas:

- `identity`
- `catalog`
- `orders`
- `inventory`
- `purchases`
- `crm`
- `reporting`
- `config`
- `audit`
- `integration`

### Core table groups

#### Identity and access

- users
- roles
- permissions
- role_permissions
- user_role_assignments
- outlet_access
- device_registry
- sessions

#### Outlet and organisation

- organisations
- outlets
- outlet_groups
- outlet_group_membership
- business_day_rules

#### POS and billing

- tables
- orders
- order_items
- kot_tickets
- bills
- bill_items
- payments
- refunds
- discount_events
- day_close

#### Menu

- categories
- items
- item_variants
- addon_groups
- addons
- channel_pricing
- tax_rules
- printer_routing_rules

#### Recipes and inventory

- raw_materials
- units
- recipes
- recipe_lines
- stock_balances
- stock_movements
- stock_counts
- wastage_logs
- transfer_requests

#### Purchases

- vendors
- purchase_orders
- purchase_order_lines
- grn
- grn_lines
- approval_requests
- approval_steps
- invoice_documents

#### CRM

- customers
- customer_phones
- visits
- customer_tags
- member_profiles
- manual_redemptions

#### Audit and integration

- audit_log
- outbox_events
- inbox_events
- sync_conflicts
- idempotency_keys

### Partitioning strategy

From day one, partition large tables monthly:

- audit_log
- bills
- payments
- stock_movements
- outbox_events

This will help with long retention and reporting.

## 6. Offline-first design

This is the most critical part of the whole system.

### Client-side offline model

Use IndexedDB inside the PWA for:

- active order state
- menu snapshot
- local device config
- local outbox of commands
- sync checkpoints

### Sync pattern

Use command-based sync:

1. Client creates command with UUID
2. Save command in local IndexedDB outbox
3. Apply optimistic local state
4. When online, send commands FIFO to backend
5. Backend stores command result and publishes outbox event
6. Client marks command synced

### Important rules

- Every offline write must be idempotent
- Every command must carry device id, outlet id, actor id, timestamp, UUID
- Bill numbering must be collision-safe
- Offline conflicts must go to manager review, never silently disappear

## 7. Eventing design

You do not need Kafka in month one.

Use PostgreSQL outbox pattern:

- business transaction commits
- corresponding event saved in `outbox_events`
- worker reads outbox and processes subscribers
- projections update read models

This is enough for:

- audit logging
- CRM auto-update on bill settlement
- owner cockpit projections
- notification triggers
- inventory reactions

Later, if scale demands it, you can move outbox dispatch to Kafka.

## 8. Recommended cache design

Use Redis for these only:

- menu cache by outlet
- active rules cache
- dashboard aggregates cache
- OTP storage
- login throttling counters
- short-lived lock tokens

Do not use Redis for:

- audit log
- offline queue
- final order state
- bill numbering source of truth

## 9. Recommended storage design

### Best production choice

- Amazon S3 in `ap-south-1` Mumbai for production

Use it for:

- item images
- vendor invoices
- exports
- receipt PDFs if generated
- reconciliation files

### Lower-cost alternative

- MinIO on India-hosted VM for early staging or cost-sensitive pilots

But for production, S3 is safer and simpler.

## 10. Module build order

Do not build by PRD chapter order only. Build by dependency order.

### Step 1

Foundation:

- repo setup
- CI/CD
- environments
- STACK.md
- coding conventions
- module boundaries

### Step 2

Core master data:

- organisations
- outlets
- outlet groups
- users
- roles
- permissions
- devices

### Step 3

Rules engine as data:

- business day config
- approval thresholds
- tax rules
- channel pricing
- role permission matrix

### Step 4

Offline POS spike:

- PWA shell
- IndexedDB storage
- local order cart
- offline outbox
- sync status indicator
- local print agent handshake

### Step 5

Menu and catalog:

- categories
- items
- variants
- addons
- channel pricing
- outlet availability

### Step 6

POS order flow:

- create order
- add items
- KOT generation
- hold and recall
- split bill
- settle bill
- reprint
- void and refund with audit

### Step 7

Inventory:

- raw materials
- recipe mapping
- stock deduction on sale
- stock movements
- daily stock count
- wastage

### Step 8

CRM:

- auto customer creation from bill
- customer profile
- visit history
- spend summary
- search and merge
- manual redemption audit

### Step 9

Purchases and approvals:

- vendors
- PO
- GRN
- invoice upload
- approval chain
- price variance detection

### Step 10

Owner cockpit and reports:

- live sales
- outlet comparison
- top items
- stock alerts
- variance alerts

### Step 11

Aggregator inbox:

- middleware webhook ingestion
- unified queue
- accept or reject
- kitchen routing
- stock-out sync

## 11. What should be the very first step

The first step is not coding billing screens.

The first step should be:

### Phase 0 architecture foundation in 3 days

Day 1:

- freeze Phase 1 MVP scope
- write `STACK.md`
- define module boundaries
- decide database, cache, storage, hosting

Day 2:

- finalise ERD for core modules
- define event catalog
- define audit event format
- define offline command model

Day 3:

- create backend skeleton
- create frontend PWA skeleton
- create local Docker environment
- prove offline order save and sync spike

If you skip this and directly build POS screens, rework will be very high.

## 12. One-month execution plan

## Week 1: foundation and architecture

- final scope lock for month-one MVP
- HLD, ERD, API conventions
- Spring Boot project setup
- React PWA setup
- PostgreSQL, Redis, S3 wiring
- auth, outlet, role, permission skeleton
- audit framework skeleton
- offline storage spike

## Week 2: POS thin slice

- menu management
- order creation
- KOT flow
- billing
- cash settlement
- receipt printing via print agent
- offline queue and reconnect sync

## Week 3: operations modules

- recipes
- stock deduction
- stock counts
- customer auto-create
- customer 360 basic view
- manual redemption audit
- vendor and PO basics

## Week 4: hardening and pilot prep

- approvals
- cockpit basic dashboard
- aggregator middleware integration
- reports
- reconciliation testing
- role and permission validation
- UAT fixes
- pilot deployment checklist

## 13. Realistic scope warning

One month is realistic for:

- architecture foundation
- working MVP
- one-outlet pilot-ready thin slice

One month is not realistic for full PRD-complete Phase 1 if the team is small.

If your team is:

- 1 to 2 engineers: target only MVP POS + menu + inventory core + auth + audit
- 3 to 5 engineers: target pilot-grade Phase 1 subset
- 6+ engineers with strong product and QA support: most of Phase 1 becomes possible, but still tight because offline POS is hard

## 14. My final recommendations

If I were starting this project for your PRD, I would choose:

- Architecture: modular monolith
- Backend: Java 21 + Spring Boot
- Frontend: React PWA + IndexedDB
- Database: PostgreSQL
- Cache: Redis
- Object storage: Amazon S3 in Mumbai
- Async pattern: PostgreSQL outbox + workers
- Hosting: India region cloud infra
- Reporting: read models plus scheduled aggregates

## 15. Suggested immediate deliverables

Before writing feature code, create these 6 artifacts:

- `STACK.md`
- `HLD.md`
- `ERD.md`
- `EVENT_CATALOG.md`
- `API_CONVENTIONS.md`
- `PHASE1_BACKLOG.md`

These will save you a lot of confusion later.
