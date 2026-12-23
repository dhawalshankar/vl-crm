# Security Policy

## Reporting a vulnerability

Do not disclose security vulnerabilities in a public issue.

Report them privately to the repository owner through GitHub by using the
repository's private vulnerability reporting feature, if enabled.

Please include:

- A clear description of the issue
- Steps to reproduce it
- The affected files or endpoints
- Potential impact
- Any suggested mitigation

## Security notes

- Never commit `.env`, credentials, WhatsApp tokens, or SQLite databases.
- Protect public deployments with HTTPS and a strong dashboard password.
- Use persistent storage for the database when deploying through containers or
  PaaS providers.
- Validate webhook signatures before processing WhatsApp events.
- Send template follow-ups only to opted-in leads.
