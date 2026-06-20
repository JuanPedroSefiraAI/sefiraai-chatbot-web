# ChatbotWeb — Intent-Routing Website Chatbot with Lead Capture

A production website chatbot built with n8n that does more than answer FAQs — it classifies user intent in real time and automatically routes conversations to the right behavior: answering questions from a knowledge base, or capturing lead information and sending it straight to your inbox.

Built by [Juan Pedro Torres](https://www.linkedin.com/in/juanpedrotorressefiraai) · [Sefira AI](https://sefiraai.com) — AI automation for SMEs and IT teams.

## What it does

This is a **dual-agent chatbot** with intent classification at its core:

1. **Text Classifier** analyzes every incoming message and routes it into one of two paths:
   - **FAQs / general inquiries** → handled by the `chatbot_web` agent
   - **Lead generation intent** (e.g. "I want an automation service") → handled by the `captar_leads` agent

2. **FAQ Agent (`chatbot_web`)**
   - Answers strictly from a connected Google Sheets knowledge base (`faqs`)
   - Explicitly instructed to never invent information outside its domain — grounded responses only
   - Maintains conversation context via session-based memory

3. **Lead Capture Agent (`captar_leads`)**
   - Detects buying intent and proactively asks for the missing information it needs (automation type, phone number, name)
   - Sends a formatted email via Gmail with the captured lead data
   - Keeps its own independent conversation memory

## Architecture

```
Chat Message Received (public webhook)
            │
            ▼
      Text Classifier
      ├── FAQ / general → chatbot_web agent
      │                       │
      │                       ├── Tool: faqs (Google Sheets)
      │                       └── Memory: session-based
      │
      └── Lead intent → captar_leads agent
                              │
                              ├── Tool: Send Email (Gmail)
                              └── Memory: session-based
```

## Why this matters

Most website chatbots are single-purpose: either a static FAQ bot or a lead form in disguise. This workflow combines both behaviors in a single conversational interface, using **intent classification** to decide which "personality" should respond — without the user ever noticing the handoff. Each agent has its own memory, its own tools, and a strict system prompt that prevents hallucinated answers about the business.

## Stack

- **n8n** — workflow orchestration
- **OpenAI API** (gpt-4o-mini) — intent classification + both conversational agents
- **Google Sheets** — FAQ knowledge base
- **Gmail API** — automated lead notification emails
- **n8n Chat Trigger** — public-facing webhook for website embedding

## Setup

1. Import `workflow.json` into your n8n instance
2. Connect your own credentials:
   - OpenAI API key
   - Google Sheets OAuth2 (connect to your own FAQ spreadsheet)
   - Gmail OAuth2 (connect to your own inbox)
3. Update the `sendTo` field in the Gmail node with your own notification email
4. Populate your FAQ spreadsheet with your business's actual Q&A content
5. Adjust both system prompts to reflect your agency's tone and services
6. Activate the workflow and embed the public chat webhook on your website

> Credentials are **not** included in the exported JSON — you'll need to reconnect your own. Note: replace the placeholder notification email before deploying.

## About

I'm Juan Pedro, founder of **Sefira AI**, an automation agency helping SMEs and IT teams implement practical AI solutions — from customer-facing chatbots to internal support automation.

📧 jtorres@sefiraai.com
🔗 [sefiraai.com](https://sefiraai.com)
