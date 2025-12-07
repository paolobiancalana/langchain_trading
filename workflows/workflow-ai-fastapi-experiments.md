---
title: /ai-fastapi-experiments
description: Guide experimental AI/ML work with FastAPI + spaCy NER services.
---

## Step 1 — Define the experiment

1. Ask me:
   - What AI/ML capability are we testing? (e.g. new NER model, embeddings, classification)
   - Expected input/output format.
   - Success criteria for the experiment.
2. Summarize the experiment in 2–3 sentences.

---

## Step 2 — Environment check

1. Verify:
   - FastAPI container is running.
   - spaCy NER container is running.
   - Required models are loaded (check logs or `/health` endpoint).
2. Propose commands to:
   - Check container logs: `docker logs <container-name>`
   - Test endpoints: `curl http://localhost:<port>/health`

---

## Step 3 — Prototype endpoint

1. Suggest:
   - FastAPI route structure for the new experiment.
   - Input/output Pydantic models.
   - Where to place the code (new module vs existing service).
2. Ask me to confirm the API contract before implementation.

---

## Step 4 — Implementation support

1. Help implement:
   - Route handler with proper async/await patterns.
   - Integration with spaCy or other ML libraries.
   - Error handling for ML failures (model not loaded, invalid input, etc.).
2. Suggest logging and debugging points.

---

## Step 5 — Test the experiment

1. Propose:
   - Sample curl commands or Python test scripts.
   - Edge cases to test (empty input, malformed data, large payloads).
2. Help analyze results:
   - Parse model output.
   - Compare with expected behavior.
   - Identify false positives/negatives if applicable.

---

## Step 6 — Document findings

1. Generate a short experiment report:
   - What we tested.
   - Results (accuracy, performance, edge cases).
   - Next steps or productionization path.
2. Suggest:
   - Whether to keep as experimental endpoint.
   - Whether to merge into main API.
   - Whether to iterate further.
