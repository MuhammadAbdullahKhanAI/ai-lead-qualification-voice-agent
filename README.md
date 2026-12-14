# AI Lead Qualification & Property Matching Voice Agent

An AI-powered voice agent that contacts property leads, understands their requirements, qualifies them, and helps the sales team prioritize follow-ups.

Built using **Retell AI, Make.com, Typeform, Google Sheets, and Gmail**.

## Project Overview

This project demonstrates an automated real estate lead qualification workflow for a fictional company, Lahore Property Advisors (LPA).

When a potential customer submits a property inquiry form, the system initiates an AI-powered phone call. The voice agent, Sarah, has a natural conversation with the lead to understand their property requirements and collect any missing information.

After the call, the workflow processes the conversation, evaluates the lead, updates the lead record, and notifies the sales team.

## How It Works

1. **Lead Capture:** Typeform collects the customer's property inquiry and contact information.
2. **Lead Validation:** Make.com validates the submitted information and checks for duplicate leads.
3. **AI Voice Call:** Retell AI initiates an outbound call using the Sarah voice agent.
4. **Lead Qualification:** Sarah discusses the customer's budget, preferred location, property type, and buying timeline.
5. **Post-Call Processing:** Make.com receives call information and processes the extracted data.
6. **Lead Scoring:** The workflow evaluates the lead and assigns a qualification category.
7. **Lead Record Update:** Google Sheets stores and updates lead information.
8. **Sales Notifications:** Gmail sends email alerts based on the lead category.

## Lead Classification

| Category | Qualification Criteria |
|---|---|
| Hot | Budget of PKR 10 million or above and buying timeline within 1 month |
| Warm | Budget of PKR 5 million or above with a 1–3 or 3–6 month timeline |
| Cold | Budget below PKR 5 million or longer-term interest |
| Needs Review | Missing or unclear essential information |

## Technology Stack

- **Retell AI:** AI-powered voice agent and outbound calling.
- **Make.com:** Workflow automation, data processing, routing, and error handling.
- **Typeform:** Lead inquiry form.
- **Google Sheets:** Lead records and tracking.
- **Gmail:** Sales notifications.

## Repository Structure

```text
ai-lead-qualification-voice-agent/
│
├── blueprints/
│   ├── 01-lead-form-and-validation.json
│   └── 02-post-call-processing.json
│
├── retell/
│   └── agent-prompt.md
│
├── screenshots/
│   ├── 01-scenario-1-lead-validation.png
│   ├── 02-scenario-2-post-call-processing.png
│   ├── 03-google-sheets-lead-record.png
│   ├── 04-hot-lead-email-notification.png
│   └── 05-retell-agent-and-end-call-function.png
│
├── LICENSE
└── README.md
```

## Automation Features

- Lead form validation.
- Duplicate lead detection.
- Automated outbound AI calls.
- Conversational lead qualification.
- Post-call data extraction and processing.
- Rule-based lead scoring.
- Google Sheets record updates.
- Category-based email notifications.
- Error handling and retry mechanisms.

## Make.com Blueprints

The `blueprints/` folder contains sanitized workflow exports.

Before importing, users must reconnect their own accounts, configure webhooks, select their own Google Sheets spreadsheet, and update notification settings.

## Project Status

Portfolio project developed and tested using a fictional real estate business scenario.

## Disclaimer

This is an independent portfolio project. Lahore Property Advisors (LPA) is a fictional business created for demonstration purposes. No real customer data or client affiliation is represented.
