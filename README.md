# OELP Agricultural Platform

A full-stack agricultural management platform for farmers and platform operators. It combines a React dashboard with a Django REST API for managing farms, fields, crops, irrigation, reports, subscriptions, notifications, and support requests. The platform also includes Agribot, an AI assistant for agriculture-related questions.

## Live application

- **Web app:** [fullstack-agricultural-platform-das.vercel.app](https://fullstack-agricultural-platform-das.vercel.app/)
- **Backend API:** [oelp-backend-t8w3.onrender.com](https://oelp-backend-t8w3.onrender.com/)
- **Health check:** [oelp-backend-t8w3.onrender.com/health/](https://oelp-backend-t8w3.onrender.com/health/)

The backend root redirects to the API documentation. Render's free web services can take about a minute to wake after being idle.

## Features

- Farm, field, crop, soil, and irrigation management
- Role-based dashboards for end users and platform staff
- Analytics, reports, and CSV/PDF export
- Subscription and payment workflows, including Razorpay integration
- Notifications and support tickets
- Agribot agricultural Q&A with optional Groq, Hugging Face, or OpenAI providers

## Technology

| Layer | Tools |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Backend | Python, Django 4.2, Django REST Framework |
| Database | PostgreSQL |
| Frontend hosting | Vercel |
| Backend hosting | Render |

## Repository layout

```text
frontend/       React and TypeScript web application
oelp_backend/   Django project, API, and database models/migrations
src/            Additional frontend source retained in the repository
render.yaml     Render backend and PostgreSQL Blueprint
.env.example   Local development environment variable template
```

## Run locally

### 1. Configure the backend

Install Python 3.10 or later and PostgreSQL. From the repository root:

```powershell
Copy-Item .env.example .env
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r oelp_backend/requirements.txt
```

Edit `.env` with a new `DJANGO_SECRET_KEY` and your local PostgreSQL database credentials. For Agribot, set `GROQ_API_KEY` (recommended) or a key for another supported provider. Keep `.env` private; it is ignored by Git.

Start the API:

```powershell
Set-Location oelp_backend
python manage.py migrate
python manage.py runserver
```

The API is served at `http://localhost:8000`; API documentation is at `http://localhost:8000/api/docs/` and the health endpoint is `http://localhost:8000/health/`.

### 2. Start the frontend

In a second terminal:

```powershell
Set-Location frontend
npm install
$env:VITE_API_URL = "http://localhost:8000/api"
npm run dev
```

Open the Vite URL printed in the terminal (usually `http://localhost:5173`).

## Deployment

### Backend on Render

The root `render.yaml` describes the Django web service and its PostgreSQL database. Create or update the Render Blueprint from this repository. Configure secrets such as `GROQ_API_KEY`, `RAZORPAY_KEY_ID`, and `RAZORPAY_KEY_SECRET` in the Render service's Environment settings; do not commit secret values. The start command applies migrations before starting Gunicorn.

Render's Free PostgreSQL databases expire after 30 days, and Free web services can spin down after 15 minutes without inbound traffic. Check the current Render plan limits before relying on the free database for persistent production data.

### Frontend on Vercel

Set the Vercel project root directory to `frontend`, and define:

```text
VITE_API_URL=https://oelp-backend-t8w3.onrender.com/api
```

Redeploy the frontend after changing its environment variables.

## Agribot provider notes

The backend reads `GROQ_API_KEY`, `HUGGINGFACE_API_KEY` (or `HF_API_KEY`), and `OPENAI_API_KEY` (or `OPENAI_KEY`). Groq is tried first and currently uses `openai/gpt-oss-20b`. Provider model IDs can change over time; check the provider's active model list if requests begin returning the service-unavailable fallback. Agribot also requires the signed-in user's subscription to include the AI Assistant feature.

## Security

- Never commit `.env`, database URLs, API keys, or payment secrets.
- Use a unique Django secret key outside local development.
- Restrict environment settings and rotate any credential that has been exposed.
