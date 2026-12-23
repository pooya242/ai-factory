# AI Factory — Autonomous Multi-Agent Development Pipeline

Modular multi-agent AI software factory that decomposes user stories into structured tasks, orchestrates specialized AI agents (Analyst, UI/UX, Developer, QA), validates builds, and automates GitHub & Docker delivery.

## Workflow (v2.0)
1. **User Story & Software Analysis** — Extract pages, features, and technical/functional specs.
2. **UI Prototyping** — Generate visual prototypes and tune prompts iteratively.
3. **Task-Driven State Management** — Track all frontend/backend tasks via GitHub Issues/Projects.
4. **Automated Development & Live QA** — Implement tasks, validate in a live preview environment, and push verified code.
5. **Containerization & Deployment** — Build Docker containers and deploy to Linux servers.

## Setup
`ash
pip install -r requirements.txt
cp .env.example .env   # fill in your own API keys / tokens
python main.py
`

Or with Docker:
`ash
docker compose up -d --build
`
