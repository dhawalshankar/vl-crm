# Contributing

Thank you for contributing to VartaLang CRM.

## Development setup

This project has no third-party Python dependencies.

```bash
cp .env.example .env
python -m unittest discover -s tests -v
python app.py serve
```

Set `DASHBOARD_PASSWORD` in `.env` before starting the local server.

## Making changes

- Keep the standard-library-only implementation unless a dependency is
  justified and reviewed.
- Add or update tests for behavior changes.
- Do not commit `.env`, SQLite databases, credentials, or WhatsApp tokens.
- Keep data collection consent-aware and avoid storing personal data unless
  required.

## Validation

Run the full test suite before opening a pull request:

```bash
python -m unittest discover -s tests -v
```

For deployment changes, also validate the Docker build:

```bash
docker build -t vl-crm .
```
