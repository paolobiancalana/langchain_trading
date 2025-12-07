---
title: /db-migrations-postgres
description: Create, apply, and rollback PostgreSQL database migrations safely.
---

## Step 1 — Understand the schema change

1. Ask me:
   - What is changing? (new table, new column, alter type, add index, etc.)
   - Why is this change needed? (feature, bugfix, performance)
   - Is this a breaking change? (will existing code fail without it?)
2. Summarize the migration purpose in 1–2 sentences.

---

## Step 2 — Check current schema

1. Propose commands to:
   - Connect to Postgres: `docker exec -it <postgres-container> psql -U <user> -d <database>`
   - Show current tables: `\dt`
   - Describe table structure: `\d <table-name>`
2. Ask me to paste relevant schema info if needed.

---

## Step 3 — Draft migration

1. Suggest:
   - Migration file naming (timestamp + description, e.g. `20250107_add_users_email_index.sql`).
   - SQL statements for UP migration.
   - SQL statements for DOWN migration (rollback).
2. Explain:
   - Any potential risks (data loss, locking, performance impact).
   - Whether to run in transaction or not.

---

## Step 4 — Validate migration locally

1. Propose steps:
   - Apply migration to local dev DB.
   - Verify schema change: `\d <table-name>`
   - Test application code still works.
2. If using a migration tool (e.g. TypeORM, Prisma, Knex), suggest the correct commands:
   - Generate migration.
   - Run migration.
   - Rollback if needed.

---

## Step 5 — Prepare for production

1. Suggest:
   - Backup plan (snapshot, export).
   - Timing considerations (run during low traffic, or in maintenance window).
   - Whether to use blue-green deployment or rolling migration.
2. Generate a short migration runbook:
   - Commands to run.
   - How to verify success.
   - How to rollback if things go wrong.

---

## Step 6 — Post-migration verification

1. After applying, propose checks:
   - Schema matches expectation.
   - No errors in application logs.
   - Performance is acceptable (check query plans if adding indexes).
2. Document the change:
   - Update schema docs / ERD if applicable.
   - Add note to changelog or migration log.
