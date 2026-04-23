# Security Policy

## Reporting Vulnerabilities

Report security issues via [GitHub Issues](https://github.com/digitaloconnor/security-awareness-briefing/issues) or LinkedIn (digitaloconnor).

**Do not include credentials, API keys, or sensitive data in reports.**

## Data Handled

| Data | Source | Sent Externally? |
|------|--------|-----------------|
| RSS article titles, descriptions, URLs | Public feeds | Sent to OpenAI for summarisation |
| Article publication metadata | Public feeds | Sent to OpenAI |
| Formatted briefing text | GPT-4o output | Sent to Slack |
| Employee names or personal data | None | Not handled — workflow processes only public news content |

**What is NOT handled:** employee email addresses, internal company data, credentials, PII. All inputs are public RSS feeds.

**OpenAI data handling:** Article content from public RSS feeds is sent to the OpenAI API for summarisation. Review OpenAI's [data usage policy](https://openai.com/policies/api-data-usage-policies) before use, particularly if your organisation has restrictions on sending data to third-party AI APIs.

## Security Controls

- **No hardcoded credentials** — all API keys stored in n8n credential store or `.env`. `.env` is excluded from version control via `.gitignore`.
- **OpenAI credential** stored as n8n OpenAI credential type, not inline in JSON.
- **Slack credential** stored as n8n `slackApi` predefined credential type.
- **Public feeds only** — no authenticated data sources. No internal systems are queried.
- **Read-only** — the workflow reads RSS feeds and posts to Slack. It does not write to any database, modify any files, or take any actions with side effects beyond the Slack post.

## Network Exposure

**Outbound only:**
- 7 RSS feed endpoints (public HTTP/HTTPS, no auth)
- `api.openai.com` — article content for summarisation
- `slack.com/api/chat.postMessage` — formatted briefing delivery

**Inbound:** None. The trigger is a schedule (cron), not a webhook. No inbound network surface.
