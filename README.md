# Umrah WhatsApp Sales Assistant

An AI agent that sells Umrah bus trips (Riyadh to Makkah and Madinah) on WhatsApp. It answers customers from the company's own knowledge base, classifies every conversation, saves each customer as a lead, captures booking details, follows up with customers who go quiet, and hands the case to a human when needed.

**Every customer message becomes an answer, a lead, or a handoff.**

Final project for DEPI (Digital Egypt Pioneers Initiative), track **AI Automation with (n8n)**. Supervised by Eng. Marawan Ahmed. Presented 12/12/2026.

The company in the knowledge base, شركة رحلة النور للعمرة, is fictional. It was written for the demo; the real office is not connected to this build.

## The problem

- The same questions every day (packages, prices, hotels, buses, payment), all answered by hand.
- No record of leads, and no follow-up on customers who go quiet.
- No fast way to hand a customer over to a human.

## What it does

- Instant replies, 24/7, with no staff involved.
- Answers come only from the company's own seven Arabic files, never from the model's imagination.
- Every customer is recorded as follow up, confirmed, or handed off.
- A burst of messages becomes one input, so the customer gets one reply instead of several.
- Complete booking details land in `Confirmed_tab`; the daily job at 10:00 Riyadh time chases quiet leads.
- Handoff to staff on anger, a refund request, an explicit request for a person, or a repeated unanswered question.

## Who it is for

| Persona | Need | What the assistant does |
| --- | --- | --- |
| Researcher | Asks about packages, prices and hotels | Gives an instant answer |
| Ready buyer | Wants a fast, clear confirmation | Books inside the same chat |
| Upset or undecided customer | Needs a person, now | Hands off to staff by email |

## The six parts

One shared n8n workflow of 44 nodes, built in six parts. Each part was built by a team member and wired into one flow; the parts meet on the customer phone number.

| Part | Responsibility | Built by |
| --- | --- | --- |
| 1. Buffer | Receives WhatsApp messages and merges a burst into one input | Fatma |
| 2. AI Agent | Reasons over the message, uses tools, returns a structured reply and classification | Esraa |
| 3. RAG knowledge base | Seven Arabic files, split into chunks, Gemini embeddings, in-memory vector store | Makarios |
| 4. Sheet, classification and booking | Saves the lead to `Umrah_Leads` and confirmed bookings to `Confirmed_tab` | Hamza Ahmed |
| 5. Daily follow-up | Scheduled job at 10:00 Riyadh time for customers who went quiet | Stephen |
| 6. Handoff | Emails staff when a person is needed and updates the handoff status | Stephen |

Flow: WhatsApp → Buffer → AI Agent (+ RAG tools) → Classification → `Umrah_Leads` → `Confirmed_tab`, with the follow-up job and the handoff branch on the same workflow.

## Tech stack

| Languages | Frameworks and tools | Supporting technologies |
| --- | --- | --- |
| JavaScript (Code nodes), JSON, Structured Output Parser, prompt engineering | n8n (self-hosted), AI Agent with tools, Groq `openai/gpt-oss-120b`, Google Gemini embeddings, in-memory vector store | WhatsApp Business Cloud API, Google Sheets API, Gmail, Webhook and Schedule Trigger, n8n Data Table |

Groq runs the chat model, Gemini turns the Arabic files into embeddings, and Google Sheets is the store the office already uses.

## Data structure

| Store | Fields | Granularity |
| --- | --- | --- |
| n8n Data Table (message buffer) | phone, text, message_id, stamp | One row per message; cleared once the burst is merged |
| Google Sheets: `Umrah_Leads` | phone, status, reason, last_message_time, summary | One row per customer; the status column drives the daily job |
| Google Sheets: `Confirmed_tab` | phone, customer_name, package, people_count, travel_date, room_type, hotel_makkah, hotel_madinah, nights, total_price, deposit, confirmed_at | One row per confirmed booking |
| In-memory vector store | Seven Arabic files, split into chunks, Gemini embeddings | Used for retrieval (RAG) |

The key that links every store is the customer phone number. Ready-to-import headers for both sheets are in `sheets-template/`.

## Repository layout

```
umrah-whatsapp-sales-assistant/
  README.md
  workflow/umrah-workflow.json      the full n8n workflow (44 nodes, six parts)
  knowledge-base/                   the seven Arabic RAG files
  docs/                             project documentation, DEPI infographic guide, presentation
  sheets-template/                  Umrah_Leads.csv, Confirmed_tab.csv
  .gitignore
```

## Setup

Prerequisites: a self-hosted n8n instance, a WhatsApp Business Cloud API number, a Google account with Sheets and Gmail, and API access for Groq (chat model) and Gemini (embeddings).

1. **Create the Google Sheets.** One spreadsheet with two tabs, headers as in `sheets-template/Umrah_Leads.csv` and `sheets-template/Confirmed_tab.csv`.
2. **Create the n8n Data Table** for the message buffer with the fields `phone`, `text`, `message_id`, `stamp`.
3. **Import the workflow.** In n8n, import `workflow/umrah-workflow.json`.
4. **Add credentials.** Connect WhatsApp Business Cloud API, Google Sheets, Gmail, Groq and Gemini to the nodes that use them.
5. **Point the nodes to your files.** Select your spreadsheet and tabs in the sheet nodes, your Data Table in the buffer nodes, and set your Evolution host and instance in the reply node.
6. **Load the knowledge base.** Upload the seven files from `knowledge-base/` and run the upload-knowledge-base part once to build the vector store.
7. **Connect the webhook.** Set the WhatsApp webhook to the workflow's Webhook node URL.
8. **Activate and test.** Send a WhatsApp message; check that a reply arrives and a row appears in `Umrah_Leads`.

No credentials or real IDs ship in this repo: the spreadsheet IDs, the Evolution host and the instance name are placeholders you replace with your own.

**Vector store note.** The vector store is held in memory, so the knowledge-base upload part has to run again after n8n restarts.

## Testing

Testing phases: each node on its own, real WhatsApp messages, bursts of messages, the full booking flow, the daily follow-up job, and handoff to a staff member.

- A burst of customer messages produced duplicate replies. Fixed with the buffer step.
- The booking flow was tested end to end, from the first message to the `Confirmed_tab` row.

Current state: a beta running locally on `localhost:5678`, connected to a WhatsApp number, with replies arriving in real chats. It is not a production deployment. No customer feedback has been collected yet; the beta has only been tested by the team.

## Business value

- 2.76M Egyptians performed Umrah in 2024, more than any other country.
- 78% of Egypt's internet users use WhatsApp.
- 24/7 answers with no extra staff and no waiting for opening hours.
- An agency pays because every enquiry is answered, every lead is saved, and a sales agent costs EGP 10,000-12,000 a month for about eight hours a day.
- Revenue model: setup fee plus monthly per agency, per confirmed booking, or white-label for Hajj, flights and hotels.

Sources: Pilgrim Experience Program (Saudi Vision 2030) 2024 report; DataReportal, Digital 2026: Egypt; travel sales salary listings, Egypt 2025.

## Team

Fatma (part 1), Esraa (part 2), Makarios (part 3), Hamza Ahmed (part 4), Stephen (parts 5 and 6).

## Deliverables

The n8n workflow JSON, seven Arabic knowledge files, the sheet template, the presentation, and this documentation. All of it is in this repository.
