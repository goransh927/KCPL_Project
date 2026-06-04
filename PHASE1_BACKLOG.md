# PHASE1_BACKLOG.md

## Purpose

This backlog turns the PRD into a practical Phase 1 build plan for a one-month execution window.

## Delivery Strategy

Target a pilot-ready MVP, not full long-tail completeness in the first month.

## Priority Labels

- P0: must exist for pilot
- P1: very important for pilot quality
- P2: can land after first pilot cut

## Epic 1: Project Foundation

### P0

- create backend repository structure
- create frontend PWA structure
- configure Docker Compose for PostgreSQL, Redis, MinIO
- add CI pipeline
- add Flyway migration setup
- add base Spring Boot modules
- add basic React routing and auth shell

### P0 acceptance

- local environment boots with one command
- backend starts successfully
- frontend starts successfully
- database migrations run successfully

## Epic 2: Identity, Roles, and Outlet Setup

### P0

- organization entity
- outlet entity
- outlet group entity
- device registration
- user login with password
- PIN re-auth flow
- role and permission model
- outlet-scoped access checks

### P1

- optional TOTP for privileged roles

### P0 acceptance

- user can log in
- user permissions are enforced server-side
- POS device is mapped to one outlet

## Epic 3: Audit and Outbox Foundation

### P0

- append-only audit table
- audit event writer
- transactional outbox table
- outbox publisher worker
- correlation ID propagation

### P0 acceptance

- bill and approval actions generate audit events
- outbox writes in same transaction as business action

## Epic 4: Rules-as-Data Foundation

### P0

- tax rules
- business-day rules
- outlet availability rules
- approval threshold rules
- channel pricing rules

### P1

- admin CRUD screens for rule maintenance

### P0 acceptance

- pricing and tax resolve from stored configuration
- no hardcoded approval thresholds in service logic

## Epic 5: Offline PWA Core

### P0

- installable PWA
- IndexedDB setup
- offline command outbox
- sync indicator
- reconnect replay worker

### P0 acceptance

- order can be captured without internet
- queued commands sync correctly on reconnect
- duplicate replay does not duplicate writes

## Epic 6: Menu Management

### P0

- categories CRUD
- items CRUD
- variants CRUD
- addon groups and addons
- outlet availability
- channel pricing

### P1

- printer routing categories
- item image upload

### P0 acceptance

- cashier can fetch active outlet menu
- different channels can resolve different prices

## Epic 7: POS and Billing

### P0

- create order
- add and remove items
- hold and recall order
- send KOT
- generate bill
- settle cash payment
- reprint bill with reason
- void bill with reason and approval

### P1

- split bill
- refund flow
- multiple payment modes
- day-close summary

### P0 acceptance

- order to settled bill flow works end-to-end
- KOT send is recorded
- audit captures void and reprint flows

## Epic 8: Print Agent Integration

### P0

- local print agent API contract
- bill print integration
- KOT print integration
- retry on printer unavailable

### P0 acceptance

- bill print request reaches agent
- KOT print request reaches agent
- failed print does not lose billing action

## Epic 9: Inventory and Recipes

### P0

- raw materials
- units
- recipe mapping
- stock balances
- stock movement ledger
- stock deduction on sale
- daily stock count
- wastage logging

### P1

- stock transfers between outlets or base store
- low-stock alerts

### P0 acceptance

- selling an item deducts mapped ingredients
- daily stock count can be recorded by storekeeper

## Epic 10: Basic CRM

### P0

- auto customer create from phone captured at bill
- customer profile view
- visit history
- spend summary
- tags
- member profile base entity
- manual redemption record

### P1

- customer merge
- export with audit

### P0 acceptance

- settled bill updates customer profile
- manual redemption is auditable

## Epic 11: Purchases and Approvals

### P0

- vendor master
- purchase order create
- purchase order submit
- goods receipt note
- invoice metadata upload
- approval request workflow
- approve and reject actions

### P1

- multi-stage approval chain
- price variance detection

### P0 acceptance

- PO to approval to GRN flow is functional
- approval actions are auditable

## Epic 12: Owner Cockpit v1

### P1

- live sales summary
- top selling items
- outlet comparison
- stock alerts
- variance alerts

### P1 acceptance

- dashboard reflects settled bill changes within acceptable lag

## Epic 13: Aggregator Inbox

### P1

- webhook receive from middleware
- unified aggregator order list
- accept and reject actions
- kitchen routing

### P2

- stock-out pushback
- settlement tracking basics

### P1 acceptance

- aggregator order can enter queue and be acted on

## Epic 14: Reports

### P1

- sales summary report
- item sales report
- payment summary report
- inventory movement report
- audit report
- customer summary report

## Suggested Month Plan

### Week 1

- Epic 1
- Epic 2
- Epic 3
- Epic 4
- Epic 5 foundation

### Week 2

- Epic 6
- Epic 7 P0
- Epic 8

### Week 3

- Epic 9
- Epic 10
- Epic 11 P0

### Week 4

- Epic 7 P1
- Epic 11 P1
- Epic 12
- Epic 13
- Epic 14
- testing and pilot hardening

## Testing Backlog

### P0

- auth permission tests
- bill settlement tests
- offline replay idempotency tests
- inventory deduction tests
- approval workflow tests
- audit log creation tests

### P1

- load tests for bill numbering
- sync conflict tests
- report correctness tests

## Recommended Pilot Cut

If time becomes tight, pilot should still include:

- login and RBAC
- menu management
- order create
- KOT send
- cash bill settle
- receipt print
- offline queue and sync
- inventory deduction
- customer auto-create
- audit logging

## Deferred if Necessary

- advanced split billing
- deep report set
- complex aggregator flows
- advanced owner cockpit polish
- multi-stage approval UX refinement
