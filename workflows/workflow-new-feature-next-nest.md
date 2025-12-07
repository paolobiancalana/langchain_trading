---
title: /new-feature-next-nest
description: Guide the implementation of a new feature across Next.js frontend and NestJS API.
---

## Step 1 — Understand the feature

1. Ask me for:
   - Link or description of the ticket / feature.
   - Which user story we are implementing.
   - Acceptance criteria.
2. Rewrite the feature as:
   - **Problem**
   - **User story**
   - **Acceptance criteria**
   - **Non-goals**

---

## Step 2 — Impact analysis

1. Ask which parts are impacted:
   - frontend (Next.js)
   - api (NestJS)
   - fastapi-ai
   - ner
   - db schema / migrations
2. Scan only relevant folders and output:
   - Existing endpoints / pages involved.
   - DTOs / types already available.
   - Gaps in the current architecture (e.g. missing types, duplicated logic).

---

## Step 3 — Branch & scaffolding

1. Propose a branch name: `feature/<short-kebab-ticket-name>`.
2. Show the exact commands:
   - `git checkout -b feature/<name>`
   - If needed, create minimal scaffolding files (e.g. new module, new route, new React component).
3. Ask me to confirm before we "lock in" the plan.

---

## Step 4 — Plan by layers

For each impacted layer, propose steps:

1. **API (NestJS)**
   - DTOs / types
   - Controller changes
   - Service logic
   - Unit tests
2. **Frontend (Next.js)**
   - Routing / page / route handlers
   - UI components
   - API client hooks
   - Integration tests / E2E (if applicable)
3. **DB / migrations (Postgres)**
   - Describe minimal schema changes.
   - Propose migration file name and structure (do not generate SQL unless asked).

Ask me to confirm the plan, then move to implementation.

---

## Step 5 — Implementation support

Repeat per micro-task:

1. Given the current file, help me:
   - Keep types centralized and reused.
   - Avoid implicit `any`.
   - Preserve existing patterns (guards, interceptors, hooks, etc.).
2. Suggest code patches and explain them in plain language.
3. When a part is done, mark it as `[x]` in a temporary checklist.

---

## Step 6 — Validation

1. Propose:
   - API tests (curl/Postman or automated).
   - Frontend manual checks (what to click, what to expect).
2. Help write or update tests:
   - Unit tests for Nest service/controller.
   - React/Next tests (if testing library is already in place).

---

## Step 7 — PR preparation

1. Summarize the feature implementation in 5–10 bullet points.
2. Generate:
   - A PR title.
   - A PR body template (Context, Changes, Testing, Risks).
3. Ask me if we need to update docs / README / OpenAPI and suggest minimal edits.
