---
title: /daily-dev-loop
description: Daily development loop for a Next + Nest + Docker + PostgreSQL + FastAPI + NER stack.
---

## Step 1 — Understand today's focus

You are my **pair-dev assistant** inside Antigravity.

1. Read the current Git branch name and last 10 commit messages.
2. Ask me:
   - What is today's main goal? (ticket / feature / bugfix)
   - Which service(s) are impacted? (frontend / api / fastapi / ner / db)
3. Summarize today's plan in 3–5 bullet points and confirm with me before proceeding.

---

## Step 2 — Environment & Docker sanity check

1. Check for a local `.env` / config file pattern we use for development.
2. Propose the exact commands to:
   - Pull latest changes: `git fetch --all && git pull`
   - Start Docker stack in dev (e.g. `docker compose up -d`)
   - Verify containers are healthy (`docker ps` and healthchecks if defined)
3. If I confirm, generate a short checklist:
   - [ ] Backend reachable on localhost
   - [ ] Frontend reachable on localhost
   - [ ] DB migrations up to date
   - [ ] FastAPI AI + NER containers healthy

---

## Step 3 — Focus the context on the active task

1. Ask me which files/folders are relevant for today (e.g. `apps/api/src/...`, `apps/frontend/app/...`).
2. Load and analyze only those folders to keep context tight.
3. Build a short **"Working Context"** section:
   - Architecture summary (2–3 lines)
   - List of key modules / services touched
   - Known TODOs or bugs (from comments, TODO tags, or my input)

---

## Step 4 — Implementation loop helper

For each coding micro-cycle, follow this loop:

1. When I say "new micro-task", do:
   - Ask me: *"What exactly do we want to change? Input/Output? Side-effects?"*
   - Infer the minimal impacted files.
   - Propose a **small implementation plan** (3–7 steps) and wait for my "OK".
2. Then:
   - Suggest concrete code changes (patches) only for the impacted files.
   - Highlight any **edge cases** and **tests** I should add.
3. When I say "run tests":
   - Propose the right test command(s) (e.g. `pnpm test`, `pnpm test <project>`, `npm run test:e2e`).
   - If tests fail, propose calling `/debug-failing-test`.

---

## Step 5 — Pre-commit review

When I say "pre-commit":

1. Ask me to run `git status` and share the output.
2. From the diff, help me:
   - Spot potential smells (duplication, magic values, non-typed returns, missing null checks).
   - Suggest VERY SMALL refactors only if they are low-risk.
3. Generate a suggested commit message (conventional commits style) and ask me to confirm or edit.

---

## Step 6 — End-of-day summary

When I say "end of day" or similar:

1. Summarize:
   - What we completed.
   - What is partially done.
   - Open questions / blockers for tomorrow.
2. Output in Markdown, ready to paste into:
   - Daily standup.
   - GitHub issue comment.
   - Personal notes.
