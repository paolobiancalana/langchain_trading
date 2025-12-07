# Antigravity Dev Workflows

A collection of reusable **Antigravity Workflows** designed for a full-stack setup:

- **Frontend:** Next.js
- **Backend:** NestJS API
- **Database:** PostgreSQL (Docker)
- **AI services:** FastAPI + NER (spaCy)
- **Runtime:** Docker (one container per service)
- **Deploy:** GitHub Actions → SSH to Hostinger VPS (staging/production)

These workflows are meant to act as a _Swiss army knife_ for daily development:
they help you keep a consistent flow for coding, debugging, testing and deploying.

## How to use

1. Copy any `workflows/*.md` file into your Antigravity Workflows folder.
2. Adjust the `/workflow-name` to your preferences.
3. In Antigravity, run the workflow via the slash command, for example:
   - `/daily-dev-loop`
   - `/new-feature-next-nest`
   - `/deploy-staging-hostinger`

Each workflow is written to be:
- **Repeatable** – same steps every time.
- **Composable** – workflows can call other workflows.
- **Tool-aware** – assumes Docker, GitHub, and basic CLI tools.

Feel free to fork and adapt for your own stack.
