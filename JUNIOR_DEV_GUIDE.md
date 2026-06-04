# Junior Dev Guide

This is the project-level onboarding guide for the KCPL Codex workspace.

The active backend repo for Phase 1 is:
- [kcpl-phase1-backend](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend)

The full backend guide already exists here:
- [backend/JUNIOR_DEV_GUIDE.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/JUNIOR_DEV_GUIDE.md)

## What This Project Contains

This KCPL workspace currently contains:
- architecture and planning docs
- API contract and LLD/HLD docs
- Phase 1 Java Spring Boot backend repo

Main backend modules already coded:
- auth
- org
- menu
- pos and billing
- inventory
- purchases and approvals
- CRM
- aggregator scaffold
- reporting scaffold

## Where A Junior Dev Should Start

Read in this order:
1. [STACK.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/STACK.md)
2. [HLD.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/HLD.md)
3. [LLD.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/LLD.md)
4. [API_CONTRACT.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/API_CONTRACT.md)
5. [kcpl-phase1-backend/README.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/README.md)
6. [kcpl-phase1-backend/JUNIOR_DEV_GUIDE.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/JUNIOR_DEV_GUIDE.md)

## Backend Repo Structure

Important backend locations:
- source: [src/main/java/com/kcpl/platform](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/src/main/java/com/kcpl/platform)
- migrations: [src/main/resources/db/migration](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/src/main/resources/db/migration)
- tests: [src/test/java/com/kcpl/platform](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/src/test/java/com/kcpl/platform)

## Important Notes

- Backend is a modular monolith.
- Auth is JWT based.
- Database is PostgreSQL with Flyway migrations.
- Swagger UI is available when the app is running.
- Offline sync is intentionally excluded from this backend version.

## Best Next Reading

If the junior developer wants the detailed explanation of the codebase, use:
- [kcpl-phase1-backend/JUNIOR_DEV_GUIDE.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/JUNIOR_DEV_GUIDE.md)

That file explains:
- what is implemented
- what is pending
- how security works
- how POS flow works
- how purchase flow works
- how CRM flow works
- which files to read first
