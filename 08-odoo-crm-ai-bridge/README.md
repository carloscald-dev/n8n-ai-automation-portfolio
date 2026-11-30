# Odoo CRM + n8n AI Lead Bridge

Automated end-to-end commercial pipeline connecting a **Web Form / Webhook** with **OpenAI LLM qualification**, **Odoo ERP CRM (`res.partner` & `crm.lead`)**, and **Telegram instant alerts**.

## Workflow Architecture

1. **Lead Capture (`Form Trigger`):** Collects Name, Company, Email, Phone, and Inquiry Message (easily swappable for Webhook or WhatsApp triggers).
2. **AI Qualification (`LLM Chain` + `OpenAI` + `Structured Output Parser`):**
   * Generates a clean CRM opportunity title.
   * Classifies category (`Automatización n8n`, `Implementación Odoo`, `Agentes IA`, `Soporte / Consultoría`).
   * Estimates priority (`0–3`) and expected revenue (`USD`).
   * Produces an executive summary + suggested first reply.
3. **Contact Deduplication in Odoo (`res.partner`):**
   * Searches existing Odoo contacts by `email` (`alwaysOutputData: true`).
   * If not found, automatically creates the contact before proceeding.
4. **CRM Opportunity Creation (`crm.lead`):**
   * Creates the opportunity linked to `partner_id`, populating priority, expected revenue, contact info, AI summary, and suggested reply.
5. **Sales Team Alert (`Telegram`):**
   * Sends a formatted Markdown notification with the Odoo Lead ID and AI summary.

## Setup Instructions
1. Import [`Odoo_CRM_AI_Lead_Bridge.json`](./Odoo_CRM_AI_Lead_Bridge.json) into n8n.
2. Configure your credentials:
   * **Odoo API Key** (`Settings -> Technical -> API Keys` in Odoo 19+, or switch node auth to Username/Password for Odoo 16–18).
   * **OpenAI API Key**
   * **Telegram Bot API** (and replace `YOUR_TELEGRAM_CHAT_ID` in the final node).
