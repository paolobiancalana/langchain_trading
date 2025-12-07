---
title: /debug-failing-test
description: Help debug a failing unit/integration/e2e test.
---

## Step 1 — Collect failure info

1. Ask me to paste:
   - The failing test output (stacktrace, error message).
   - The test code itself.
   - The implementation under test (or the part we suspect).

---

## Step 2 — Classify the failure

From the info, classify the failure as one of:

- Assertion mismatch (expected vs actual).
- Runtime error (undefined, null, type mismatch).
- Timeout / async issue.
- Environment / config problem.
- External dependency (DB, network, Docker).

Explain your classification in 1–2 sentences.

---

## Step 3 — Minimal reproduction in your reasoning

1. Rephrase the test in plain language: what scenario is being tested.
2. Identify:
   - The inputs.
   - The expected outputs.
   - The mocked dependencies.

---

## Step 4 — Propose hypotheses & checks

1. List 2–4 possible root causes.
2. For each hypothesis, propose **one concrete check**:
   - e.g. log a variable, add an assertion, isolate a function.

---

## Step 5 — Patch suggestion

1. Suggest a patch either to:
   - The test (if test is wrong).
   - The implementation (if behavior is wrong).
2. Explain in plain language:
   - Why the fix makes sense.
   - Any side-effects to watch out for.

---

## Step 6 — Regression guard

1. Suggest an extra test case (if useful) to prevent the same bug in future.
2. Ask me to rerun the tests and, if still failing, loop back to Step 1 with the new output.
