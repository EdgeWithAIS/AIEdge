# Disaster Aid Navigator

**Plain-language help after a disaster: can my household apply for FEMA aid, and by when? In English and Spanish, with every answer checked before it is shown.**

After a flood, fire or storm, families face a stressful question at the worst possible time:

> "Can my household apply for FEMA disaster help, and what is my deadline?"

The information is public, but it is scattered across agencies and hard to read. A county can be declared a disaster area without help being open to households. Deadlines change. A denial letter can leave people unsure what to do next. A misunderstood deadline can mean a missed chance to apply.

Disaster Aid Navigator turns that information into guidance a family can understand and act on. Its guiding principle: **code works out the facts, AI explains them, and code checks the answer.**

> This is an independent guidance tool. It is not a FEMA eligibility decision, a guarantee of assistance, or endorsed by FEMA. Always confirm requirements and deadlines at [DisasterAssistance.gov](https://www.disasterassistance.gov).

![A plain-language answer with deadlines and numbered official sources (demo data; the disaster shown is fictional)](images/showcase-disaster-aid-dark.png)

*Screenshot uses demo data. The disaster, dates and figures shown are fictional.*

## What people can do

| Need | What the Navigator does |
| --- | --- |
| **Check where they live** | Looks up a county, ZIP code or address and says whether household aid is open there and how many days are left to apply. |
| **Understand their options** | Answers recovery questions from official FEMA, SBA, IRS and other government help pages, with numbered sources. |
| **Get help in Spanish** | Asks and answers in Spanish with the same checks as English. |
| **Know what to do next** | Builds a step-by-step recovery plan with deadlines and sources, plus checklists and help with appeals. |
| **Ask it all at once** | Handles a combined question, such as a deadline check plus general advice, in one reply, and shows how it checked. |

## Built for the people who need it

Many people seeking disaster help are older, stressed, or using a phone in a shelter. The app uses large, readable text, one-tap suggested questions, a dark display by default with a light option, and short answers in plain language.

## Why the answers can be trusted

Getting a deadline wrong is worse than giving no answer, so the design keeps the AI away from the facts that matter most.

- **Deadlines come from code, not the AI.** Dates and days remaining are calculated directly from official FEMA disaster records.
- **Answers come only from official sources.** Guidance is drawn from a curated set of government help pages, which refresh automatically every day.
- **Every answer is fact-checked before it is shown.** Dates, numbers and citations in each answer are compared against the source data. Answers that don't match are corrected, or flagged with a clear warning.
- **It says no when it should.** Off-topic or unsupported questions are declined instead of guessed at.
- **Sensitive steps use fixed guidance.** Checklists and appeal help are written in advance rather than improvised.

## Results

| Measure | Result |
| --- | --- |
| Deadline scenarios, including tricky cases | **15 of 15** correct |
| Recovery questions answered correctly with a cited source | **51 of 52** |
| Right source found first | **95%** (right source in the top three: **100%**) |
| Typical answer time | about **5 seconds** |
| Automated tests | **451** |

These come from the project's own evaluation sets, in English and Spanish. They measure technical accuracy, not real-world aid outcomes, and known misses are tracked and worked on.

![A sourced recovery plan (demo data; the disaster shown is fictional)](images/showcase-disaster-aid-dark-plan.png)

*Screenshot uses demo data. The disaster, dates and figures shown are fictional.*

## Engineering overview

The work spans product design, AI agent design, data engineering, search, cloud infrastructure, security and testing.

### Architecture (high level)

```mermaid
flowchart LR
    U["Person asks a question<br/>English or Spanish"] --> APP["Python web app<br/>on AWS"]
    APP --> AGENT["AI agent<br/>(Claude)"]
    AGENT --> FEMA["FEMA records<br/>deadlines calculated in code"]
    AGENT --> KB["Official help pages<br/>search with sources"]
    FEMA --> CHECK["Fact check<br/>in code"]
    KB --> CHECK
    AGENT --> CHECK
    CHECK --> OUT["Checked answer<br/>with sources"]
    OUT --> U
    GOV["Government websites"] -->|daily refresh| KB
```

### Stack

| Area | Technology |
| --- | --- |
| Backend | Python, streaming web responses |
| AI | Anthropic Claude as a tool-using agent, with code-based fact checks |
| Search | PostgreSQL with vector search and reranking, in English and Spanish |
| Data | OpenFEMA disaster declarations, US Census location data |
| Cloud | AWS (containers on ECS/Fargate, serverless database, scheduled jobs, secrets management), Docker |
| Infrastructure as code | Terraform |
| Sign-in | Auth0 with user and admin roles, daily usage limits |
| Quality | pytest (451 automated tests), continuous integration, code scanning, live AI evaluations |

### Engineering challenges solved

- **Keeping an AI agent accurate on facts that matter.** The agent chooses which tools to use, but deadlines are computed in code and every answer is checked against the data before anyone sees it.
- **Messy public data.** Government records include missing dates, duplicates and place names that match more than one county. The app handles these and asks the person when a location is unclear.
- **Search people can rely on.** Retrieval over official pages is measured against an evaluation set, so changes are tested rather than guessed.
- **Knowledge that stays current.** Government pages change, so the knowledge base refreshes itself daily, updates only what changed, and protects itself from bad updates.
- **Bilingual from the start.** English and Spanish run through the same pipeline and the same checks.
- **Measuring AI behavior honestly.** Live evaluations score the agent's answers, including held-back questions it was not tuned on, and misses are reported rather than hidden.
- **Production cloud setup.** Containerized deployment, infrastructure as code, least-privilege database access without stored passwords, and costs tracked per user in an admin dashboard.

## What's next

- Fewer missed refusals on out-of-scope questions
- Alerts when the daily refresh has trouble
- SBA loan deadlines and help preparing documents

These are priorities, not commitments.

---

The source code and detailed design are private. For a demo or a code walkthrough, please get in touch.

Disaster data comes from [OpenFEMA](https://www.fema.gov/about/openfema/data-sets). Guidance draws on public government help pages. Always confirm important decisions with the relevant agency.
