# AI Receptionist

**A text-message receptionist for independent businesses: it answers customers' questions, takes orders and bookings, and keeps the owner in the loop, around the clock.**

Most small business owners know this moment:

> "A customer texted an hour ago, and I was too busy to answer."

A restaurant in the dinner rush, a plumber under a sink, a stylist with a client in the chair: nobody is free to answer the phone or reply to texts. Customers who don't get an answer go somewhere else. A full-time receptionist is out of reach for most independent businesses.

AI Receptionist answers for them. Customers text the business's number and get a quick, accurate reply in plain language, based only on what the owner has told it. The owner sees every conversation and stays in control.

> Status: texting is in private testing, by invitation only. Voice calls are planned.

![A customer's question, the checked reply, and the draft that was corrected before it was sent (demo data; the business and phone numbers are fictional)](images/showcase-receptionist-checked-reply-dark.png)

*Screenshot uses demo data. The business, customers and phone numbers shown are fictional.*

## What customers can do by text

| Need | What the receptionist does |
| --- | --- |
| **Ask a question** | Answers questions about hours, location, services, menu items and prices, using the business's own information. |
| **Place an order** | Takes a takeout or pickup order, confirms the items and total, and passes it to the business. |
| **Book a time** | Offers open times and books a reservation or appointment, with Google Calendar or Calendly. |
| **Request a service** | Collects the details of a problem, such as a leaking water heater, so the business can follow up. |
| **Leave a message** | Takes a message for the owner when a question needs a person. |

It works for many kinds of business: restaurants and cafés, home services such as plumbers and electricians, appointment businesses such as salons and clinics, and others.

## What owners get

| Outcome | What it means for the owner |
| --- | --- |
| **No missed customers** | Every text gets an answer, including during the rush, after hours and on weekends. |
| **Answers in their own words** | Owners set their hours, menu or services, prices and policies. The receptionist answers from that, and nothing else. |
| **Every conversation in view** | Owners see each customer text and each reply, exactly as the customer saw it, with anything that needs a look called out. |
| **Their calendar, kept up to date** | Bookings go straight into the owner's Google Calendar or Calendly. |
| **Protection from pranks** | Likely pranks, fake orders and abusive messages are flagged for the owner, who can block a number from texting or calling with one tap. |
| **A safe hand-off** | When a question is outside what the business has said, the customer is told the team will get back to them, and the owner hears about it. |

![Likely prank and abusive texts flagged for the owner (demo data; phone numbers are fictional)](images/showcase-receptionist-prank-flags-dark.png)

*Screenshot uses demo data. The phone numbers and messages shown are fictional.*

## Why owners can trust it

A receptionist that makes things up is worse than none, so the product is built to stay inside what the owner has said.

- **It answers only from the business's own information.** It doesn't invent prices, hours, discounts or promises.
- **Every reply is checked before it is sent.** Facts in a reply are compared with the business's information. A reply that doesn't match is corrected, or held for the team instead of being sent.
- **Nothing is "booked" unless it really is.** A booking or order is confirmed to the customer only after it has been saved.
- **Safety comes first.** For businesses such as gas and electrical services, emergency messages get fixed safety guidance right away, and the team is alerted.
- **Sensitive information stays out of texts.** It never asks for card numbers, passwords or other sensitive details.
- **The owner decides.** A flagged number is never blocked on its own. The owner chooses, and can undo it at any time.

## Privacy between businesses

Many businesses share the same service, and each one's customers, conversations and settings are kept apart. Every request is tied to one business, and one business can never see another's customers or messages. Customers can reply STOP at any time to stop receiving texts.

## Engineering overview

The work spans product design, AI agent design, messaging, calendar integration, security and testing.

### Architecture (high level)

```mermaid
flowchart LR
    C["Customer"] -->|text message| SMS["SMS"]
    SMS --> APP["Python web service"]
    APP --> AGENT["AI agent<br/>(Claude)"]
    AGENT --> BIZ["The business's own info<br/>hours, menu, services"]
    AGENT --> CAL["Google Calendar<br/>or Calendly"]
    AGENT --> CHECK["Reply check<br/>in code"]
    CHECK -->|checked reply| SMS
    SMS --> C
    APP --> OWNER["Owner's view<br/>conversations, bookings, blocks"]
```

Every request is tied to one business, and every incoming message is verified before anything is processed.

### Stack

| Area | Technology |
| --- | --- |
| Backend | Python, FastAPI, Jinja2, Pydantic |
| AI | Anthropic Claude as a tool-using agent, with code-based checks on every reply |
| Messaging | Twilio SMS |
| Calendars | Google Calendar (OAuth) and Calendly |
| Cloud | AWS (NoSQL database, email, secrets management), Docker |
| Sign-in | Auth0 with owner and admin roles |
| Quality | pytest automated tests, run before every deploy |

### Engineering challenges solved

- **Keeping an AI agent honest with customers.** The agent can only act through a small set of tools, and every reply is checked in code before it reaches the customer. A reply that fails is fixed or held, never sent as is.
- **One product, many kinds of business.** A restaurant, a plumber and a salon need very different conversations. Each business starts from a template for its type and the owner fills in the details, with no code changes.
- **Real bookings, not promises.** Availability and bookings come from the owner's actual calendar, and a booking is confirmed only once it is saved.
- **Multi-tenant isolation.** Many businesses share one service. Every data call must name its business, and tests check that one business can never see another's customers or conversations.
- **Abuse handling that keeps the owner in charge.** Pranks, threats and message flooding are flagged for review, and blocks apply to both texts and calls.
- **Texting compliance.** Opt-out, help and consent rules for business texting are handled, and replies go only to customers who texted first.
- **Encrypted connections to outside accounts.** Calendar connections are stored encrypted and scoped to one business.

## What's next

- Voice: answering phone calls the same way it answers texts
- More business templates
- Wider testing with independent businesses

These are priorities, not commitments.

---

The source code and detailed design are private. For a demo, a code walkthrough or to join the test program, please get in touch.

AI Receptionist is a product of Edge With AIS, a d/b/a of Applied Intelligence Solutions LLC.
