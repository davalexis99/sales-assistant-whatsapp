# Sales Assistant — WhatsApp

AI-powered WhatsApp sales system for Nigerian SMEs. Handles incoming messages, classifies intent, follows up with leads, and sends targeted broadcasts — all while keeping the human in the loop.

## What This Does

This isn't another chatbot that replies with canned responses. It actually understands what someone is saying, figures out where they are in the sales process, and responds accordingly.

**Three workflows working together:**

### WF1 — Classification & Reply Routing
Every incoming WhatsApp message gets classified by DeepSeek. Is this a new lead? A returning customer asking about pricing? Someone ready to buy? The workflow figures it out, pulls up the conversation history from Supabase, and either auto-replies, suggests a reply for the human to approve, or escalates to a real person.

### WF2 — Follow-up Scheduler
Runs twice daily (9am and 3pm, Monday through Saturday). Checks Supabase for customers who haven't heard from you in a while, filters out anyone who opted out, generates personalized follow-up messages via DeepSeek, and sends them through WhatsApp. Built-in anti-spam — no one gets bombarded.

### WF3 — Smart Broadcast
Weekly broadcast every Saturday at 10am. Segments your customer list, respects opt-outs, generates tailored messages per segment, and sends them in controlled batches of 10 with delays to avoid rate limits.

### Shared WF1 — Error Handling
Catches failures across all three workflows, logs them to Supabase, emails you if it's critical, and keeps the system running.

## Tech Stack

- **n8n** — workflow orchestration
- **DeepSeek** — AI classification and message generation
- **Supabase** — customer database, conversation history, analytics
- **WhatsApp Bridge** — message delivery

## Setup

1. Clone this repo
2. Copy `.env.example` to `.env` and fill in your credentials
3. Import the workflow JSONs into your n8n instance
4. Set up the required Supabase tables (see schema below)
5. Configure WhatsApp Bridge webhook
6. Activate the workflows

## Supabase Schema

You'll need these tables in your Supabase project:

- `whatsapp_messages` — raw message log
- `customers` — customer profiles and status
- `conversations` — conversation history
- `customer_analytics` — interaction metrics
- `opt_outs` — broadcast opt-out list

## Environment Variables

See `.env.example` for the full list. You'll need:
- Supabase URL and service role key
- DeepSeek API key
- WhatsApp Bridge credentials
- n8n webhook URLs

## License

MIT
