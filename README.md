# AI Webinar Director (AIWD)

**Plan a webinar and fill its seats — from a single chat with ChatGPT or Claude.**

[Japanese](README.ja.md) · [Website](https://ai-webinar-director.com/) · [Setup guide](https://ai-webinar-director.com/mcp-guide)

![AI Webinar Director: plan a webinar and fill its seats from one chat](images/banner-en.png)

AI Webinar Director (AIWD) is a webinar planning and promotion service by Aiberry Inc.
It connects to your AI assistant through MCP (Model Context Protocol), so you can ask for a webinar plan, a landing page, a registration form and reminder emails in plain language.

It has two parts:

| Part | Connector | What it does | Sign-in | Price |
| :-- | :-- | :-- | :-- | :-- |
| 1. Plan | AI Webinar Director - Plan | Writes the webinar plan and a sample landing page | Not required | Free |
| 2. Promote | AI Webinar Director - Promote | Publishes the landing page, takes registrations, sends reminders | AIWD account (OAuth) | Free to start |

> **Language:** AIWD currently produces its plans, landing pages and emails in Japanese. An English edition is under consideration.

---

## Part 1 — Plan

Tell your assistant what kind of webinar you want. In about 2 to 4 minutes you get a plan with:

- Theme and program
- Speaker candidates — only people whose existence was verified on the web. Unverified slots are shown as "to be decided" instead of an invented name
- Similar webinars that were actually held — only links that were confirmed to open
- An audience-draw forecast, rated ★1 to ★5 on a fixed scale
- A guide to speaker fees
- A sample landing page, chosen from 5 designs to match your audience

The plan and the landing page each get their own shareable URL. They are not registered with search engines.

No sign-in is needed. There is a shared daily limit on new plans across all users (currently 30 per day).

### Connect

Add a custom connector (custom MCP server) with no authentication:

| Assistant | Server URL |
| :-- | :-- |
| Claude | `https://ai-webinar-director.com/mcp/claude` |
| ChatGPT | `https://ai-webinar-director.com/mcp/chatgpt` |
| Other MCP clients | `https://ai-webinar-director.com/mcp/other` |

Claude Code:

```bash
claude mcp add --transport http aiwd-plan https://ai-webinar-director.com/mcp/claude
```

### Example requests

```text
Use AI Webinar Director to plan a patient-acquisition seminar for dental clinics.
The audience is parents in their 30s and 40s in the local area.
```

```text
Plan a webinar where a business software company introduces a new product.
The goal is to generate sales meetings.
```

```text
Make a landing page from the plan you just created.
```

| Tool | What it does |
| :-- | :-- |
| `create_webinar_plan` | Creates the plan |
| `create_webinar_lp` | Creates a sample landing page from a plan |
| `get_webinar_plan` | Shows a plan you already made (read-only) |

---

## Part 2 — Promote

Turn the plan into a live landing page and collect registrations.

- **Publish a landing page with a registration form.** Registrants get a confirmation email, and you get a notification
- **Start from your own details.** You do not need an AIWD plan: give a title, date and content, and AIWD builds the page
- **Check registrations in chat.** Count, capacity, seats left and deadline. Names and email addresses are never sent to the AI assistant; you see them in your AIWD dashboard
- **Edit the form in chat.** Add a field such as "job title", or switch a field between required and optional
- **List on event sites.** AIWD drafts the listing text and image for each of 21 Japanese event sites (Peatix, TECH PLAY, Kokuchees Pro and others). You sign in and press the publish button yourself — the AI never handles your password
- **Reminder and thank-you emails.** Up to 9 scheduled emails: six before the event (2 weeks, 1 week, 3 days, the day before, the morning of, 1 hour before) and three after (thank-you, follow-up, follow-up for those who missed it). You review and approve the wording first

Publishing, closing registration, changing the form and approving emails always happen in two steps: AIWD shows you exactly what will change, and acts only after you agree.

### Connect

Add a custom connector and choose **OAuth** as the authentication method:

```text
https://ai-webinar-director.com/promote/mcp
```

You sign in with your AIWD account and approve the connection. You can disconnect at any time from your AIWD dashboard.

### Example requests

```text
Show me my seminars.
```

```text
On December 20 at 2 pm I'm holding an intro-to-generative-AI seminar for small business owners.
Make a page that takes registrations for it.
```

```text
Add a "job title" field to the registration form and make the company name optional.
```

---

## Coming soon — one tag on your website

We are working toward a simpler way in: paste one tag into your seminar page, and AIWD handles the registration form and the promotion around it.

This is **not available yet**. Watch this repository to hear when it ships.

---

## Your data

- Requests sent through the assistant, and the plans and landing pages made from them, are stored by Aiberry Inc.
- Plan and landing page URLs contain an unguessable string. Anyone who has the URL can view the page
- To write a plan, your request is sent to OpenAI's AI service, and the web is searched for similar webinars and speaker candidates
- Registrant data is shared, with the registrant's consent, with the organizer (you) and Aiberry Inc.

Details: [Privacy](https://ai-webinar-director.com/privacy) · [Terms](https://ai-webinar-director.com/terms)

## Contact

Questions, bug reports and deletion requests: info@aiberry.co.jp

Operated by Aiberry Inc. (Tokyo, Japan) — https://aiberry.co.jp/

© Aiberry Inc. This repository holds documentation only. The service's source code is not published here.
