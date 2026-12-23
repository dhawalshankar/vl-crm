# Contributing

Thank you for contributing to VartaLang CRM.

Please keep contributions small, documented, and consent-safe.

```mermaid
flowchart LR
    A[Fork or branch] --> B[Make focused change]
    B --> C[Add or update tests]
    C --> D[Run local validation]
    D --> E[Open pull request]
    E --> F[CI and maintainer review]
    F --> G[Merge]
```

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

## Pull request guidelines

- Explain the real-world problem and the proposed behavior.
- Preserve SQLite compatibility and the no-third-party-dependency design.
- Add tests for authentication, consent, deduplication, data normalization,
  webhook handling, or CLI behavior when relevant.
- Do not include `.env`, SQLite database files, WhatsApp tokens, or personal
  lead data.
- Do not broaden website scraping beyond role-based corporate inboxes.
- Update [README.md](README.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
  for user-facing or architectural changes.
