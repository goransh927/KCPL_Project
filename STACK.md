# STACK.md

## Purpose

This file records the initial technology decisions for the KCPL Hospitality Platform Phase 1 build. These choices are optimized for:

- fast Phase 1 delivery
- offline-first POS
- multi-outlet readiness from day one
- strong auditability
- future extraction into services if scale requires it

## Architecture Style

- Primary architecture: modular monolith
- Deployment style: single backend application plus background workers
- Frontend style: single Progressive Web App (PWA)
- Integration style: synchronous internal module APIs plus asynchronous domain events via outbox pattern

## Backend

- Language: Java 21 LTS
- Framework: Spring Boot 4.x
- Build tool: Gradle
- API style: REST JSON APIs
- Security: Spring Security
- Validation: Jakarta Bean Validation
- ORM: Spring Data JPA + Hibernate
- Schema migrations: Flyway
- Testing: JUnit 5, Testcontainers, MockMvc

## Frontend

- Language: TypeScript
- UI framework: React
- Build tool: Vite
- State strategy: feature-local state + query caching
- PWA support: service worker + installable manifest
- Offline persistence: IndexedDB
- Styling: Tailwind CSS or design-system tokens over CSS variables

## Data and Storage

### Primary relational database

- PostgreSQL 16+

Why:

- ACID transactions for billing, inventory, approvals
- relational integrity across modules
- JSONB for rules-as-data and audit snapshots
- partitioning support for high-volume tables

### Cache and ephemeral data

- Redis 7+

Use cases:

- menu and pricing cache
- rules cache
- OTP state
- session state if needed
- rate limiting counters
- short-lived coordination locks

Do not use Redis as the source of truth for orders, bills, payments, or audit logs.

### Object storage

- Production: Amazon S3 in India region
- Local development: MinIO

Use cases:

- menu item images
- purchase invoice uploads
- exported reports
- receipt PDFs if generated later
- operational attachments

## Messaging and Eventing

- Phase 1 event pattern: PostgreSQL transactional outbox
- Worker model: Spring scheduled/background workers
- Event subscribers: in-process handlers at first

Rationale:

- reliable event durability
- simpler than Kafka for first-month delivery
- supports read models, audit fan-out, notification triggers

## Infra and Deployment

- Containerization: Docker
- Local orchestration: Docker Compose
- Reverse proxy / ingress: Nginx or managed cloud load balancer
- Hosting region: India only
- Environments:
  - local
  - dev
  - staging
  - pilot-prod

## Observability

- Structured application logs
- Centralized log aggregation
- Metrics: Micrometer + Prometheus compatible sink
- Dashboards: Grafana compatible
- Error tracking: Sentry compatible or equivalent
- Health endpoints: Spring Boot Actuator

## Security

- Password hashing: Argon2id
- TLS everywhere on public traffic
- Encryption at rest for database and object storage
- Fine-grained RBAC enforced server-side
- Immutable audit log
- Optional TOTP for owner, accountant, auditor

## Offline Strategy

- One installable PWA for all surfaces
- IndexedDB for local order state and outbox
- FIFO command sync on reconnect
- idempotent command processing using client command UUID
- visible connectivity and sync status on every operational screen

## Module Layout

Backend modules:

- auth-rbac
- org-outlet-config
- menu
- pos-billing
- inventory
- purchases-approvals
- crm
- owner-cockpit
- aggregator-inbox
- audit
- reporting
- integration

## Initial Non-Goals for Phase 1 codebase

- no microservices split
- no Kafka
- no GraphQL
- no native Android or iOS apps
- no second primary database
- no event sourcing as the sole source of truth

## Decision Notes

- Modular monolith is the best fit for one-month execution and strong consistency boundaries.
- PostgreSQL is the system of record.
- Redis is only a performance and coordination layer.
- Object binaries live outside the main database.
- Offline POS is the highest-risk stream and must be proven early.
