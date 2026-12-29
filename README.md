# BrightSmile Dental — CRM Lead Capture

n8n CRM automation for a dental clinic. A patient books online, AI scores the lead, and the clinic gets an instant Telegram alert — no lead gets missed.

![BrightSmile Dental CRM](images/cover.jpg)

## How it works

1. **Patient books** — appointment form on the clinic website
2. **AI scores the lead** — Gemini gives a score, a hot/cold tag, and a short summary
3. **Lead saved** — Google Sheets, status **Pending**
4. **Clinic gets alert** — instant Telegram message with all details
5. **Patient gets email** — request received, we will call to confirm
6. **Clinic confirms** — one simple form, status becomes **Confirmed**, patient gets a confirmed email
7. **Daily summary** — every day at 9 AM on Telegram

![One workflow, 3 flows](images/workflow.jpg)

![Every booking, handled automatically](images/booking.jpg)

![Pending to Confirmed](images/result.jpg)

## Tech stack

- **n8n** — workflow automation
- **Gemini AI** — lead scoring and summary
- **Google Sheets** — lead database
- **Telegram** — instant clinic alerts
- **Gmail** — patient emails

## Also possible

- WhatsApp alerts and chatbots
- Appointment reminders
- Any clinic, salon, agency, or service business
- CRM sync with HubSpot, Zoho, or GoHighLevel
