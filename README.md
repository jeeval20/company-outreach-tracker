# Company Outreach Tracker (n8n)

Automates company research and outreach logging using a local LLM.

**Flow:** Form submission → scrape company site → AI summary + pain points → log to Google Sheet

## Nodes
1. **On form submission** — collects `company name`, `website url`, `contact email`
2. **HTTP Request** — fetches clean page text via Jina Reader (`https://r.jina.ai/<url>`)
3. **Message a model** — runs `llama3.1` locally via Ollama, summarizes the company and flags likely pain points
4. **Append row in sheet** — logs company name, website, and AI summary to Google Sheets

## Setup
1. Import `outreach-tracker-workflow.json` into n8n
2. Install and run [Ollama](https://ollama.com), then `ollama pull llama3.1`
3. Keep `ollama serve` running so n8n can reach `http://localhost:11434`
4. Reconnect credentials in n8n:
   - Ollama account
   - Google Sheets OAuth2 (point at your own spreadsheet)
5. Update the `documentId` in the "Append row in sheet" node to your own Sheet ID
6. Publish and share the form URL
