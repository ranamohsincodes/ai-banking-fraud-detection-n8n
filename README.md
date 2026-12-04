# 🚨 AI-Powered Banking Fraud Detection & 2-Way Card Freeze System

An end-to-end, event-driven FinTech automation pipeline built with **n8n**, **Google Gemini LLM**, **JavaScript**, and **REST Webhooks**. This system detects anomalous banking transactions in real time, performs AI-assisted AML risk scoring, and enables customers to freeze compromised cards instantly via WhatsApp reply.

---

## 🏗️ System Architecture

```text
[Transaction Ledger (Google Sheets)]
               │
               ▼
[Anomaly Filter Engine (JavaScript)] ──► Flags Txns > 3x Avg Spend & Active Cards
               │
               ▼
[AI Risk Analyst (Google Gemini LLM)] ──► Generates Risk Score (1-100) & AML Reason
               │
               ▼
[WhatsApp REST API Alert] ──► Sends Interactive Alert ("Reply 1 or 2")
               │
               ▼
[Audit Log Update] ──► Updates Ledger Status to ALERT_SENT + Saves AI Report

──────────────────────────────────────────────────────────────────────────────

[Customer Replies "2" on WhatsApp]
               │
               ▼
[Async Webhook Listener (n8n)] ──► Parses Sender Phone & Intent
               │
               ▼
[Core Ledger Update] ──► Immediately Updates Card_Status to FROZEN
               │
               ▼
[Instant Confirmation] ──► Dispatches Card Freeze Receipt via WhatsApp
```

---

## ✨ Key Features

- **Statistical Anomaly Filtering:** Evaluates incoming transaction amounts against historical customer spending baselines (`Avg_Spend`) and flags high-velocity or foreign odd-hour outliers.
- **LLM-Powered AML Risk Triage:** Uses **Google Gemini** acting as a Senior Fraud Analyst to output structured risk scores (`1–100`) and compliance-ready reasoning.
- **Bidirectional WhatsApp Webhook:** Moves beyond one-way alerts by listening to customer responses asynchronously and executing immediate card-blocking actions.
- **Real-Time Audit Trail:** Automatically logs every AI risk assessment and card status transition (`ACTIVE` ➔ `ALERT_SENT` ➔ `FROZEN`) for compliance auditing.

---

## 🛠️ Tech Stack

- **Workflow Orchestration:** n8n Cloud (Event-Driven & Webhook Nodes)
- **AI / LLM Engine:** Google Gemini (`gemini-2.5-flash`)
- **Custom Business Logic:** JavaScript (ES6+)
- **Database / Core Ledger:** Google Sheets API
- **Messaging Gateway:** WhatsApp REST API (UltraMsg)

---

## 📂 Repository Structure

- `1_fraud_detection_ai_alert.json` — Main anomaly detection, Gemini AI risk scoring, and interactive WhatsApp alert workflow.
- `2_two_way_card_freeze_webhook.json` — Asynchronous webhook handler that processes customer `"2"` replies and freezes compromised cards.

---

## 🚀 How to Import & Run

1. Import both `.json` files into your **n8n** workspace (`Workflows -> Import from File`).
2. Connect your **Google Sheets**, **Google Gemini**, and **WhatsApp REST API** credentials.
3. Configure your database columns: `Txn_ID`, `Customer_Name`, `Phone`, `Card_Last4`, `Card_Status`, `Avg_Spend`, `Txn_Amount`, `Merchant`, `Location`, `Txn_Time`, `AI_Risk_Report`.
4. Copy the Production Webhook URL from Workflow 2 into your WhatsApp provider's incoming message webhook settings and publish.

---

## 👨‍💻 Author

**Rana Mohsin** — Software Engineering & AI Automation  
🔗 Connect on [LinkedIn](https://linkedin.com)

