# FastAPI Production Starter

A minimal, production-leaning FastAPI template you can clone and build on - typed settings, CORS configured from the environment, a health endpoint, and a clean app structure. No bloat.

## What's inside
- `app/main.py` - app with CORS wired from settings
- `app/config.py` - typed settings via `pydantic-settings` (env-driven)
- `app/routers/health.py` - a `/health` endpoint for load balancers
- Sensible `.gitignore`, `.env.example`, and a pinned `requirements.txt`

## Quickstart
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```
Then open http://localhost:8000/docs

## Before you ship
Run through the **[FastAPI Security Checklist](https://github.com/singhraj2062001/fastapi-security-checklist)**, and the full guide with code for each item: **[FastAPI Security Best Practices](https://www.navspace.dev/resources/fastapi-security-best-practices)**.

## About
Built by **[Navspace](https://www.navspace.dev)** - freelance Python backend, FastAPI, and AI integration development. Contributions welcome via issues and PRs.

## License
MIT
