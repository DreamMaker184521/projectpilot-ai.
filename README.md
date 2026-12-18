# ProjectPilot AI

**AI-powered project management automation toolkit** built with React, TypeScript, FastAPI, and PostgreSQL.

ProjectPilot AI helps project managers and planners organize projects, track tasks, identify schedule risks, and generate concise project reports with an optional AI assistant.

> Status: early-stage open-source foundation. This repository provides a working starter product, not a claim of production certification or existing user adoption.

## Features

- JWT-based registration and login
- Project and task management
- Project dashboard with progress indicators
- Task due-date and overdue-risk detection
- AI project assistant and report generation (optional OpenAI-compatible API)
- PostgreSQL persistence with SQLAlchemy
- Docker Compose development environment
- Backend tests with pytest
- Frontend React + TypeScript + Vite

## Architecture

```text
projectpilot-ai/
├── backend/              # FastAPI API, SQLAlchemy models, services, tests
├── frontend/             # React + TypeScript application
├── docs/                 # Architecture and deployment notes
├── docker-compose.yml
├── .env.example
└── LICENSE
```

## Quick start with Docker

Requirements: Docker Desktop / Docker Engine and Docker Compose.

```bash
git clone https://github.com/YOUR_USERNAME/projectpilot-ai.git
cd projectpilot-ai
cp .env.example .env
# Edit SECRET_KEY and, optionally, OPENAI_API_KEY in .env
docker compose up --build
```

Open:
- Frontend: http://localhost:5173
- API docs: http://localhost:8000/docs
- Health check: http://localhost:8000/health

The API creates database tables on startup for this starter release. For a production deployment, use the migration workflow documented in `docs/DEPLOYMENT.md` and add Alembic migrations before making schema changes.

## Local development

### Backend

```bash
cd backend
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell
# .venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp ../.env.example .env
uvicorn app.main:app --reload
```

By default, the backend expects PostgreSQL. To use SQLite locally, set:

```env
DATABASE_URL=sqlite:///./projectpilot.db
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Set `VITE_API_URL=http://localhost:8000` in `frontend/.env.local` if your API runs elsewhere.

## First use

1. Open the frontend and create an account.
2. Sign in.
3. Create a project.
4. Open the project and add tasks with due dates and priorities.
5. Use the AI Assistant page to ask for a project summary or generate a report.

The AI assistant works in deterministic fallback mode when no API key is configured. Add `OPENAI_API_KEY` and optionally `OPENAI_MODEL` to enable AI responses through the OpenAI API.

## API overview

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/api/auth/register` | Create account |
| POST | `/api/auth/login` | Get access token |
| GET | `/api/projects` | List current user's projects |
| POST | `/api/projects` | Create project |
| GET | `/api/projects/{id}` | Project details |
| PATCH | `/api/projects/{id}` | Update project |
| DELETE | `/api/projects/{id}` | Delete project |
| GET | `/api/projects/{id}/tasks` | List project tasks |
| POST | `/api/projects/{id}/tasks` | Create task |
| PATCH | `/api/tasks/{id}` | Update task |
| DELETE | `/api/tasks/{id}` | Delete task |
| GET | `/api/insights/risks` | List overdue and at-risk tasks |
| POST | `/api/ai/assistant` | Ask the project assistant |
| POST | `/api/ai/report/{project_id}` | Generate project report |

Interactive API documentation is available at `/docs`.

## Security notes

- Change `SECRET_KEY` before deployment.
- Use HTTPS in production.
- Keep `.env` and API keys out of Git.
- Configure `CORS_ORIGINS` to your actual frontend origin.
- This starter uses access tokens without refresh-token rotation. Add refresh tokens, rate limiting, email verification, audit logging, and account recovery before a public production launch.
- AI prompts are sent to the configured AI provider when enabled. Do not submit confidential project data unless your organization has approved that provider and data flow.

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and follow the code of conduct.

## License

MIT. See [LICENSE](LICENSE).
