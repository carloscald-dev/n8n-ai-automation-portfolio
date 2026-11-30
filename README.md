# Automation, AI Agents & Python Portfolio — Carlos Calderón

Collection of production-ready **n8n automation workflows**, **AI / RAG architectures**, **MCP (Model Context Protocol) integrations**, and **Python** tools designed to solve real business operations.

---

## Featured Projects

### 1. [01-whatsapp-ai-agent](./01-whatsapp-ai-agent) — Multimodal WhatsApp AI Agent (Meta & Evolution API)
* **Stack:** `n8n`, `OpenAI (GPT / Whisper / Vision)`, `WhatsApp Cloud API`, `Evolution API`, `Redis`
* **Features:**
  * Handles text, voice notes (audio transcription), and images.
  * Implements **Redis message buffering/debouncing** to group consecutive user messages before invoking the AI agent.
  * Conversational memory window for natural customer support and sales flows.

### 2. [02-mcp-office-assistant](./02-mcp-office-assistant) — Office Assistant with Model Context Protocol (MCP)
* **Stack:** `n8n MCP Server & Client`, `Gmail`, `Google Calendar`, `Google Sheets`, `Web Scraping (BBC/CNN)`
* **Features:**
  * Modular MCP server exposing Google Workspace tools (email, scheduling, spreadsheets) and live news scraping sub-workflows to an autonomous AI client.

### 3. [03-rag-legal-assistant](./03-rag-legal-assistant) — Advanced RAG Knowledge Assistant
* **Stack:** `n8n`, `Supabase Vector Store`, `OpenAI Embeddings`, `Cohere Reranker`, `PostgreSQL Chat Memory`
* **Features:**
  * Document ingestion pipeline (`textSplitter` + embeddings) into Supabase vector DB.
  * Hybrid retrieval with **Cohere Reranker** and structured information extraction for accurate, grounded Q&A over large legal/technical PDFs.

### 4. [04-invoice-ocr-automation](./04-invoice-ocr-automation) — Automated PDF Invoice Extractor
* **Stack:** `n8n`, `Form Trigger`, `LLM Structured Output Parser`, `Google Sheets`
* **Features:**
  * Extracts line items, totals, dates, and vendor metadata from PDF invoices and logs structured rows directly into Google Sheets.

### 5. [05-hr-cv-analyzer](./05-hr-cv-analyzer) — AI Resume Screener & Organizer
* **Stack:** `n8n`, `Form Trigger`, `PDF Extraction`, `Structured Output Parser`
* **Features:**
  * Parses incoming candidate PDFs and produces structured skill & profile evaluations automatically.

### 6. [06-crypto-telegram-agents](./06-crypto-telegram-agents) — Real-Time Market Analyst & Telegram Bot
* **Stack:** `n8n`, `Telegram Bot API`, `CoinGecko REST API`, `PostgreSQL Chat Memory`, `Sub-workflows`
* **Features:**
  * Fetches historical and live BTC market data, runs multi-tool AI analysis, and interacts via Telegram.

### 7. [07-python-pos-restaurant](./07-python-pos-restaurant) — Desktop Billing & POS System (Python)
* **Stack:** `Python`, `Tkinter`
* **Features:**
  * Interactive point-of-sale GUI with item quantities, tax calculation, receipt generation, and built-in calculator.

### 8. [08-odoo-crm-ai-bridge](./08-odoo-crm-ai-bridge) — Odoo ERP + n8n AI Lead Bridge
* **Stack:** `n8n`, `Odoo ERP (res.partner & crm.lead)`, `OpenAI`, `Structured Output Parser`, `Telegram Bot API`
* **Features:**
  * Captures inbound leads, qualifies priority/revenue with AI, deduplicates/creates contacts in **Odoo (`res.partner`)**, logs CRM opportunities (`crm.lead`), and alerts the sales team via Telegram.

---

## How to Use These n8n Workflows
1. Open your n8n instance (`Workflows -> Import from File`).
2. Select any `.json` file from the project folders.
3. Configure your own API credentials (OpenAI, Supabase, Google, Telegram, Redis, etc.) in each node. *(All personal IDs and credential keys have been sanitized).*

---

## Contact & Links
* **Portfolio:** [carloscald-dev.github.io](https://carloscald-dev.github.io)
* **LinkedIn:** [linkedin.com/in/carloscalderonengineer](https://www.linkedin.com/in/carloscalderonengineer/)
* **Email:** carloscalderon.dev@gmail.com
* **Location:** Santa Cruz, Bolivia (GMT-4 · Remote)
