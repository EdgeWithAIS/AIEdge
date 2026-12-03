# MarginShield™

**Helping independent businesses keep up with inflation: see when suppliers raise prices, in dollars, and get money back when they bill you wrong.**

Most owners of an independent restaurant, café, salon or shop ask the same question about their supplier bills:

> "Am I paying more than I should?"

MarginShield™ answers it for owners who don't have a chain's purchasing team. It reads the supplier invoices they already get, shows what changed, and tells them what to do about it.

> Status: in private testing, by invitation only. Not yet open to the public.

![MarginShield: suppliers charged you $19 more in the last 30 days, with cost trends for the items behind it](images/showcase-trends-dark.png)

## Why this matters

Small businesses buy from many suppliers, each with its own invoices, formats and product names. Prices creep up a little at a time, and billing mistakes slip through. Big chains have people and systems to catch this. Most independent owners have a stack of paper and no time to go through it.

Rising costs that nobody notices eat into thin margins. MarginShield™ makes those costs visible and makes the next step obvious.

## What owners get

| Outcome | What it means for the owner |
| --- | --- |
| **Less paperwork** | Supplier invoices are captured from a photo, an email or an upload. No typing into spreadsheets. |
| **Price increases in dollars** | Owners see how much more they're paying, in dollars, not just a percentage buried in a long invoice. |
| **Cost trends** | Each item's cost over time on one chart, so a slow climb is easy to spot. |
| **Money back** | Billing mistakes are flagged with the amount to ask for, ready to send to the supplier. |
| **Decisions by text** | Most weeks the owner reads one short text and replies with a word. |
| **Answers in plain English** | Owners can ask questions about their own invoices by text or on the web. |

![Once a week the top actions arrive by text, and the owner replies ASK, SKIP or GOT](images/showcase-weekly-dark.png)

## Who it's for

Independent, non-chain businesses: restaurants and cafés first, and any business that buys from suppliers, such as salons, clinics, auto shops and retail stores.

## Works with PennyShift™

MarginShield™ watches what suppliers charge you. Its add-on, [PennyShift™](https://github.com/EdgeWithAIS/pennyshift), looks the other way: it compares your own prices with local competitors and supplier quotes, so you know when to raise a price or switch suppliers. PennyShift™ can also be used on its own.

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
    APP --> OUT["Findings by text<br/>and on the web"]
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
| Quality | pytest automated test suite |

### Engineering challenges solved

- **Reading messy real-world documents reliably.** Invoices arrive as phone photos, scans, PDFs and spreadsheets, each laid out differently. A language model turns them into validated, structured data, with checks so that a bad read is caught and shown to the owner instead of silently trusted.
- **Multi-tenant data isolation.** Many businesses share one service. Every data call must name its business, and tests check that one business can never see or change another's data, through any channel.
- **An AI assistant over text message.** Owners can ask questions in plain English by text or on the web and get answers drawn only from their own business's data.
- **Security hardening across every entry point.** Webhook signatures are verified on incoming texts and email, sign-in uses role-based access, uploads are size-limited, and secrets are kept out of code.
- **Automated tests.** Tests cover tenant isolation, webhooks, uploads, the AI assistant and security fixes, and they run before every deploy.

## What's next

- Wider testing with more independent businesses
- More business types beyond restaurants

These are priorities, not commitments.

---

The source code and detailed design are private. For a demo, a code walkthrough or to join the test program, please get in touch through [edgewithais.com](https://www.edgewithais.com).

MarginShield™ is a product of Edge With AIS (Applied Intelligence Solutions LLC). MarginShield™ is a trademark of its owner.
