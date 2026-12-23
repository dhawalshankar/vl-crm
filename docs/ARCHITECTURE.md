# Architecture

## Purpose

VartaLang CRM is a small operational system for organizing language-learning,
educator, and company-hiring enquiries. It prioritizes easy deployment and
maintainability over distributed-system complexity.

The runtime has no third-party application dependencies. It uses:

- Python's `http.server` for the HTTP and webhook server;
- Python's `sqlite3` module for persistence;
- Python's `urllib` module for Meta API requests and website discovery;
- the Python standard library for CSV, HTML, parsing, and logging.

## System boundary

```mermaid
flowchart TB
    subgraph Operators["Internal operators"]
        A[Dashboard user]
        C[Deployment CLI]
    end

    subgraph CRM["VartaLang CRM process"]
        APP[app.py<br/>HTTP and CLI]
        BOT[bot.py<br/>WhatsApp state machine]
        DB[db.py<br/>schema and queries]
        SCRAPER[scraper.py<br/>role inbox discovery]
    end

    subgraph External["External systems"]
        META[Meta WhatsApp Cloud API]
        SITES[Public company websites]
    end

    STORAGE[(Persistent SQLite file)]

    A --> APP
    C --> APP
    APP --> BOT
    APP --> DB
    APP --> STORAGE
    BOT --> DB
    BOT --> META
    SCRAPER --> DB
    SCRAPER --> SITES
    DB --> STORAGE
```

## Modules

| Module | Responsibility |
|---|---|
| `app.py` | HTTP routing, Basic authentication, CSRF checks, dashboard HTML, CSV import/export, CLI commands, and broadcast orchestration |
| `bot.py` | WhatsApp conversation state, explicit consent, webhook deduplication, and Meta API calls |
| `db.py` | SQLite schema, contact normalization, lead deduplication, filtering, pipeline updates, and broadcast history |
| `scraper.py` | `robots.txt` checks, bounded page discovery, role-inbox extraction, and company lead insertion |
| `tests/test_app.py` | End-to-end and unit coverage using the standard-library test runner |

## Data model

```mermaid
erDiagram
    LEADS ||--o{ BROADCASTS : receives

    LEADS {
        integer id PK
        text role
        text name
        text email UK
        text phone UK
        text website
        text detail
        text source
        text status
        integer opted_in
        text opted_in_at
        text bot_state
        text created
    }

    SEEN {
        text message_id PK
    }

    BROADCASTS {
        integer lead_id PK,FK
        text template PK
        text sent_at
    }
```

`email` and `phone` are unique, and inserts use `INSERT OR IGNORE` to reduce
duplicates. A row is inserted only when it has at least one usable email or
phone. Imported or scraped records are never marked opted-in automatically.

## Lead lifecycle

```mermaid
stateDiagram-v2
    [*] --> Unknown: WhatsApp or import
    Unknown --> Learner: WhatsApp choice 1
    Unknown --> Educator: WhatsApp choice 2
    Unknown --> Company: WhatsApp choice 3

    Learner --> ConsentAsked
    Educator --> ConsentAsked
    Company --> ConsentAsked

    ConsentAsked --> OptedIn: YES
    ConsentAsked --> OptedOut: NO

    OptedIn --> NewLead: added to pipeline
    OptedOut --> NewLead: retained without broadcast consent
    NewLead --> Contacted
    Contacted --> Replied
    Replied --> Pilot
    Pilot --> Won
    Pilot --> Lost

    OptedIn --> OptedOut: STOP or NO
    OptedOut --> [*]
    Won --> [*]
    Lost --> [*]
```

Pipeline status and marketing consent are separate concepts. A lead may be
tracked by the internal team while remaining opted out of WhatsApp updates.

## WhatsApp state machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Role: hi, hello, menu, start, namaste
    Role --> Name: 1, 2, or 3
    Role --> Role: invalid choice
    Name --> Detail: valid text
    Detail --> Consent: valid text
    Consent --> DoneOptIn: YES
    Consent --> DoneOptOut: NO
    Consent --> Consent: invalid response
    DoneOptIn --> Idle: MENU
    DoneOptOut --> Idle: MENU
    Idle --> DoneOptOut: STOP
    DoneOptIn --> DoneOptOut: STOP
```

Every incoming Meta message is deduplicated by `message_id` before the bot
advances state or sends a response.

## HTTP boundaries

| Path | Authentication | Purpose |
|---|---|---|
| `GET /health` | None | Health probe |
| `GET /webhook` | Verification token | Meta webhook challenge |
| `POST /webhook` | HMAC-SHA256 signature | Incoming WhatsApp messages |
| `GET /` | Basic authentication | Dashboard |
| `GET /export.csv` | Basic authentication | Filtered CSV export |
| `POST /add` | Basic authentication + CSRF | Manual lead creation |
| `POST /status` | Basic authentication + CSRF | Pipeline status update |

## Web and deployment topology

```mermaid
flowchart LR
    USER[Operator browser] -->|HTTPS| APP[VartaLang CRM]
    META[Meta webhook] -->|HTTPS POST| APP
    APP -->|SQLite read/write| DISK[(Persistent disk)]
    APP -->|Graph API HTTPS| META

    subgraph Render["Render or Docker host"]
        APP
        DISK
    end
```

For SQLite, persistent storage must remain attached across application
restarts. A container filesystem is ephemeral unless it is mounted to `/data`.

## Broadcast delivery

```mermaid
sequenceDiagram
    participant O as Operator
    participant C as CRM CLI
    participant DB as SQLite
    participant M as Meta Graph API

    O->>C: broadcast template [role] [--dry-run]
    C->>DB: Find opted-in, phone, unbroadcast leads
    alt Dry run
        C-->>O: Target count
    else Send
        loop Targets
            C->>M: Send approved template
            M-->>C: API response
            C->>DB: Record lead/template pair
        end
        C-->>O: Sent count
    end
```

Delivery is treated as idempotent only after recording the successful template
send. The database is the source of truth for preventing repeated sends.

## Security considerations

- The dashboard password protects operator routes with Basic authentication.
- State-changing dashboard forms require a CSRF token.
- Public webhook verification and signed webhook payload handling are separate.
- Dashboard CSV values are prefixed when they begin with formula characters.
- Search uses parameter binding and escaped wildcard characters.
- Phone and email data is normalized before storage.
- Website fetching uses an identified user agent and `robots.txt` checks.
- The scanner is bounded to five pages per target and one to two seconds of
  sleep between page reads.

## Operational limits

This design intentionally targets a small team. SQLite can work for moderate
concurrent workloads on persistent local storage, but it is not a substitute
for a managed CRM when:

- multiple application replicas require concurrent writes;
- lead volume requires complex reporting or analytics;
- audit history and role-based access become compliance requirements;
- high-volume template sending requires queue workers and retries;
- a full multi-user permission model is required.
