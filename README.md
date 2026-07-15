# Review Generation & Reputation Management — GoHighLevel + n8n

> Built by [Sohag Gain](https://bd.linkedin.com/in/sohaggain) — GoHighLevel Automation Specialist & Founder, [AI Smart Galaxy](https://aismartgalaxy.com)

## 🎯 The Problem

Local businesses live and die by their Google/Facebook rating, but most never systematically ask for reviews — and when they do, a single unfiltered negative review request can do real damage to their public rating.

## 💡 The Solution

I built an automated **Review Generation system** in GoHighLevel, orchestrated with n8n, that requests feedback after every completed job and filters sentiment *before* it goes public:

- Sends a review request 1-2 hours after job completion — not too soon, not forgotten
- Routes every response through a **gateway page** that asks "How was your experience?" first
- Happy customers (😊) are redirected straight to the public Google/Facebook review link
- Unhappy customers (😐) are routed to a private internal feedback form instead — never a public review
- Negative feedback instantly notifies the owner/manager and creates a follow-up task
- Non-responders get a single, non-pushy reminder after 3 days

## 🏗️ Architecture

![Review Generation Architecture](./review-generation-architecture.png)

**Flow summary:**
```
Job Completed
        ↓
Wait 1-2 Hours
        ↓
Send Review Request (gateway page link)
        ↓
Review Gateway Page: "How was your experience?"
        ├── 😊 Happy ──→ Redirect to Google/Facebook (public review)
        └── 😐 Unhappy ──→ Internal Feedback Form ──→ Notify Owner + Create Task
        ↓ (if no click within 3 days)
Wait 3 Days
        ↓
Review Submitted? ──Yes──→ Done ✅
        │
        No
        ↓
Send 2nd Reminder SMS
```

## ⚙️ Tech Stack

- **GoHighLevel** — Workflows, Funnels (gateway page), Forms, Tasks, Contacts
- **n8n** — orchestration for timing, non-responder logic, and status checks
- **GHL LeadConnector API** — Conversations/Messages, Contacts, Tags endpoints

## 🔑 Key Features

- **Sentiment-gated review routing** — the gateway page ensures only happy customers reach the public review platforms
- **Private negative-feedback capture** — unhappy experiences become an internal fix-it opportunity, not a public 1-star review
- **Non-pushy follow-up cadence** — a single, well-timed reminder rather than repeated nagging
- **Fully compliant approach** — feedback is requested, not incentivized for a specific star rating, keeping the system aligned with Google's review policies
- **Reusable across any service business** — restaurants, contractors, clinics, salons

## 📊 Results / Impact

- Filters negative experiences before they become public reviews, protecting the business's star rating
- Increases review volume by making the ask automatic and consistent instead of relying on staff remembering
- Gives owners real-time visibility into unhappy customers while there's still time to make it right

## 📁 Repository Contents

| File | Description |
|---|---|
| `review-generation-workflow.json` | n8n workflow export — main sequence + gateway page and negative-feedback sub-workflow definitions (sanitized) |
| `review-generation-architecture.svg` | Full architecture/flow diagram |
| `README.md` | This file |

## ⚠️ Note on Data

This is a portfolio demonstration built with dummy data. All credentials, phone numbers, account IDs, and client-identifying information have been removed or replaced with placeholders. The workflow logic and structure are production-representative.

## 🙋 About Me

I'm **Sohag Gain**, a GoHighLevel Automation Specialist and Founder of **AI Smart Galaxy** — an AI automation agency specializing in GoHighLevel, n8n, Make.com, Zapier, and AI agent development for businesses looking to scale their lead generation and client operations.

I build systems like this one for real businesses — fully customized to their exact workflow, tech stack, and goals.

- 🌐 Website: [aismartgalaxy.com](https://aismartgalaxy.com)
- 🛠️ Services: [aismartgalaxy.com/services-ai-automation](https://aismartgalaxy.com/services-ai-automation)
- 💼 LinkedIn: [bd.linkedin.com/in/sohaggain](https://bd.linkedin.com/in/sohaggain)

**Want a system like this built for your business?** Let's talk — I can have this customized and live for you in a matter of days.
