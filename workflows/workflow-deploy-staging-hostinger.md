---
title: /deploy-staging-hostinger
description: Assist with staging deploy to Hostinger via GitHub Actions + SSH.
---

## Step 1 — Confirm branch and pipeline

1. Ask me:
   - Which branch should trigger the staging deploy? (e.g. `staging`).
2. Check CI config files (e.g. `.github/workflows/*`) for the staging workflow.
3. Summarize:
   - Which workflow file handles staging.
   - On which events it runs.
   - What it does (build, docker, ssh, etc.).

---

## Step 2 — Pre-deploy checks

1. Suggest checks:
   - Tests passing locally.
   - Lint/build passing.
2. Propose commands to run locally before pushing.

---

## Step 3 — Trigger deploy

1. Describe:
   - How to push the branch.
   - How to manually trigger the workflow from GitHub UI (if supported).
2. Ask me to send:
   - A link or screenshot of the running workflow.
   - Or the text log of a failing step.

---

## Step 4 — Debug failing step (if any)

1. Identify which job/step failed.
2. Explain in simple terms what that step is doing.
3. Propose a fix:
   - For code issues (tests, builds).
   - For infra issues (SSH, permissions, disk, env vars).

---

## Step 5 — Post-deploy validation

1. Suggest:
   - URLs to hit on staging.
   - Basic smoke tests to perform (API + frontend).
2. Help me write a short deploy note (Markdown) summarizing:
   - What changed.
   - How to test.
   - Known issues.
