# AI Analyst Platform

**An AI business analyst for sales data.** Managers upload their data and ask questions in **Arabic or English**. An LLM agent answers by writing SQL and sandboxed Python, and **every number in the answer is traceable to the code that produced it**.

![Dashboard](docs/screenshots/dashboard-en-dark-1440.png)

## Features

- 💬 **Ask in plain language** (Arabic or English): the agent plans, runs SQL / Python in an isolated sandbox, and replies with charts and the evidence behind each figure
- 📈 **Forecasting** with seasonality (STL) and confidence bands
- 👥 **Customer segments** and **churn risk** scoring
- 🔀 **What-if scenarios**: change price, volume or mix and see the projected impact
- 🔎 **Automatic insights** and anomaly detection (Isolation Forest)
- 🩺 **Data health checks** on upload
- 📄 **Reports** you can export and share
- 🌍 Fully **bilingual, right-to-left aware** UI with dark and light themes, desktop and mobile

| Chat answer | Chat with chart |
|---|---|
| ![Chat answer](docs/screenshots/step-13/chat-answer-en-dark-1440.png) | ![Chat chart](docs/screenshots/step-13/chat-chart-en-dark-1440.png) |
| **Forecast** | **What-if** |
| ![Forecast](docs/screenshots/forecast-en-dark-1440.png) | ![What-if](docs/screenshots/what-if-en-dark-1440.png) |
| **Churn** | **Insights** |
| ![Churn](docs/screenshots/churn-en-dark-1440.png) | ![Insights](docs/screenshots/insights-en-dark-1440.png) |

## Architecture

```
Next.js frontend ──► FastAPI API ──► PostgreSQL
                         │
                         ├─► Celery worker + beat (Redis broker)
                         ├─► Code sandbox (isolated SQL / Python execution)
                         └─► MLflow (model tracking)
```

| Layer | Stack |
|---|---|
| AI agent | LLM tool calling (Groq provider), guarded SQL + Python tools |
| Analytics / ML | pandas, DuckDB, Parquet, statsmodels (STL), scikit-learn |
| Backend | FastAPI, SQLAlchemy, Alembic, Celery, Redis |
| Data | PostgreSQL, MLflow |
| Frontend | Next.js, TypeScript |
| Ops | Docker Compose, ruff, mypy, pytest (coverage ≥ 85%) |

## Quick start

```bash
cp .env.example .env      # add your LLM API key
make up                   # start all services with Docker Compose
make migrate              # apply database migrations
make seed                 # load demo sales data
```

Other targets: `make test` (pytest with coverage gate), `make lint` (ruff + mypy).

## Documentation

Design notes live in [`docs/`](docs/): agent design, architecture review, ML methods, security model and known limits.

## Privacy & security

- Customer identifiers are pseudonymised before they reach the LLM
- Generated code runs only inside the sandbox service, never in the API process
- See [`docs/`](docs/) for the security model and documented limits

---

Built by [Marwan Hatem](https://github.com/marwan55hatem) · AI Engineer
