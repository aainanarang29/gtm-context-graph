# Account context: the context graph for one account

What an AI agent needs to know about one account, where each piece comes from, and how it all fits together.

Example account: **Sugarplum Inc.** It's made up.

## The four layers you need

| # | Layer | What it answers | Sugarplum example | Where it comes from |
|---|---|---|---|---|
| 1 | What's happening at the company | What's changing right now? | Raised a Series B, hiring 3 RevOps roles | Data providers, news, job posts, intent signals |
| 2 | Who's involved in buying decisions | Who decides, who influences, who can block? | Carla (Head of Growth), the CFO, Security | CRM contacts, email threads, meeting transcripts |
| 3 | Our existing relationships | What's our history with them? | 2 demos last year, Carla came to our exec dinner | CRM activity, emails, calendar, event guest lists |
| 4 | The reasoning behind previous decisions | Why did past deals go the way they did? | Lost the Q2 deal: the security review stalled | Meeting transcripts, deal notes, and mostly people's heads |

Layer 4 matters most. It's also the one most teams never write down.

## Where it lives today

Scattered across:

- CRM
- Emails
- Meeting transcripts
- People's heads

No single system holds all four layers. Most of layer 4 sits in the last one, and it leaves when the person leaves.

## How it all fits together

A context graph connects those sources into one structure an AI agent can read. Five steps:

1. **Data ingestion.** APIs, integrations and webhooks bring information in from every system.
2. **Entity resolution.** Carla in my CRM and carla@sugarplum.com get identified as the same person.
3. **Relationship mapping.** People, companies, interactions and opportunities get connected as nodes and edges.
4. **Decision traces.** Beyond knowing we lost an opportunity, we capture why, what constraints existed and who made the decision.
5. **Agent orchestration.** Agents retrieve this context, recommend or execute actions, and feed new outcomes back in.

```mermaid
flowchart LR
  S1["Data providers and news"] --> A
  S2["CRM"] --> A
  S3["Emails"] --> A
  S4["Meeting transcripts"] --> A
  S5["People's heads"] --> A
  A["1. Data ingestion"] --> B["2. Entity resolution"]
  B --> C["3. Relationship mapping"]
  C --> D["4. Decision traces"]
  D --> E["5. Agent orchestration"]
  E -->|new outcomes| A
```

It's a loop. Every outcome an agent creates becomes context for the next decision.

## What it looks like for Sugarplum

```mermaid
flowchart LR
  carla["Carla, Head of Growth"] -->|works at| sp["Sugarplum Inc"]
  cfo["CFO"] -->|works at| sp
  sec["Security team"] -->|works at| sp
  sp -->|raised| sb["Series B"]
  sp -->|is hiring| hire["3 RevOps roles"]
  carla -->|attended| dinner["Our exec dinner"]
  carla -->|joined| demos["2 demos last year"]
  sp -->|had| q2["Q2 deal"]
  sec -->|reviewed| q2
  q2 -->|lost because| why["Security review stalled"]
```

## What an agent does with it

Before the next touch, the agent knows:

- **Timing** (layer 1): fresh funding, and they're hiring RevOps.
- **Who to talk to** (layer 2): Carla, with the CFO and Security in the loop.
- **How warm it is** (layer 3): two demos and a dinner.
- **What to lead with** (layer 4): security stalled the last deal, so the security answer goes first.

Without layer 4, it writes one more "congrats on the Series B" email.

## Use it for your own accounts

Copy [`account-context-template.md`](account-context-template.md). Fill one in for each priority account. Paste it into any AI tool before you ask for an account plan or outreach.

Visual version: [Context Graphs, explained](https://claude.ai/artifact/LNkzcaQTA9VcDa9REWZnPG)
