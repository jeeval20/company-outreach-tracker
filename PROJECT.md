# Company Outreach Tracker — Project Write-Up

## What it does
An automated pipeline that takes a company name and website, researches it using AI, and logs a summary into a Google Sheet — turning manual outreach research into a one-click (well, one-form-submission) process.

## The problem it solves
Manually researching every company before outreach — reading their site, figuring out what they do, guessing their pain points — is repetitive and slow. This automates the first research pass so a human can jump straight to personalized outreach instead of starting from scratch.

## Architecture: 4-node pipeline

### 1. Trigger — Form Submission
A simple web form collects three fields: `company name`, `website url`, `contact email`. This is the entry point — anyone can submit a new lead without touching the workflow itself.

### 2. Data Collection — HTTP Request
Takes the submitted URL and fetches the site's content — but instead of pulling raw HTML (messy, full of markup noise), it routes through **Jina AI's Reader API** (`https://r.jina.ai/<url>`), which returns clean, readable text. This was a deliberate choice: raw HTML would've forced the AI model to wade through tags and scripts instead of actual content.

### 3. Analysis — AI Model (Ollama / llama3.1, running locally)
The scraped text gets passed to a locally-hosted LLM with a specific prompt:

> Summarize what the company does in 2-3 sentences, then identify 1-2 likely operational pain points.

Key decision: running **Ollama locally** instead of a paid API (OpenAI/Anthropic) means zero cost per run — useful for testing and iterating on the logic without burning API credits. The trade-off is it only works while the machine is on and Ollama is running.

### 4. Storage — Google Sheets (Append Row)
The final output — company name, website, AI-generated summary — gets appended as a new row to a tracking spreadsheet. This turns every submission into a persistent, searchable record instead of a one-off AI response that disappears.

## The logic connecting it all
```
Form data → scrape site → AI reasons over content → structured row in sheet
```
Each node passes its output forward using n8n's expression syntax (e.g. `{{ $json['website url'] }}`), so the company's original form data and the scraped content both stay accessible even several steps downstream — the Sheet node pulls the *original* form fields (`company name`, `website url`) directly from the first node, not from whatever the AI node passed along.

## Engineering decisions worth noting
- **Free/local-first approach**: Jina Reader (free) + Ollama (free, local) — no paid API dependency for a working v1
- **Field-name precision mattered**: n8n expressions are case- and space-sensitive (`$json['website url']`, not `$json.URL`) — a common early bug was referencing a field name that didn't exactly match the form's actual label
- **Credentials aren't hardcoded**: the exported workflow JSON only references credential *names/IDs* — actual API keys/tokens never get exposed, which is what made it safe to push to a public GitHub repo

## Current limitations / what v2 could add
- No duplicate-checking — resubmitting the same company creates a second row
- AI output is unstructured free text, not split into separate fields (e.g. summary vs. pain points in different columns)
- Requires Ollama running locally — not usable if the laptop is off or the terminal is closed
- No error handling if a website blocks scraping
