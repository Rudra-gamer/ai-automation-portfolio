# AI Customer Support Triage & Escalation Bot (n8n + Gemini)

An automated REST API pipeline that classifies incoming customer support messages by **intent** and **urgency** using structured JSON outputs, routes high-priority incidents to real-time Telegram alerts, and drafts empathetic agent replies.

## Architecture
`POST Webhook` → `Google Gemini (Structured JSON)` → `JS Parser` → `Conditional Router (If)` → `Telegram Escalation / Standard Queue` → `JSON API Response`

## Tech Stack
* **Orchestration:** n8n (Self-hosted)
* **LLM:** Google Gemini (`gemini-3-flash-preview`) with JSON Schema enforcement
* **Alerts:** Telegram Bot API
* **Scripting:** JavaScript (JSON parsing & validation)

## How to Test Locally
1. Import `workflow.json` into n8n.
2. Add your **Google Gemini API** and **Telegram Bot** credentials.
3. Activate the workflow and run:
   ```bash
   curl -X POST http://localhost:5678/webhook/support-triage \
     -H "Content-Type: application/json" \
     -d '{"customer_name": "Priya Patel", "channel": "Website", "message": "URGENT: Unauthorized orders are being placed on my account!"}'
   ```
