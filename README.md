# VartaLang CRM

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white" alt="Python 3.11 or newer">
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white" alt="SQLite database">
  <img src="https://img.shields.io/badge/Channel-WhatsApp-25D366?logo=whatsapp&logoColor=white" alt="WhatsApp channel">
  <img src="https://img.shields.io/badge/Deploy-Docker%20%7C%20Render-2496ED?logo=docker&logoColor=white" alt="Docker and Render deployment">
</p>

VartaLang CRM is a consent-aware lead and pipeline tool for VartaLang's
language learning, teaching, and hiring ecosystem. It brings manual records,
CSV imports, publicly discoverable company inboxes, and WhatsApp conversations
into one lightweight SQLite-backed system.

It is intentionally small: no Python framework, no JavaScript build, no
database server, and no paid runtime dependency. The app is suitable for a
small team that needs a usable CRM without operating a large infrastructure
stack.

## Why it exists

A language community usually receives opportunities through disconnected
channels: a spreadsheet, a WhatsApp message, an educator enquiry, a company
hiring request, or an email found on a public website.

That fragmentation creates real operational problems:

- no shared view of who has shown interest;
- duplicated or outdated contact records;
- unclear consent and follow-up eligibility;
- no consistent learner/educator/company classification;
- broadcast messages sent repeatedly;
- pipeline progress kept in personal notebooks or chat threads.

VartaLang CRM provides a small, auditable workflow for all of these needs.

```mermaid
flowchart LR
    A[Manual entry] --> D[(SQLite leads)]
    B[CSV campaign] --> D
    C[Company website] --> D
    E[WhatsApp conversation] --> D
    D --> F[Search, filter, and pipeline dashboard]
    D --> G[Opt-in-aware broadcasts]
    G --> H[Meta WhatsApp templates]
```

## Core workflows

### 1. Learner journey

```mermaid
sequenceDiagram
    participant L as Learner
    participant W as WhatsApp
    participant B as VartaLang CRM
    L->>W: Send hi
    W->>B: Signed webhook
    B->>W: Role menu
    L->>W: 1
    B->>W: Ask name
    L->>W: Name
    B->>W: Ask language
    L->>W: Language
    B->>W: Ask consent
    L->>W: YES or NO
    B-->>B: Store contact and consent state
```

Learners can opt in or out explicitly. A `STOP` or `UNSUBSCRIBE` message clears
consent and stops future broadcast eligibility.

### 2. Educator and company journeys

Educators provide their name and teaching language. Company contacts provide
their company/name and the language role they are hiring for. Both paths finish
with an explicit consent question.

### 3. Company discovery

The scanner is deliberately limited to role-based inboxes. It is not a people
directory or personal-contact scraper.

```mermaid
flowchart TD
    A[Read site list] --> B[Fetch robots.txt]
    B --> C{Allowed?}
    C -->|No or unreadable| D[Skip safely]
    C -->|Yes| E[Fetch up to 5 pages]
    E --> F[Find shared role inboxes]
    F --> G{Valid email and new lead?}
    G -->|Yes| H[(Store company lead)]
    G -->|No| I[Skip duplicate or invalid email]
```

## System overview

```mermaid
flowchart LR
    subgraph EntryPoints["Data entry"]
        UI[Protected dashboard]
        CSV[CSV import]
        SCAN[Website scanner]
        WA[WhatsApp webhook]
    end

    subgraph App["Python application"]
        APP[app.py]
        BOT[bot.py]
        DB[db.py]
        SCRAPER[scraper.py]
    end

    SQLITE[(SQLite)]
    META[Meta WhatsApp Cloud API]

    UI --> APP
    CSV --> APP
    SCAN --> SCRAPER
    WA --> APP
    APP --> BOT
    APP --> DB
    SCRAPER --> DB
    BOT --> DB
    DB --> SQLITE
    BOT --> META
    APP --> META
```

For detailed module responsibilities and data design, see
[ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Features

- Lead dashboard with search and role/status/consent filters
- Manual lead entry and inline pipeline status updates
- CSV import and formula-injection-safe CSV export
- Consent-aware learner, educator, and company WhatsApp flows
- Meta webhook verification and signed webhook handling
- Idempotent, role-targeted WhatsApp template broadcasts
- SQLite persistence, email/phone deduplication, and delivery deduplication
- `/health` endpoint for container and PaaS health checks
- Docker and Render deployment configuration

## Repository layout

```text
.
├── app.py                 # HTTP server, dashboard, CLI, CSV, and broadcasts
├── bot.py                 # WhatsApp conversations and Meta API calls
├── db.py                  # SQLite schema and data access
├── scraper.py             # Responsible role-email discovery
├── tests/test_app.py      # Standard-library integration/unit tests
├── docs/
│   └── ARCHITECTURE.md    # Detailed technical design
├── leads_template.csv     # CSV import example
├── sites.txt              # Scanner target list
├── Dockerfile
├── Procfile
├── render.yaml
├── .env.example
├── CONTRIBUTING.md
└── SECURITY.md
```

## Requirements

- Python 3.11 or newer
- SQLite support included with Python
- Docker for container builds, optional
- Meta WhatsApp credentials, optional outside WhatsApp features

The application has no third-party Python dependencies.

## Quick start

```bash
git clone https://github.com/dhawalshankar/vl-crm.git
cd vl-crm
cp .env.example .env
python app.py serve
```

Open `http://127.0.0.1:8000`.

- Username: `admin`
- Password: `DASHBOARD_PASSWORD` from `.env`

Set a strong dashboard password before exposing the server.

## Configuration

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `DASHBOARD_PASSWORD` | Yes for dashboard | None | HTTP Basic authentication password |
| `HOST` | No | `127.0.0.1` | Server listen interface |
| `PORT` | No | `8000` | Server listen port |
| `DB_PATH` | No | `leads.db` | SQLite database location |
| `WA_VERIFY_TOKEN` | Webhook setup | None | Meta verification challenge token |
| `WA_APP_SECRET` | Webhook setup | None | HMAC webhook signature secret |
| `WA_TOKEN` | Outbound setup | None | Meta WhatsApp API bearer token |
| `WA_PHONE_ID` | Outbound setup | None | WhatsApp business phone ID |
| `WA_API_VERSION` | Outbound setup | None | Meta Graph API version, for example `v22.0` |

The `.env` file is ignored by Git. Never commit real credentials or WhatsApp
tokens.

## Dashboard

<p align="center">
  <img src="docs/assets/vartalang-crm-dashboard.svg"
       alt="Illustration of the VartaLang CRM dashboard and lead pipeline"
       width="900">
</p>

The dashboard is the team's operational view. It supports:

- full-text search across name, email, phone, website, detail, and source;
- role filters: company, educator, learner, and unknown;
- pipeline filters: new, contacted, replied, pilot, won, and lost;
- opt-in filters;
- inline pipeline status updates;
- manual lead creation;
- CSV export with the active filters.

CSV export prefixes spreadsheet formula characters with an apostrophe to reduce
formula-injection risk.

## Import campaigns

```bash
python app.py import leads_template.csv "campaign-name"
```

Imported records require at least one valid email or phone number. Duplicate
records are ignored. Ten-digit phone numbers are assumed to be Indian and
normalized to `91XXXXXXXXXX`.

CSV headers supported:

```text
role,name,email,phone,website,detail
```

## Responsible website discovery

Create a line-separated target list:

```text
https://example-company.com
another-company.example
```

Then run:

```bash
python app.py scan sites.txt
```

The scanner respects `robots.txt`, reads only up to five pages per site, limits
links to role pages, applies a delay between requests, and stores only shared
role inboxes such as `hr@`, `careers@`, `info@`, and `support@`.

It does not attempt to discover personal names, scrape residential data, or
collect mobile numbers from websites.

## WhatsApp setup

1. Create a Meta app and add WhatsApp.
2. Register a business phone number.
3. Configure all `WA_*` environment variables.
4. Deploy the app behind HTTPS with a persistent SQLite disk.
5. Set the webhook URL to `https://your-host/webhook`.
6. Subscribe to the `messages` field.

The webhook verification endpoint uses `WA_VERIFY_TOKEN`. Incoming message
requests are checked against `WA_APP_SECRET` and the `X-Hub-Signature-256`
header.

Duplicate Meta message deliveries are recorded in `seen` and ignored.

## WhatsApp broadcasts

Preview a target set without sending:

```bash
python app.py broadcast TEMPLATE_NAME --dry-run
python app.py broadcast TEMPLATE_NAME learner --dry-run
```

Send an approved Meta template:

```bash
python app.py broadcast TEMPLATE_NAME
python app.py broadcast TEMPLATE_NAME company
```

Supported roles are `company`, `educator`, and `learner`. Sends target only
leads that:

- have opted in;
- have a valid stored phone number;
- have not already received that template.

## Tests

```bash
python -m unittest discover -s tests -v
```

The suite covers:

- database deduplication and normalization;
- WhatsApp consent and opt-out flows;
- webhook deduplication;
- targeted, idempotent broadcasts;
- CSV imports and formula escaping;
- scraper role-email filtering;
- dashboard authentication and CSRF handling;
- server and webhook security.

## Docker

```bash
docker build -t vl-crm .
docker run --rm -p 8000:8000 \
  --env-file .env \
  -v vl-crm-data:/data \
  vl-crm
```

The container listens on port `8000` and stores SQLite at
`/data/leads.db`.

## Render

`render.yaml` creates a Python web service with:

- `/health` as the health check;
- `/data/leads.db` on a 1 GB persistent disk;
- environment variables for host, database path, and secrets.

Set secrets in the Render dashboard rather than committing them to YAML.

## Security and consent

- Keep credentials out of source control.
- Use HTTPS for all public deployments.
- Protect the dashboard with Basic authentication and a strong password.
- Keep database storage outside the application image.
- Verify webhook signatures.
- Import and scrape data only for legitimate purposes.
- Broadcast only approved templates to opted-in leads.
- Honor `STOP` and `UNSUBSCRIBE` immediately.

See [SECURITY.md](SECURITY.md) for reporting.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup and validation guidance.

## License

No license is currently defined for this repository.
