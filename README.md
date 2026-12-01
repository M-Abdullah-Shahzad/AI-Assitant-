# AI-Powered Calendar Assistant — n8n Workflow

![Automation](https://img.shields.io/badge/Automation-n8n-orange) ![LLM](https://img.shields.io/badge/LLM-Groq-black) ![Integration](https://img.shields.io/badge/Integration-Google%20Calendar%20%7C%20WhatsApp-blue)

An automation workflow designed to monitor Google Calendar events, use an LLM to interpret event context and send WhatsApp notifications. The repository contains an n8n workflow export and a small application/webhook component.

## Workflow architecture

```mermaid
flowchart TD
 A[Google Calendar event trigger] --> B[Normalize event details]
 B --> C[Groq AI analysis]
 C --> D[Determine notification/action]
 D --> E[WhatsApp notification]
 D --> F[Optional follow-up action]
 E --> G[Execution log]
 F --> G
```

## Capabilities described by the workflow
- Detect calendar events.
- Analyse event context through Groq.
- Trigger configured reminders/actions.
- Send WhatsApp notifications.
- Track workflow execution for troubleshooting.

## Repository contents
- `task2.json` — n8n workflow export.
- `app.py` — application/webhook component.
- `test_webhook.py` — webhook test helper.

## Requirements
- n8n instance.
- Google Calendar account and configured OAuth/API credentials.
- WhatsApp integration/API credentials required by the workflow.
- Groq API key.
- Docker only if using the repository's Docker-based deployment path.

## Import and configure
1. Clone the repository:

```bash
git clone https://github.com/M-Abdullah-Shahzad/AI-Assitant-.git
cd AI-Assitant-
```

2. Open n8n and import `task2.json`.
3. Configure Google Calendar, WhatsApp and Groq credentials in n8n.
4. Set webhook URLs and callback settings to match your n8n environment.
5. Run a manual test using a non-sensitive calendar event and a test WhatsApp recipient.

Store Groq credentials as an n8n credential. For HTTP Header Auth, use header name `Authorization` and value `Bearer YOUR_GROQ_API_KEY`. Never embed live credentials in workflow JSON.

## Run / validate
Run the webhook helper only after checking its source and required environment:

```bash
python test_webhook.py
```

Use n8n's **Execute Workflow** and inspect each node's input/output.

## Test cases

| Scenario | Expected behaviour |
|---|---|
| New calendar event | Trigger receives event data |
| Missing optional event field | Workflow handles absent data safely |
| Valid Groq credential | AI node returns structured analysis |
| Invalid credential | Workflow reports an authentication error |
| WhatsApp test recipient | Notification is sent to the intended test number |
| Duplicate trigger | Duplicate notifications are prevented or identified |
| Webhook request | Test helper receives expected status/payload |

These are proposed manual checks; no successful live integration test is claimed.

## Security and limitations
- Restrict access to webhook endpoints.
- Do not commit API tokens, OAuth secrets or phone numbers.
- Confirm recipient and message content before enabling broad notifications.
- External service APIs, node versions and authentication policies can change.

## License
See repository for licensing terms.
