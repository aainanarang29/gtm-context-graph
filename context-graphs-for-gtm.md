# Context graphs for GTM teams

A plain-English explainer, written by a marketer for marketers.

## What "context" means in GTM

Your AI tools already know a lot about a buyer. Funding, hiring, news, intent. That's data.

Context is data plus the story around it. Who's involved. What's happened between you. Why past decisions went the way they did.

Data tells an AI what happened. Context tells it what to do next.

## The layers of context

Take one target account. Call it Sugarplum Inc.

| Layer | The question it answers | Sugarplum example |
|---|---|---|
| 1. What's happening at the company | What's changing right now? | Raised a Series B, hiring 3 RevOps roles |
| 2. Who's involved in buying decisions | Who decides, who influences, who can block? | Carla (Head of Growth), the CFO, Security |
| 3. Our existing relationships | What's our history with them? | 2 demos last year, Carla came to our exec dinner |
| 4. The reasoning behind previous decisions | Why did past deals go the way they did? | Lost the Q2 deal: the security review stalled |
| 5. Channel context | What have we learned from running our own channels? | A targeted banking list showed up at ~46% to a webinar, against ~28% across the program |

Layer 1 is easy to buy. Layers 2 and 3 sit in your CRM and inbox. Layer 4 is the most important and the most often missing. Layer 5 is what this repo shares.

## Where that context lives today

- CRM
- Emails
- Meeting transcripts
- People's heads

Most of layers 4 and 5 live in the last one. When someone leaves, it leaves with them.

## What a context graph is

A context graph connects all of it in one place an AI agent can read.

People, companies, meetings and deals become nodes. The links between them become edges. Every decision gets logged with its reason.

The difference from what you have now:

- **A database** stores records.
- **A knowledge graph** connects those records. Carla works at Sugarplum.
- **A context graph** also stores what happened around each interaction, and why. Carla's team paused the deal because the security review stalled.

## How one gets built

1. **Data ingestion.** APIs, integrations and webhooks pull data in from every system.
2. **Entity resolution.** Carla in your CRM and carla@sugarplum.com are recognised as the same person.
3. **Relationship mapping.** People, companies, meetings and deals get connected as nodes and edges.
4. **Decision traces.** Every outcome gets its reason: why it happened, what constraints existed, and who decided.
5. **Agent orchestration.** Agents pull this context, recommend or take action, and feed the outcome back in.

It's a loop. Every outcome becomes new context for the next decision.

## Why it matters now

- **Data is turning into a commodity.** Every team's agents can access the same firmographics and intent signals.
- **Judgement doesn't come in a data feed.** What your team tried, what worked and why is the part nobody else has.
- **Vendors are racing to own this layer.** ZoomInfo launched GTM One around a context graph in December 2026. The idea took off after a Foundation Capital essay on decision traces in December 2025.

## You can start without a vendor

Write your decisions down. For each channel, campaign or deal, log three things:

1. What we decided
2. Why: the constraints, and who decided
3. What came out of it

That's a decision log. Keep it in markdown next to your context files and any AI tool can read it.

## How this repo maps to the layers

| Layer | Where it lives here |
|---|---|
| 5. Channel context | `webinar-playbook/context.md`, `event-playbook/context.md` |
| 4. Reasoning behind decisions | `decision-log.md` in each folder |
| Turning both into repeatable plays | `SKILL.md` in each folder |

Visual explainer: [Context Graphs, explained](https://claude.ai/artifact/LNkzcaQTA9VcDa9REWZnPG)
