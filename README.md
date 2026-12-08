# 🤖 AI-Powered Smart Lead Qualification & Custom Webhook CRM

An end-to-end automated lead intake, API enrichment, AI qualification, and CRM logging pipeline built using **Webhooks by Zapier**, **REST APIs (GET/POST)**, **Google Gemini AI (`gemini-3.5-flash-lite`)**, and **Zapier Tables**.

---

## 📌 Project Overview
Manual lead qualification slows down sales response times. This automation captures incoming lead payloads in real time via custom webhooks, enriches contact details from an external REST endpoint, dispatches structured JSON data, uses **Google Gemini AI** to score lead priority and draft personalized replies, and automatically logs the entire record into a centralized **Zapier Table** CRM.

---

## ⚙️ Workflow Architecture

![Zapier Workflow Architecture](1.workflow.png)

### Step-by-Step Pipeline:
1. **Webhook Intake (`Webhooks by Zapier — Catch Hook`):** Listens for incoming JSON lead payloads (`client_name`, `email`, `service`, `budget`).
2. **External API Enrichment (`Webhooks by Zapier — GET`):** Fetches supplementary reference and company contact metadata from an external REST API.
3. **Outbound Data Dispatch (`Webhooks by Zapier — POST`):** Transmits structured lead and enrichment payloads to a downstream endpoint in JSON format.
4. **AI Qualification & Drafting (`Google AI Studio — Gemini 3.5 Flash Lite`):** Analyzes the lead context and budget to generate:
   - **Lead Priority:** High / Medium / Low rating with justification
   - **Internal Summary:** Concise 2-line brief for the sales operations team
   - **Draft Reply:** Personalized, polite email response ready for the client
5. **CRM Database Logging (`Zapier Tables — Create Record`):** Saves structured lead attributes alongside the full AI qualification analysis into `AI-Powered Smart Lead Qualification & Custom Webhook CRM Table`.

---

## 📊 CRM Output & Database Verification

![Zapier Tables CRM Output](2.crm-table.png)

---

## 🛠️ Tech Stack
- **Automation & Orchestration:** Zapier (Webhooks by Zapier, Zapier Tables)
- **AI Engine:** Google Gemini API (`gemini-3.5-flash-lite` via Google AI Studio)
- **API & Testing Tools:** RESTful JSON Endpoints, Windows PowerShell (`Invoke-RestMethod`)

---

## 🧪 Sample Webhook Payload (JSON)
```json
{
  "client_name": "Rafiul Islam",
  "email": "rafiul@example.com",
  "service": "AI Automation",
  "budget": 15000
}
