# HLD.md

## Purpose

This High Level Design defines the Phase 1 architecture for the KCPL Hospitality Platform. It converts the PRD into a buildable technical shape for a Java and Spring Boot implementation.

## 1. Goals

Phase 1 must deliver:

- offline-capable POS and billing
- menu management
- recipes and inventory
- purchases and approvals
- aggregator order inbox
- roles, permissions, and audit
- owner cockpit v1
- basic CRM

## 2. Architectural Principles

- single codebase for one staff and owner PWA
- modular monolith backend for speed and consistency
- multi-outlet-ready from day one
- rules-as-data instead of hardcoded constants
- append-only audit trail
- local-first POS behavior
- event-driven integration between modules
- read models for dashboards and aggregate views

## 3. System Context

Primary actors:

- cashier
- captain
- steward
- manager
- storekeeper
- purchaser
- accountant
- auditor
- owner
- super-admin

Primary external dependencies:

- aggregator middleware
- SMS/OTP provider
- object storage
- local print agent on POS devices

## 4. High Level Architecture

```mermaid
flowchart TD
    A["PWA Clients"] --> B["API / Load Balancer"]
    B --> C["Spring Boot Modular Monolith"]
    C --> D["PostgreSQL"]
    C --> E["Redis"]
    C --> F["Object Storage"]
    C --> G["Aggregator Middleware"]
    C --> H["SMS / OTP Provider"]
    A --> I["IndexedDB Offline Store"]
    A --> J["Local Print Agent"]
```

## 5. Major Components

### Frontend PWA

Surfaces rendered from one frontend codebase:

- POS terminal
- captain app
- manager console
- owner cockpit
- back-office console
- admin console

Core frontend responsibilities:

- device-aware UI rendering
- local caching of menu and reference data
- offline order capture
- IndexedDB command outbox
- sync status visibility
- print agent communication for POS devices

### Backend application

One Spring Boot application with bounded internal modules:

- Auth and RBAC
- Organization and outlet config
- Menu
- POS and Billing
- Inventory
- Purchases and Approvals
- CRM
- Aggregator Inbox
- Owner Cockpit
- Audit
- Reporting
- Integration

### Database

PostgreSQL stores:

- transactional records
- master data
- configuration
- audit logs
- outbox events
- read models

### Cache

Redis stores:

- menu cache
- rules cache
- OTP state
- session/rate-limit state
- short-lived coordination locks

### Object storage

Stores:

- item images
- vendor invoice files
- export files
- generated documents

## 6. Module Boundaries

### Auth and RBAC

Responsibilities:

- user identity
- password and PIN auth
- role and permission evaluation
- outlet-scoped access control
- optional TOTP

Exposes:

- authentication service
- permission check service
- outlet access resolver

### Menu

Responsibilities:

- categories
- items
- variants
- addons
- channel pricing
- availability
- tax mapping
- printer routing metadata

Exposes:

- menu lookup service
- pricing resolution service

### POS and Billing

Responsibilities:

- order lifecycle
- KOT generation
- bill generation
- split and merge bill flows
- payments
- refunds
- reprints
- day close

Exposes:

- order command service
- billing service
- payment service

### Inventory

Responsibilities:

- raw materials
- recipes
- stock balance tracking
- stock movements
- daily counts
- wastage
- internal transfers

Exposes:

- deduct stock service
- stock availability service
- stock movement service

### Purchases and Approvals

Responsibilities:

- vendor master
- purchase orders
- GRN
- invoice upload metadata
- approval chains
- variance tracking

Exposes:

- purchase workflow service
- approval workflow service

### CRM

Responsibilities:

- customer profile
- phone-based identity
- visit history
- tags
- merge
- member base data
- manual redemption audit

Exposes:

- customer lookup service
- customer update service

### Aggregator Inbox

Responsibilities:

- webhook/event intake from middleware
- unified order queue
- accept/reject flow
- kitchen handoff
- outlet-level status sync

### Audit

Responsibilities:

- append-only event audit
- reason capture
- actor and device metadata
- admin and PII access logging

### Owner Cockpit and Reporting

Responsibilities:

- live sales summaries
- outlet comparisons
- alerts
- report queries backed by read models

## 7. Data Flow Model

### Synchronous flows

Used for:

- login
- menu fetch
- order creation
- bill settlement
- permissions checks

### Asynchronous flows

Used for:

- read model updates
- CRM updates from settled bills
- notifications
- audit fan-out if implemented separately
- aggregator reconciliation

## 8. Offline POS Design

Offline behavior is a top-level architectural requirement.

### Local state

The PWA stores in IndexedDB:

- active carts and orders
- menu snapshot
- command outbox
- sync checkpoints
- device registration metadata

### Sync pattern

```mermaid
sequenceDiagram
    participant U as User Device
    participant L as IndexedDB
    participant A as API
    participant D as PostgreSQL

    U->>L: Save command with UUID
    U->>L: Apply optimistic local state
    Note over U,L: Works offline
    U->>A: Replay queued command on reconnect
    A->>D: Persist transaction + outbox event
    A-->>U: Command accepted
    U->>L: Mark as synced
```

### Offline guarantees

- no write is lost across app restart
- writes replay FIFO per device
- all writes are idempotent
- conflicts are surfaced for manager review

## 9. Read Model Strategy

Denormalized read models reduce expensive cross-module joins.

Phase 1 read models:

- `outlet_live_state_projection`
- `customer_profile_projection`
- `sales_summary_projection`
- `inventory_alert_projection`

These are updated by outbox-driven subscribers.

## 10. Strong Consistency Boundaries

The following operations must be atomic and server-enforced:

- bill number allocation
- approval state transition
- day-close lock
- strict stock deduction when enabled

## 11. Deployment Topology

```mermaid
flowchart LR
    A["PWA on POS / Mobile / Desktop"] --> B["LB / Nginx"]
    B --> C["Spring Boot App"]
    C --> D["PostgreSQL Primary"]
    C --> E["Redis"]
    C --> F["S3 / MinIO"]
    C --> G["Background Worker Threads"]
```

## 12. Security Model

- phone is customer identity
- user identity is separate from device identity
- every operational action captures actor and device
- passwords hashed with Argon2id
- PIN hashes stored separately
- all endpoints enforce RBAC server-side
- sensitive views are audit logged

## 13. Key Risks

- offline billing and sync complexity
- printer agent reliability
- approval workflow edge cases
- inventory correctness during outages
- report correctness under eventual consistency

## 14. Recommended Build Sequence

1. auth, outlets, roles, permissions, device registry
2. audit framework and event outbox
3. menu and pricing
4. offline POS thin slice
5. billing and payments
6. inventory and recipes
7. CRM
8. purchases and approvals
9. owner cockpit and reports
10. aggregator inbox

## 15. Phase 1 Exit Condition

The system is Phase 1-ready when one pilot outlet can:

- take and settle orders
- operate during short internet outages
- print receipts and KOTs
- track inventory by recipe
- run approvals and audit trails
- auto-create customer records
- provide live owner visibility
