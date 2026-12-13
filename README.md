# MaltiAgent

MaltiAgent is a Django REST prototype that organizes a software brief into a sequence of planning, design, and documentation steps. The project API exposes individual step status and generated artifacts so a reviewer can inspect the results. Generated outputs are drafts, not verified requirements or production-ready code.

## How the repository is organized

| Directory | Role |
| --- | --- |
| `projects/` | Project records, step status, and output endpoints |
| `agents/` | Pipeline coordination, stage implementations, and tests |
| `provider_settings/` | Model-provider configuration |
| `config/` | Django, Celery, and Channels settings |

## Local development

Use Python 3.11 or later, PostgreSQL and Redis in an isolated development environment.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

Review the example settings and match the database and Redis connection details to your local services before running migrations. The Compose file defines only the PostgreSQL and Redis services, not the API or workers. Keep credentials outside version control and use synthetic requirements when testing a model provider.

```sh
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

The project API is mounted at `/api/projects/`, and provider configuration at `/api/provider/`. A complete pipeline run also needs configured model access and Celery workers listening on the queues in `config/settings.py`. The Django development server is not suitable for public deployment.

## Offline verification

```sh
python -m unittest agents.tests.test_context_manager -v
```

These context-manager tests use synthetic project inputs and do not require a database, queue, or external model credentials. They do not verify a complete pipeline run.
