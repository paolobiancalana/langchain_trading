---
title: /docker-maintenance
description: Maintain the Dockerized dev stack: frontend, api, postgres, fastapi-ai, ner.
---

## Step 1 — Check current stack

1. Ask me to run `docker ps` and paste the output.
2. Classify containers into:
   - core (db, redis, queues)
   - services (frontend, api, fastapi-ai, ner)
3. Highlight containers that:
   - Are restarting.
   - Have exited with error.
   - Are not running but should.

---

## Step 2 — Clean up

Propose a safe cleanup plan:

1. Suggest commands for:
   - Stopping the stack.
   - Removing **only** containers of this project.
   - Pruning unused images/volumes **if I explicitly confirm**.
2. Explain briefly what each command does.

---

## Step 3 — Rebuild and restart

1. Suggest commands to:
   - Rebuild images (`docker compose build`).
   - Bring up the stack (`docker compose up -d`).
2. If errors are likely (e.g. missing env, port conflicts), point them out before running.

---

## Step 4 — Health verification

1. For each service, suggest:
   - URL or command to check health (e.g. `/health`, `/api/health`, etc. if known).
2. Ask me to paste any failing health outputs, then help debug them.
