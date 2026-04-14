<div align="center">

<h1>Meetly</h1>

<strong>An AI-powered n8n workflow that reads your upcoming Google Calendar events and triggers a voice call to remind you before every meeting.</strong>

<br/>
<br/>

[![n8n](https://img.shields.io/badge/built%20with-n8n-orange?style=flat-square)](https://n8n.io)
[![OpenAI](https://img.shields.io/badge/AI-GPT--4.1-412991?style=flat-square&logo=openai)](https://openai.com)
[![Retell AI](https://img.shields.io/badge/Voice-Retell%20AI-blue?style=flat-square)](https://retellai.com)
[![Google Calendar](https://img.shields.io/badge/Google-Calendar-4285F4?style=flat-square&logo=google-calendar&logoColor=white)](https://calendar.google.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

</div>

---

## What It Does

Meetly is an n8n automation workflow that runs on a schedule, checks your Google Calendar for events in the next 24 hours, uses an AI agent to extract structured meeting details (name, phone number, reason, time), and then triggers a real phone call via Retell AI to remind you or your contacts about the upcoming meeting.

No more missed meetings. No app to open. Just a call.

---

## Workflow Overview

```
Schedule Trigger (1 AM daily)
        |
        v
Google Calendar  -->  AI Agent (GPT-4.1)  -->  Retell AI Voice Call
                          |
                  Structured Output Parser
```

### Nodes

| Node | Type | Purpose |
|------|------|---------|
| Schedule Trigger | Built-in | Fires the workflow daily at 1 AM |
| Google Calendar | Integration | Fetches all events in the next 24 hours |
| AI Agent | LangChain | Extracts structured data from event descriptions |
| OpenAI Chat Model | LLM | Powers the AI agent (GPT-4.1) |
| Structured Output Parser | LangChain | Enforces JSON schema on AI output |
| HTTP Request | Built-in | Calls the Retell AI API to place the voice call |

---

## Extracted Data Fields

The AI agent reads the calendar event description and returns a structured JSON object:

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Full name of the recipient |
| `phone_number` | string | Phone number to call |
| `reason` | string | Purpose of the meeting |
| `start_time` | ISO 8601 | Meeting start time |
| `end_time` | ISO 8601 | Meeting end time |
| `email` | string | Email address of the recipient |

---

## Prerequisites

Before importing the workflow, make sure you have:

- [n8n](https://n8n.io) instance running (self-hosted or cloud)
- Google Calendar OAuth2 credentials configured in n8n
- OpenAI API key
- [Retell AI](https://retellai.com) account with a phone number and agent set up
- Retell AI API key for HTTP authentication

---

## Setup

### 1. Import the workflow

In your n8n instance, go to **Workflows > Import** and upload `Meeting Reminder.json`.

### 2. Configure credentials

| Credential | Where to add |
|-----------|--------------|
| Google Calendar OAuth2 | n8n Credentials > Google Calendar account |
| OpenAI API Key | n8n Credentials > OpenAi account |
| Retell AI API Key | n8n Credentials > HTTP Custom Auth (Bearer token) |

### 3. Update the Google Calendar node

Set the calendar field to your Google Calendar email address.

### 4. Update the HTTP Request node

In the Retell AI call payload, update:
- `from_number` - your Retell AI assigned phone number
- `override_agent_id` - your Retell AI agent ID

### 5. Activate the workflow

Toggle the workflow to **Active**. It will run every day at 1 AM and place calls for any events found in the next 24 hours.

---

## How the Voice Call Works

The workflow sends a POST request to the Retell AI `/v2/create-phone-call` endpoint with the following dynamic variables passed to the agent:

```json
{
  "from_number": "+91XXXXXXXXXX",
  "to_number": "{{ phone_number }}",
  "retell_llm_dynamic_variables": {
    "name": "{{ name }}",
    "phone_number": "{{ phone_number }}",
    "reason": "{{ reason }}",
    "start_time": "{{ start_time }}",
    "end_time": "{{ end_time }}"
  },
  "override_agent_id": "your_agent_id"
}
```

Your Retell AI agent uses these variables to deliver a natural, personalized reminder call.

---

## Google Calendar Event Format

For best results, structure your calendar event descriptions to include the recipient's details. Example:

```
Name: John Doe
Phone: +1234567890
Email: john@example.com
Reason: Project kickoff meeting
```

The AI agent will extract this information automatically, even from unstructured text.

---

## Tech Stack

- **n8n** - Workflow automation platform
- **Google Calendar API** - Event fetching
- **OpenAI GPT-4.1** - Context extraction and structured output
- **Retell AI** - Voice call infrastructure
- **LangChain nodes** - AI agent orchestration within n8n

---

## Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you would like to change.

---

## Author

**amaancoderx** - [GitHub](https://github.com/amaancoderx)

---

## License

[MIT](LICENSE)
