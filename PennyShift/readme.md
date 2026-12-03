# PennyShift™

**Helping independent businesses keep up with inflation: know when to raise your prices or switch suppliers.**

Owners of an independent restaurant, café, salon or shop set their own prices, often without knowing what nearby competitors charge or whether another supplier would sell them the same thing for less:

> "Are my prices right, and am I buying from the right supplier?"

PennyShift™ answers it with real numbers, in dollars a month, and a one-tap next step.

> Status: in private testing, by invitation only. Not yet open to the public.

![PennyShift: about $1,484 a month on the table, with a suggestion to raise one price](images/showcase-pennyshift-dark.png)

## Why this matters

Costs keep rising, but many small businesses hold their prices for years because they don't know where they stand. Others pay a supplier more than they need to because comparing quotes takes time they don't have.

Big chains have pricing and purchasing teams for this. PennyShift™ gives independent owners the same view without the paperwork.

## What PennyShift™ compares

| Comparison | Who it's for |
| --- | --- |
| **Your prices vs local competitors** | Any business that sets its own prices. Competitor price lists come from a photo, an upload or a public web page, and are checked again on a schedule. |
| **Supplier quotes** | Any business that buys from suppliers. See who sells the same item for less. |
| **Your invoice costs vs USDA prices** | Restaurants only. See how what you pay compares with public USDA market prices. |

## What owners get

| Outcome | What it means for the owner |
| --- | --- |
| **Prices next to competitors** | Each of your items side by side with what nearby businesses charge for the same thing. |
| **Suggestions in dollars** | "Room to raise" suggestions show about how much each one is worth a month. |
| **What changed** | When a competitor's list is checked again, owners see which prices went up or down and what's new. |
| **Your words, your matches** | Different businesses name things differently. The owner confirms a match once, and it's compared from then on. |
| **Cheaper suppliers** | When another supplier is selling the same thing for less, the owner hears about it. |

![PennyShift: what changed on a competitor's list since last time, and how your prices compare](images/showcase-pennyshift-upload-dark.png)

## Who it's for

Independent, non-chain businesses of any kind that set their own prices or buy from suppliers: restaurants and cafés, salons, clinics, auto shops and retail stores.

## On its own or with MarginShield™

PennyShift™ can be used on its own. It is also an add-on to [MarginShield™](https://github.com/EdgeWithAIS/marginshield), which reads supplier invoices and flags price increases and billing mistakes. Together, one watches what you pay and the other watches what you charge.

## Engineering overview

The work spans product design, backend, AI integration, cloud setup, security and testing.

### Architecture (high level)

```mermaid
flowchart LR
    O["Business owner"] -->|photo or upload| WEB["Web app"]
    PUB["Public price pages"] -->|scheduled checks| APP
    WEB --> APP["Python web service"]
    APP --> AI["AI document reading<br/>(Claude)"]
    AI --> APP
    APP <--> DATA["Cloud storage<br/>and database"]
    APP --> OUT["Comparisons and suggestions<br/>on the web and by text"]
    OUT --> O
```

Every request is tied to one business, and only the owner's confirmed matches are used in comparisons.

### Stack

| Area | Technology |
| --- | --- |
| Backend | Python, FastAPI, Jinja2, Pydantic |
| AI | Anthropic Claude with structured (schema-checked) output, image and PDF input |
| Cloud | AWS (object storage, NoSQL database, secrets management), Docker |
| Messaging and sign-in | Twilio SMS, Auth0 |
| Documents | Photos, PDF, Excel and Word price lists, public web pages |
| Quality | pytest automated test suite |

### Engineering challenges solved

- **Reading price lists in any format.** Menus, price sheets and quotes arrive as photos, PDFs, spreadsheets and web pages. A language model turns them into validated, structured data that the owner reviews before anything is saved.
- **Matching items across businesses.** Two businesses rarely name the same thing the same way. Matches are suggested, confirmed once by the owner, and remembered.
- **Safe fetching of public web pages.** Fetching is hardened against server-side request forgery (no internal or private addresses, checked again on every redirect) and respects robots.txt.
- **Multi-tenant data isolation.** Many businesses share one service. Every data call must name its business, and tests check that one business can never see or change another's data.
- **Automated tests.** Tests cover tenant isolation, uploads, web fetching and security fixes, and they run before every deploy.

## What's next

- Wider testing with more independent businesses
- More business types and more public price sources

These are priorities, not commitments.

---

The source code and detailed design are private. For a demo, a code walkthrough or to join the test program, please get in touch through [edgewithais.com](https://www.edgewithais.com).

PennyShift™ is a product of Edge With AIS (Applied Intelligence Solutions LLC). PennyShift™ is a trademark of its owner.
