# AI-Powered Lead Qualification & CRM Pipeline

An end-to-end automation that receives inbound leads, uses a locally-hosted LLM to qualify and score them, writes structured results to a CRM (Google Sheets), and alerts the sales team in Slack — all without manual triage.

## Problem it solves

Sales teams waste time manually reading every inbound inquiry to figure out which leads are worth prioritizing. This workflow automates that triage: every lead is instantly scored, summarized, and routed to the team with a recommended next action, so reps only spend time on conversations, not sorting.

## Architecture

```
Webhook (lead submission)
        │
        ▼
Ollama Chat Model (local LLM, llama3.2)
        │
        ▼
Basic LLM Chain (lead qualification prompt)
        │
        ▼
Code in JavaScript (parses & repairs AI's JSON output)
        │
        ▼
Google Sheets (append row — CRM)
        │
        ▼
Slack (team notification)
```

## How it works

1. **Webhook trigger** — receives a POST request with lead details (name, email, company, message). In production this would be wired to a website form, landing page, or ad platform.

2. **AI qualification (Ollama + llama3.2, self-hosted)** — the lead's message is passed to a locally-hosted LLM with a structured prompt instructing it to return:
   - `lead_score` (1–10)
   - `priority` (High / Medium / Low)
   - `intent_summary`
   - `budget_mentioned`
   - `recommended_action`

   Running the model locally via Ollama (rather than a paid API) keeps the workflow fully functional with zero per-request cost — useful for high-volume lead intake or cost-sensitive clients.

3. **Response parsing (JavaScript)** — local LLMs occasionally produce near-valid JSON (a missing quote, a stray brace). This node extracts the JSON object, repairs common formatting issues, and falls back to regex extraction per field if parsing still fails — so the workflow never breaks on a malformed AI response.

4. **CRM write (Google Sheets)** — the structured lead data is appended as a new row, creating a running, queryable lead log.

5. **Team alert (Slack)** — a formatted message is posted to a Slack channel with the full AI analysis, so the sales team sees qualified, prioritized leads in real time.

## Example output

| Lead | Score | Priority | Recommended Action |
|---|---|---|---|
| "Looking for CRM automation, 50-person team, $5000/month budget" | 8 | High | Schedule follow-up call |
| "Just wondering what your product does, not sure yet" | 4 | Medium | Schedule a call or demo |
| "Need automation for 200+ employees, $20,000/month, urgent" | 9 | High | Call ASAP to discuss solution |

The AI correctly differentiates urgency and budget signals across varied inputs rather than scoring everything the same.

## Tools used

- **n8n** (self-hosted via Docker) — workflow orchestration
- **Ollama** (llama3.2) — local LLM inference, no API cost
- **Google Sheets API** — CRM storage
- **Slack API** — team notifications
- **JavaScript** — response parsing and error handling

## Notes on self-hosting

This workflow runs on a self-hosted n8n instance (Docker Compose, see `docker-compose.yml`) rather than n8n Cloud — giving full control over data, no subscription cost, and the option to swap the LLM provider (local Ollama, Claude, OpenAI, etc.) without platform restrictions. The same setup can be deployed to a VPS for an always-on production instance.

## Setup

1. Run n8n via Docker: `docker compose up -d`
2. Import `workflow.json` into n8n
3. Configure credentials: Ollama connection, Google Sheets OAuth2, Slack Bot Token
4. Update the Google Sheet ID and Slack channel in the relevant nodes
5. Activate the workflow and send a POST request to the webhook URL with lead JSON

## Files

- `workflow.json` — exportable n8n workflow (credentials stripped)
- `docker-compose.yml` — self-hosted n8n setup used for this project
