# 🤖 AI Lead Qualification & Routing Workflow — n8n + Google Gemini

> **Automatically score, route, and respond to inbound leads using BANT — no manual triage required.**

Built by **[Avi Chaulagain](https://github.com/avichaulagain)** · [NexFlowz](https://nexflowz.com) — AI Automation Agency

---

## What This Workflow Does

When a lead submits your intake form, this workflow:

1. **Scores the lead** using BANT criteria (Budget, Authority, Need, Timing) via Google Gemini
2. **Routes** them into Hot, Warm, or Cold tracks
3. **Generates a personalized follow-up email** per track — each with a different tone, urgency, and CTA
4. **Sends the email immediately** (Hot) or after a 48–72h randomized delay (Warm / Cold) to avoid triggering spam filters
5. **Falls back gracefully** — unscored/malformed responses default to Cold so no lead ever goes unanswered

---

## Workflow Architecture

```
Form Submission
      │
      ▼
Score Lead (BANT) ── Gemini 2.5 Flash
      │
      ▼
Parse Score JSON ── Set node (strips markdown fences, parses JSON)
      │
      ▼
Route by Score ─────────────────────────────────┐
      │                                         │
    hot                   mid                 cold
      │                    │                    │
Write Hot Email    Write Warm Email    Write Cold Email
      │                    │                    │
Parse Hot Email    Parse Warm Email    Parse Cold Email
      │                    │                    │
Send Hot Email     Wait 48-72h         Wait 48-72h
  (immediate)            │                    │
                  Send Warm Email      Send Cold Email
```

---

## BANT Scoring Logic

| Dimension  | Hot                                | Mid                          | Cold                         |
|------------|-------------------------------------|-------------------------------|-------------------------------|
| **Budget** | Stated ($5k+ or funded)            | Vague but positive ($1k-$5k) | None / very low               |
| **Authority** | CEO, Founder, CTO, Director     | Developer, Analyst, Specialist | Student, Hobbyist            |
| **Need**   | Specific, urgent, business-critical | General business goal         | Vague / personal              |
| **Timing** | ASAP / this week / within month    | 1–3 months                    | Long-term / no timeline       |

**Overall Score Rules:**
- `hot` → 3+ hot indicators AND zero cold
- `cold` → 2+ cold indicators
- `mid` → everything else

---

## Email Track Behaviour

| Track  | Email Tone                         | CTA                          | Timing    |
|--------|------------------------------------|-------------------------------|-----------|
| 🔥 Hot  | Consultative, solution-first       | Book a 15-min call this week  | Immediate |
| 🌤 Warm | Helpful, low-pressure              | Free discovery call or 1-pager | 48–72h   |
| ❄️ Cold  | Friendly, nurture-focused          | Reach back when you're ready  | 48–72h   |

All emails are AI-generated per lead — **no two leads get the same copy.**

---

## Tech Stack

| Tool | Role |
|------|------|
| **n8n** | Workflow automation engine |
| **Google Gemini 2.5 Flash** | BANT scoring + email generation |
| **Gmail (OAuth2)** | Outbound email delivery |
| **n8n Form Trigger** | Inbound lead capture |

---

## Prerequisites

- n8n instance (self-hosted or n8n Cloud)
- Google Gemini API key → set up as `Google Gemini(PaLM) Api account` credential
- Gmail OAuth2 credential configured in n8n

---

## Setup Instructions

### 1. Import the workflow

In your n8n instance:
```
Menu → Import from File → select NexFlowz_Lead_Qualification_FIXED.json
```

### 2. Reconnect credentials

Open each node flagged with a credential warning and map:

| Node | Credential |
|------|-----------|
| Score Lead (BANT) | `Google Gemini(PaLM) Api account` |
| Write Hot / Warm / Cold Email | `Google Gemini(PaLM) Api account` |
| Send Hot / Warm / Cold Email | `Gmail OAuth2` |

### 3. Replace the booking link placeholder

Search the three Gemini prompt nodes for `[BOOKING_LINK]` and replace with your actual Calendly / Cal.com link.

### 4. Test with a sample submission

Use **n8n's built-in test form** (click the Form Trigger node → "Test step") and submit dummy data. Verify:
- The `Parse Score JSON` node outputs a clean `{ "score": "hot"|"mid"|"cold", "reasoning": "..." }` object
- The Switch node routes to the correct branch
- The Gmail send node shows the correct recipient + subject in the output

### 5. Activate

Flip the workflow to **Active**. The form webhook goes live immediately.

---

## Customisation Tips

**Change Gemini model** — swap `models/gemini-2.5-flash` in any Gemini node to `models/gemini-2.5-pro` for higher quality scoring on complex leads.

**Log to Airtable / Google Sheets** — add a parallel branch after `Route by Score` that writes `Name`, `Email`, `Company`, `score`, `reasoning`, and a timestamp to your CRM of choice.

**Notify yourself on hot leads** — add a Gmail or Slack node off `Send Hot Email` to ping yourself whenever a hot lead gets a response.

**Adjust the wait window** — the Warm and Cold delay is a randomized `Math.floor(Math.random() * (72 - 48 + 1)) + 48` hours. Change the `48` and `72` values in the Wait nodes to whatever window suits you.

---

## File Structure

```
📁 nexflowz-lead-qualification/
├── NexFlowz_Lead_Qualification_FIXED.json   ← Import this into n8n
└── README.md                                 ← This file
```

---

## About NexFlowz

NexFlowz is a solo AI automation agency helping small businesses eliminate repetitive work using n8n, Google Gemini, OpenAI, and Vapi. This workflow is part of an open portfolio of real, production-ready automations.

→ [More workflows on GitHub](https://github.com/avichaulagain)
→ Interested in a custom automation? [Let's talk](mailto:avi@nexflowz.com)

---

## License

MIT — free to use, modify, and distribute. Attribution appreciated but not required.

---

*Built with n8n · Powered by Google Gemini · Delivered by NexFlowz*
