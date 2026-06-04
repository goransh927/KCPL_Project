# Setup Plan

This is the project-level setup plan for the KCPL Codex workspace.

The active backend repo is:
- [kcpl-phase1-backend](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend)

The detailed backend setup plan already exists here:
- [backend/SETUP_PLAN.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/SETUP_PLAN.md)

## Step 1: Read The Project Docs

Before setup, read:
1. [STACK.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/STACK.md)
2. [HLD.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/HLD.md)
3. [LLD.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/LLD.md)
4. [API_CONTRACT.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/API_CONTRACT.md)

## Step 2: Open The Backend Repo

Backend repo:
- [kcpl-phase1-backend](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend)

Then read:
1. [README.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/README.md)
2. [JUNIOR_DEV_GUIDE.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/JUNIOR_DEV_GUIDE.md)
3. [SETUP_PLAN.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/SETUP_PLAN.md)

## Step 3: Backend Local Setup

Required tools:
- Java 21
- Maven
- PostgreSQL

Important backend environment variables:

```bash
export KCPL_DB_URL=jdbc:postgresql://localhost:5432/kcpl_phase1
export KCPL_DB_USERNAME=postgres
export KCPL_DB_PASSWORD=postgres
export KCPL_JWT_SECRET=replace-this-with-a-long-random-secret
```

## Step 4: Run Backend

From the backend repo:

```bash
mvn spring-boot:run
```

If Maven needs Java 21 explicitly on this machine:

```bash
JAVA_HOME=/Users/a37606/Library/Java/JavaVirtualMachines/ms-21.0.11/Contents/Home mvn spring-boot:run
```

## Step 5: Open Swagger UI

When the app starts, open:
- `http://localhost:8080/swagger-ui.html`

## Step 6: Run Tests

From the backend repo:

```bash
JAVA_HOME=/Users/a37606/Library/Java/JavaVirtualMachines/ms-21.0.11/Contents/Home mvn -Dmaven.repo.local=.m2 test
```

## Step 7: First Junior Dev Tasks

Suggested safe first tasks:
- add one read-only endpoint
- add one new controller test
- improve Swagger docs
- add one repository method
- add validation to one request DTO

## Step 8: Use The Detailed Plan

For the full step-by-step junior setup and onboarding flow, use:
- [kcpl-phase1-backend/SETUP_PLAN.md](/Users/a37606/Documents/Codex/2026-06-03/files-mentioned-by-the-user-kcpl/kcpl-phase1-backend/SETUP_PLAN.md)

That file includes:
- exact setup order
- DB setup
- JWT login flow
- Swagger usage
- test commands
- week-by-week onboarding plan
