# 24/7 AI Voice Receptionist for an AI Automation Agency (Vapi + n8n)

A live working build for **Ecom Agent Lab** itself. The receptionist answers inbound calls from potential clients around the clock, qualifies the lead, books a free 15-minute audit on Google Calendar, logs the lead in a Google Sheets CRM, and alerts the owner on WhatsApp.

More projects: [ecomagentlab.com/work](https://ecomagentlab.com/work)

## What it does

- **Answers inbound calls 24/7** with a natural voice, so no enquiry goes to voicemail.
- **Lead qualification.** Asks for the caller's name, their store or website, and what they want to automate.
- **Free audit booking.** Offers a free 15-minute audit and checks live Google Calendar availability before offering slots.
- **Google Sheets CRM.** Every booked audit, reschedule, and cancellation is logged with the lead's details and needs.
- **Email confirmation** to the caller.
- **WhatsApp alert** to the owner with the new lead and booking details.
- **Phone reschedule and cancel.** Callers can move or cancel their audit by quoting their booking reference (for example `EAL-2026-XXXX`).

## How it works

```
Caller ──► Vapi voice assistant (speech-to-text, LLM, voice)
                 │  tool calls
                 ▼
        n8n webhooks
   ┌─────────────┼──────────────────┐
   ▼             ▼                  ▼
check-availability   book-audit   manage-booking
   │             │                  │
   └──────► Google Calendar ◄───────┘
                 │
     ┌───────────┼─────────────┐
     ▼           ▼             ▼
Google Sheets CRM  Email (SMTP)  WhatsApp alert (Evolution API)
```

| Tool | Webhook path | Purpose |
| --- | --- | --- |
| `check_availability` | `ecomagentlab/check-availability` | Free 30-minute audit slots from Google Calendar |
| `book_audit` | `ecomagentlab/book-audit` | Create the booking, calendar event, CRM row, email, and WhatsApp alert |
| `manage_booking` | `ecomagentlab/manage-booking` | Reschedule or cancel an existing audit |

## Repository contents

- `workflow/ecom-agent-lab-voice-receptionist.n8n.json` – the n8n backend workflow (sanitized export, ready to import)
- `vapi/assistant-config.example.json` – example Vapi assistant configuration with the system prompt and tool definitions

## Setup

1. **Import the workflow** into n8n (`Workflows → Import from file`) and open `workflow/ecom-agent-lab-voice-receptionist.n8n.json`.
2. **Connect credentials** on each node that shows `YOUR_CREDENTIAL_ID`:
   - Google Calendar OAuth2 (the demo uses the `primary` calendar)
   - Google Sheets OAuth2 (the workflow creates its own audit calls CRM spreadsheet on the first booking and remembers it)
   - SMTP for sending confirmation emails
   - Header Auth with your Evolution API key for the WhatsApp owner alert
3. **Set the WhatsApp alert target**: in the two *WhatsApp Owner Alert* nodes, replace `YOUR_EVOLUTION_API_URL`, `YOUR_INSTANCE`, and `YOUR_WHATSAPP_NUMBER` with your Evolution API URL, instance name, and the owner's WhatsApp number.
4. **Activate the workflow** and copy the production webhook URLs.
5. **Create the Vapi assistant** using `vapi/assistant-config.example.json` as a guide, and point each tool's server URL to your n8n domain, for example `https://your-n8n-domain.com/webhook/ecomagentlab/book-audit`.
6. **Attach a phone number** in Vapi and place a test call.

## Tech stack

Vapi · GPT-4o Mini · n8n · Google Calendar · Google Sheets · SMTP email · WhatsApp (Evolution API)

## About

Built by **Majid Ali** at [Ecom Agent Lab](https://ecomagentlab.com/work), AI automation and voice agents for e-commerce and small businesses.
