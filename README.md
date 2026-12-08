# AI Lead Qualification & CRM Router (n8n + Gemini)

Automated inbound lead intake pipeline that scores incoming prospects with Google Gemini, enforces strict JSON schema validation, logs records to Google Sheets CRM, and dispatches instant Discord sales alerts with pre-drafted replies for high-intent leads (`score >= 7`).

## Architecture
1. **Webhook Intake (`POST /webhook/lead-intake`)**: Captures inbound form/API lead payloads.
2. **AI Qualification (`Gemini + Structured Output Parser`)**: Evaluates lead intent (`1-10`), assigns tier (`hot` / `warm` / `cold`), summarizes requirements, and drafts a personalized outreach reply.
3. **CRM Logging (`Google Sheets`)**: Appends normalized lead records with ISO timestamps.
4. **Conditional Routing (`If Score >= 7`)**:
   - **True (Hot Lead)**: Dispatches formatted alert + draft reply to Discord via Webhook.
   - **False (Warm/Cold Lead)**: Routes to nurture queue.

## Quick Start
1. Start n8n: `docker compose up -d`
2. Import `workflows/lead-qualification-crm.json` into n8n (`http://localhost:5678`).
3. Attach your Google Gemini API, Google Sheets OAuth2, and Discord Webhook credentials, then publish the workflow.
