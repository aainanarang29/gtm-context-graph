# GTM context graph

The context AI agents need to do real GTM work, written down so any AI tool can use it.

Data tells an AI what happened. It doesn't tell it why. This repo is about the why.

## Two kinds of context

| | Account context | Channel context |
|---|---|---|
| **About** | One buyer | Your own GTM motion |
| **Answers** | What should we do next with this account? | What works in this channel? |
| **Example** | Sugarplum lost the Q2 deal because the security review stalled | A targeted banking list showed up at ~46% to a webinar |
| **Folder** | [`account-context/`](account-context/) | [`channel-context/`](channel-context/) |

## Repo structure

```
gtm-context-graph/
├── account-context/
│   ├── README.md                    The 4 layers for one account, where they come from, how they fit
│   └── account-context-template.md  Fill one in for each priority account
└── channel-context/
    ├── README.md                    What channel context is
    ├── webinar-playbook/            context.md, decision-log.md, SKILL.md
    └── event-playbook/              context.md, decision-log.md, SKILL.md
```

## Start here

1. Read [`account-context/README.md`](account-context/README.md) for the context graph: what to know about an account, where it comes from, and how it fits together.
2. Copy [`account-context/account-context-template.md`](account-context/account-context-template.md) for an account you're working.
3. Browse [`channel-context/`](channel-context/) for what I've learned running webinars and events.

## How to use it with AI

- **Claude on web or desktop:** zip a playbook folder and upload it as a skill, or add the files to a Project.
- **Claude Code:** copy a playbook folder into `~/.claude/skills/`.
- **Any other AI tool:** paste the files into the chat before you ask for a plan.

Then ask something like: "Plan event outreach for [account] using this context."

Visual explainer: [Context Graphs, explained](https://claude.ai/artifact/LNkzcaQTA9VcDa9REWZnPG)

## About me

I'm Aaina Narang. 4 years in B2B marketing. I've worked on four events that together generated a seven-figure pipeline.

I'm building in public at the intersection of GTM and AI-native execution.
