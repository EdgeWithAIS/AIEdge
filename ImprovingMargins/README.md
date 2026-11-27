# MarginShield™ and PennyShift™

**Helping independent businesses keep up with inflation: know when suppliers raise prices, get money back when they overcharge, and price your own items with confidence.**

Most owners of an independent restaurant, café, salon or shop have the same question:

> "Am I paying more than I should, and am I charging enough?"

MarginShield™ and PennyShift™ answer it for owners who don't have a chain's purchasing team. Each works on its own, and together they work as a pair.

> Status: in private testing, by invitation only. Not yet open to the public.

![Owner overview: what suppliers charged you this month and what needs your attention](images/showcase-overview-dark.png)

## Why this matters

Small businesses buy from many suppliers, each with its own invoices, formats and product names. Prices creep up a little at a time, and billing mistakes slip through. Big chains have people and systems to catch this. Most independent owners have a stack of paper and no time to go through it.

At the same time, owners have to set their own prices without knowing what nearby competitors charge, or whether their costs have quietly risen.

Rising costs that nobody notices eat into thin margins. These products are built to make those costs visible, and to make the next step obvious.

## The two products

| Product | The question it answers |
| --- | --- |
| **MarginShield™** | "Are my suppliers charging me more, or charging me wrong?" |
| **PennyShift™** | "Are my own prices right, and where can I make more money?" |

![PennyShift: dollars a month at stake and a one-tap price suggestion](images/showcase-pennyshift-dark.png)

## What owners get

| Outcome | What it means for the owner |
| --- | --- |
| **Less paperwork** | Supplier invoices are captured from a photo, an email or an upload. No typing into spreadsheets. |
| **Price increases in dollars** | Owners see how much more they're paying, in dollars, not just a percentage buried in a long invoice. |
| **Money back** | Billing mistakes are flagged with the amount to ask for, ready to send to the supplier. |
| **Smarter pricing** | Owners see their prices next to local competitors, with suggestions worth real dollars a month. |
| **Cheaper suppliers** | When another supplier is selling the same thing for less, the owner hears about it. |
| **Decisions by text** | Most weeks the owner reads one short text and replies with a word. |

## Who it's for

Independent, non-chain businesses: restaurants and cafés first, and any business that buys from suppliers and sets its own prices, such as salons, clinics and shops.

## Engineering overview

The work spans product design, backend, AI integration, cloud setup, security and testing.

### Architecture (high level)

```mermaid
flowchart LR
    O["Business owner"] -->|photo by text| SMS["SMS / MMS"]
    O -->|forwarded email| EM["Inbound email"]
    O -->|upload| WEB["Web app"]
    SMS --> APP["Python web service"]
    EM --> APP
    WEB --> APP
    APP --> AI["AI document reading<br/>(Claude)"]
    AI --> APP
    APP <--> DATA["Cloud storage<br/>and database"]
    APP --> OUT["Findings and suggestions<br/>by text and on the web"]
    OUT --> O
```

Every request is tied to one business, and every channel is verified before anything is processed.

### Stack

| Area | Technology |
| --- | --- |
| Backend | Python, FastAPI, Jinja2, Pydantic |
| AI | Anthropic Claude with structured (schema-checked) output, image and PDF input |
| Cloud | AWS (object storage, NoSQL database, inbound email, secrets management), Docker |
| Messaging and sign-in | Twilio SMS/MMS, Auth0 |
| Documents | Photos, PDF, Excel and Word invoices |
| Quality | pytest, 104 automated tests |

### Engineering challenges solved

- **Reading messy real-world documents reliably.** Invoices arrive as phone photos, scans, PDFs and spreadsheets, each laid out differently. A language model turns them into validated, structured data, with checks so that a bad read is caught and shown to the owner instead of silently trusted.
- **Multi-tenant data isolation.** Many businesses share one service. Every data call must name its business, and tests check that one business can never see or change another's data, through any channel.
- **An AI assistant over text message.** Owners can ask questions in plain English by text or on the web and get answers drawn only from their own business's data.
- **Safe fetching of public web pages.** The product reads public price pages. Fetching is hardened against server-side request forgery (no internal or private addresses, checked again on every redirect) and respects robots.txt.
- **Security hardening across every entry point.** Webhook signatures are verified on incoming texts and email, sign-in uses role-based access, uploads are size-limited, and secrets are kept out of code.
- **Automated tests.** 104 tests cover tenant isolation, webhooks, uploads, the AI assistant and security fixes, and they run before every deploy.

## What's next

- Wider testing with more independent businesses
- More business types beyond restaurants

These are priorities, not commitments.

---

The source code and detailed design are private. For a demo, a code walkthrough or to join the test program, please get in touch.

MarginShield™ and PennyShift™ are trademarks of their owner.
