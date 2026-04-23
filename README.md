# 🔐 RSS/OpenAI - Security Awareness Briefing

> **Daily AI-written security briefing delivered to Slack — written for humans, not security engineers.**

[![Status](https://img.shields.io/badge/Status-Active-green)]()
[![Category](https://img.shields.io/badge/Category-SecOps-red)]()
[![n8n](https://img.shields.io/badge/n8n-v1.121.3-orange)]()
[![License](https://img.shields.io/badge/License-MIT-lightgrey)]()

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Workflow Architecture](#-workflow-architecture)
- [Node Table](#-node-table)
- [Credentials Required](#-credentials-required)
- [Quick Start](#-quick-start)
- [Customisation](#-customisation)
- [Error Handling](#-error-handling)
- [Technologies Used](#️-technologies-used)
- [Known Limitations](#-known-limitations)
- [Changelog](#-changelog)
- [Contact](#-contact)

---

## 🎯 Overview

Every morning, this workflow pulls from 7 public security RSS feeds, filters for content relevant to non-technical employees, and hands it to GPT-4o with a single instruction: rewrite this for someone who doesn't know what a CVE is. The result is a Slack message with 5 plain-English stories, 3 actionable tips, and a single "remember this" takeaway — posted before the workday starts.

The target audience is marketing, sales, HR, and anyone whose job isn't security. That means no jargon, no exploit chains, no CVE numbers. Just "your Microsoft account may be at risk — here's what to do."

### Why This Matters
- **Alert fatigue is real** — security teams that blast technical advisories to all-staff get ignored. Plain English, curated relevance, and a consistent format change that.
- **No API keys for the data** — all 7 feeds are public RSS. The only paid service is OpenAI. Cost per run: ~$0.01.
- **Structurally non-alarmist** — GPT-4o is prompted explicitly to educate and empower, not scare. The tone is a colleague explaining something over coffee, not a CISO memo.

### Key Features
- ✅ 7 security RSS feeds fetched in parallel with per-feed fault isolation
- ✅ Keyword relevance scoring tuned for employee-facing content
- ✅ Plain-English rewrite via GPT-4o — jargon explicitly prohibited in the system prompt
- ✅ Slack Block Kit output with action buttons (security portal, phishing report)
- ✅ Graceful degradation: filtered-out-everything fallback passes top 10 through unfiltered

---

## 🏗️ Workflow Architecture

```
Schedule Trigger (Daily 9 AM)
      │
      ▼ (7 parallel fetches)
┌──────┬───────┬───────┬──────┬────────┬─────────┬──────┐
BC   Verge   Wired    GC   Krebs   SecMag   Okta
└──────┴───────┴───────┴──────┴────────┴─────────┴──────┘
      │
      ▼
Merge All News Sources
      │
      ▼
Parse & Normalize RSS Feeds
      │
      ▼
Filter Employee-Relevant Content
      │
      ▼
Prepare Data for AI  (sorts by relevance + date internally)
      │
      ▼
AI Agent: Employee Awareness (GPT-4o)
      │
      ▼
Format as Slack Blocks
      │
      ▼
HTTP Request: Post to Slack
      │
      ▼
Check Slack Success (ok === false?)
      │
      ├─ true ──▶ Slack DM Alert: Delivery Failed
      └─ false ─▶ (done)
```

---

## 📊 Node Table

| Node | Type | Purpose |
|------|------|---------|
| Daily at 9 AM | Schedule Trigger | Fires at 9 AM, fans out to all 7 RSS nodes in parallel |
| BleepingComputer RSS | HTTP Request | Fetches BleepingComputer security feed |
| The Verge (Cybersecurity) RSS | HTTP Request | Fetches The Verge cybersecurity feed |
| Wired (Security) RSS | HTTP Request | Fetches Wired security feed |
| Graham Cluley RSS | HTTP Request | Fetches Graham Cluley security blog |
| Krebs on Security RSS | HTTP Request | Fetches Krebs on Security feed |
| Security Magazine RSS | HTTP Request | Fetches Security Magazine feed |
| Okta Identity Blog RSS | HTTP Request | Fetches Okta identity and security blog |
| Merge All News Sources | Merge | Waits for all 7 feeds, combines into single stream |
| Parse & Normalize RSS Feeds | Code | Normalises RSS/Atom formats, deduplicates by URL, drops articles >3 days old, scores relevance |
| Filter Employee-Relevant Content | Code | Keyword filter for employee relevance; fallback to top 10 if over-filtered |
| Prepare Data for AI | Code | Sorts by relevance + date in one pass, builds structured prompt text |
| AI Agent: Employee Awareness | LangChain Agent | Orchestrates GPT-4o call with employee-focused system prompt |
| OpenAI Chat Model (GPT-4o) | LangChain LLM | GPT-4o language model — temperature 0.4 for consistent output |
| Format as Slack Blocks | Code | Parses AI JSON output into Slack Block Kit structure |
| HTTP Request: Post to Slack | HTTP Request | Posts Block Kit message to Slack via chat.postMessage API |
| Check Slack Success | IF | Checks `ok` field in Slack response; routes to alert on failure |
| Slack DM Alert: Delivery Failed | HTTP Request | Sends DM to workflow owner when Slack delivery returns ok: false |

---

## 🔑 Credentials Required

| Credential | Type | Used By |
|------------|------|---------|
| OpenAI API Key | OpenAI (via LangChain) | OpenAI Chat Model (GPT-4o) |
| Slack API Token | slackApi (predefined) | HTTP Request: Post to Slack |

---

## 🚀 Quick Start

### Prerequisites
- n8n instance (self-hosted or cloud), v1.121.3+
- OpenAI API key
- Slack app with `chat:write` scope installed to your workspace

### Setup Steps

**1. Import the workflow**
```bash
n8n import:workflow --input=security-awareness-briefing.json
```

**2. Configure credentials**

In n8n → Credentials, create:
- **OpenAI API** credential — attach to `OpenAI Chat Model (GPT-4o)`
- **Slack API** credential (`slackApi` type) — attach to `HTTP Request: Post to Slack`

**3. Set your Slack channel**

In `HTTP Request: Post to Slack`, update the `jsonBody` field:
```json
"channel": "#your-security-awareness-channel"
```

**4. Set your company URLs**

In `Format as Slack Blocks`, update:
- `YOUR_COMPANY_SECURITY_PORTAL` → your internal security resources URL
- `YOUR_COMPANY_DOMAIN` → your email domain for the phishing report button

**5. Test before activating**

Manually trigger the workflow. A well-formed run produces a Slack Block Kit message with 5 stories, 3 tips, and a key takeaway. If the AI output block is empty, check OpenAI credentials. If Slack returns an error, check the `ok: false` field in the HTTP response.

---

## ⚙️ Customisation

| What | Where | How |
|------|-------|-----|
| Delivery time | `Daily at 9 AM` | Change `triggerAtHour` (0–23) |
| Article age window | `Parse & Normalize RSS Feeds` | Change `threeDaysAgo` calculation |
| Relevance keywords | `Parse & Normalize RSS Feeds` | Add/remove from `employeeKeywords` array |
| Filter keywords | `Filter Employee-Relevant Content` | Add/remove from `relevantKeywords` / `excludeKeywords` |
| Number of stories in briefing | `Format as Slack Blocks` | Change `Math.min(5, ...)` and `Math.min(3, ...)` |
| AI tone/format | `AI Agent: Employee Awareness` | Edit the `systemMessage` |
| Add/remove RSS feeds | Duplicate any RSS node | Add new HTTP Request node and connect to Merge; update `numberInputs` |
| Slack channel | `HTTP Request: Post to Slack` | Change `channel` in `jsonBody` |

---

## 🛡️ Error Handling

**Per-feed isolation:** All 7 RSS nodes have `onError: continueRegularOutput`. A single failed or timed-out feed does not stop the run — the Merge node receives an empty input for that slot and continues.

**Over-filtering fallback:** If the keyword filter eliminates all articles (e.g. an unusually quiet news day), `Filter Employee-Relevant Content` passes the top 10 unfiltered articles through rather than producing an empty output.

**AI JSON parse failure:** If GPT-4o returns malformed JSON, `Format as Slack Blocks` catches the parse error and returns a fallback Slack message (`⚠️ Error parsing briefing`) rather than crashing.

**Slack delivery escalation:** If Slack returns `ok: false`, the `Check Slack Success` node routes to `Slack DM Alert: Delivery Failed`, which sends a direct message to the workflow owner. Configure the DM recipient user ID in that node before activating.

---

## 🛠️ Technologies Used

| Tool | Version | Purpose |
|------|---------|---------|
| n8n | v1.121.3 | Workflow orchestration |
| OpenAI GPT-4o | Latest | Plain-English rewrite and briefing generation |
| Slack Block Kit | — | Rich message formatting |
| RSS/Atom (public feeds) | — | Security news source |

### Why These Tools?

**GPT-4o** — The system prompt contains explicit rules about plain English and forbidden jargon. GPT-4o follows structured output instructions reliably. Temperature is set to 0.4 for consistency across daily runs — high enough to avoid robotic repetition, low enough to stay on format.

**RSS over news APIs** — All 7 feeds are public and require no API keys. This keeps operating cost to near-zero outside of OpenAI tokens. The downside is varied feed formats (RSS 2.0, Atom) which the normalisation code handles.

**HTTP Request for Slack (not the Slack node)** — Using `chat.postMessage` directly with Block Kit JSON gives full control over the message structure. The built-in Slack node has limitations when composing complex Block Kit layouts.

---

## ⚠️ Known Limitations

- No retry logic on failed RSS fetches — a consistently broken feed silently contributes nothing
- The Merge node waits for all 7 inputs — if a feed hangs at its 30s timeout, the whole run takes 30s+ before progressing
- Article deduplication is URL-based, not semantic — the same story from two sources will appear twice
- Relevance scoring is keyword-based and has no context — "Apple" in a food article would score as relevant due to brand matching
- No structured error log — failures are visible in n8n execution history only, not queryable
- Slack DM alert requires a valid Slack user ID in `Slack DM Alert: Delivery Failed` — defaults to a placeholder until configured
- Server timezone affects delivery time — verify `triggerAtHour: 9` resolves to 9 AM in your local timezone

---

## 📝 Changelog

See [changelog.md](changelog.md) for full version history.

**Latest:** v1.1 — 2026-04-23 — Removed redundant sort/merge nodes; added Slack delivery error escalation

---

## 📫 Contact

**Tony O'Connor**
- GitHub: [@digitaloconnor](https://github.com/digitaloconnor)
- n8n Instance: [automation.fioslabs.org](https://automation.fioslabs.org)

---

## 🔖 Tags

`#n8n` `#automation` `#security` `#secops` `#rss` `#openai` `#gpt4` `#slack` `#employee-awareness` `#security-briefing`

---

**⚡ Status**: Active | **🗂️ Category**: SecOps | **📅 Last Updated**: 2026-04-23
