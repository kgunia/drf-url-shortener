# drf-url-shortener

Simple URL shortener with a REST API.

## Tech stack

- Python 3.12+, Django 5.2 LTS
- PostgreSQL
- uv (package manager)

## Project structure

```
apps/
├── core/           # Domain logic
└── users/          # Custom user model

config/
├── settings/
│   ├── base.py     # Shared settings
│   ├── local.py    # Development overrides
│   ├── prod.py     # Production overrides
│   └── test.py     # Test overrides
├── urls.py
└── wsgi.py
```

## Development

```bash
uv sync --all-extras
cp .env.sample .env
uv run python manage.py migrate
uv run python manage.py runserver
```

## Pre-commit

```bash
uv run pre-commit install
```

## Testing

```bash
uv run pytest
```

## Type checking

```bash
uv run mypy apps/
```
