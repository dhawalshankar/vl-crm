# VartaLang CRM

VartaLang CRM is a small, dependency-free lead management application for
VartaLang. It combines a SQLite-backed lead dashboard, CSV import/export,
consent-aware WhatsApp conversations, and a responsible company-email scanner.

The application uses only the Python standard library and SQLite. It is
designed to run locally or on a PaaS/container host without a frontend build
step or an external Python package installation.

## Features

- Lead dashboard with search and role/status/consent filters
- Manual lead entry and inline pipeline status updates
- CSV import and formula-injection-safe CSV export
- WhatsApp opt-in flow for learners, educators, and companies
- Meta webhook verification and signed webhook handling
- Idempotent, role-targeted WhatsApp template broadcasts
- SQLite persistence with duplicate and tombstone handling
- HTTP health check endpoint
- Docker and Render deployment configuration

## Repository layout

```text
.
├── app.py                 # HTTP server, dashboard, CSV, CLI, and broadcasts
├── bot.py                 # WhatsApp conversation and webhook logic
├── db.py                  # SQLite schema and data access
├── scraper.py             # Website and email scanner
├── tests/
│   └── test_app.py        # Standard-library integration/unit tests
├── leads_template.csv     # Example CSV import format
├── sites.txt              # Scanner target list
├── Dockerfile
├── Procfile
├── render.yaml
└── .env.example
```

## Requirements

- Python 3.11 or newer
- SQLite support included with Python
- Docker, optional for container deployment
- A WhatsApp/Meta setup, optional for dashboard and import use

No third-party Python dependencies are required.

## Local setup

```bash
git clone https://github.com/dhawalshankar/vl-crm.git
cd vl-crm
cp .env.example .env
python app.py serve
```

Open `http://127.0.0.1:8000` and sign in with:

- Username: `admin`
- Password: the value of `DASHBOARD_PASSWORD`

Set at least `DASHBOARD_PASSWORD` before exposing the server.

## Configuration

| Variable | Required | Default | Purpose |
|---|---:|---|---|
| `DASHBOARD_PASSWORD` | Yes | None | HTTP Basic authentication password |
| `HOST` | No | `127.0.0.1` | Listening interface |
| `PORT` | No | `8000` | Listening port |
| `DB_PATH` | No | `leads.db` | SQLite database path |
| `WA_VERIFY_TOKEN` | Webhook | None | Meta webhook verification token |
| `WA_APP_SECRET` | Webhook | None | Validates webhook signatures |
| `WA_TOKEN` | Outbound | None | WhatsApp Graph API access token |
| `WA_PHONE_ID` | Outbound | None | WhatsApp business phone ID |
| `WA_API_VERSION` | Outbound | `v22.0` in code | Graph API version |

Copy `.env.example` to `.env` for local development. `.env` is ignored by Git.
Never commit credentials or real WhatsApp tokens.

## Import leads

```bash
python app.py import leads_template.csv "campaign-name"
```

The CSV importer supports `role`, `name`, `email`, `phone`, `website`, and
`detail`. Duplicate leads are skipped, Indian 10-digit phone numbers are
normalized to `+91`, and opt-in status remains false for imported records.

## Scan company websites

Add one URL per line to `sites.txt`, then run:

```bash
python app.py scan sites.txt
```

The scanner:

- Reads `robots.txt`
- Keeps scans polite with a configurable delay
- Collects only shared role mailboxes such as `info@`, `hr@`, and `careers@`
- Uses source URLs and source text from pages for traceability

Do not use the scanner to collect personal data or bypass a website's robots
rules or terms of service.

## WhatsApp setup

1. Create a Meta app and configure a WhatsApp business number.
2. Set `WA_VERIFY_TOKEN`, `WA_APP_SECRET`, `WA_TOKEN`, `WA_PHONE_ID`, and
   `WA_API_VERSION`.
3. Deploy over HTTPS with persistent storage.
4. Configure the webhook URL as `https://your-host/webhook`.
5. Subscribe to the `messages` webhook field.

Send `hi` to the configured number and test the learner, educator, and company
paths. The bot does not opt a lead in without explicit consent.

## Follow-up broadcasts

Preview a broadcast:

```bash
python app.py broadcast TEMPLATE_NAME --dry-run
python app.py broadcast TEMPLATE_NAME learner --dry-run
```

Send a template to opted-in leads:

```bash
python app.py broadcast TEMPLATE_NAME
python app.py broadcast TEMPLATE_NAME company
```

Supported role filters are `company`, `educator`, and `learner`. Sent
`(lead_id, template)` pairs are recorded so a repeated template is not sent
twice to the same lead.

Use only approved Meta templates and send follow-ups only to consenting leads.

## Tests

Run the complete standard-library test suite:

```bash
python -m unittest discover -s tests -v
```

Tests cover database deduplication, bot flows, consent, broadcasts, imports,
CSV safety, scraping, webhook handling, authentication, and dashboard actions.

## Docker

Build and run:

```bash
docker build -t vl-crm .
docker run --rm -p 8000:8000 \
  --env-file .env \
  -v vl-crm-data:/data \
  vl-crm
```

The container stores SQLite data in `/data/leads.db`.

## Render

`render.yaml` defines a Python web service with a persistent disk mounted at
`/data` and a `/health` health check. Set secrets such as
`DASHBOARD_PASSWORD` and WhatsApp credentials in the Render dashboard.

## Security

- Keep `DASHBOARD_PASSWORD`, WhatsApp credentials, and `.env` private.
- Use HTTPS for public deployments.
- Keep persistent database storage outside the application image.
- Webhook requests require a valid Meta signature.
- Exported CSV values are guarded against spreadsheet formula injection.

Report security issues privately to the repository owner rather than opening a
public issue.

## License

No license is currently defined for this repository.
