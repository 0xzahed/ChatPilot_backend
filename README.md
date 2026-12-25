# ChatPilot backend

The API behind ChatPilot, a customer support and sales tool for Facebook, WhatsApp, Shopify and website chat. The dashboard is in [ChatPilot_Frontend](https://github.com/0xzahed/ChatPilot_Frontend).

## Features

- Workspaces, teams and accounts
- Shared inbox, customers and labels
- Products, orders and complaints
- Automation and AI replies
- Integrations and webhooks for Meta, WhatsApp and Shopify
- Website chat, analytics, billing and audit log

## Getting started

You need Python, PostgreSQL and Redis.

```bash
git clone https://github.com/0xzahed/ChatPilot_backend.git
cd ChatPilot_backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements/development.txt
cp .env.example .env
python manage.py migrate
python manage.py runserver
```

Fill in `.env` before running `migrate`. The API documentation is at `/api/docs/`.

## Tests

```bash
pytest
```

## Project structure

```text
apps/          one Django app per feature
common/        shared code
config/        settings and URLs
requirements/  Python packages
```

## Built with

Django 5, Django REST Framework, Channels, Celery, Redis and PostgreSQL.
