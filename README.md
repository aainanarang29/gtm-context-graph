# GTM context graph: webinars and events

Context files, decision logs and Claude skills from two channels I run as a B2B marketer: webinars and events.

Most of what I know about running these channels lived in my head. AI agents can't use what's in my head. So I wrote it down in a format they can.

## What's inside

| File or folder | Covers | What it holds |
|---|---|---|
| `context-graphs-for-gtm.md` | Start here | What context means for GTM teams, its layers, and how a context graph is built |
| `webinar-playbook/` | Webinars and roundtables | An 8-session program: 467 registrations, 130 attendees, ~28% blended attendance |
| `event-playbook/` | Conferences and side events | How I pick events, and a 9-source plan for booking meetings before a show |

Each playbook folder has three files:

- `context.md`: what happened, with the real numbers
- `decision-log.md`: what we decided, why, and what came out of it
- `SKILL.md`: a Claude skill that turns both into a repeatable playbook

## Why decision logs

Data tells an AI what happened. It doesn't tell it why.

That gap is the idea behind context graphs, the thing ZoomInfo built GTM One around. A context graph captures decision traces: what was decided, under which constraints, and by whom. This repo is a hand-built version of that for two channels.

The full explainer is in [`context-graphs-for-gtm.md`](context-graphs-for-gtm.md).

Visual explainer: [Context Graphs, explained](https://claude.ai/artifact/LNkzcaQTA9VcDa9REWZnPG)

## How to use it

- **Claude on web or desktop:** zip one folder and upload it as a skill, or add the files to a Project.
- **Claude Code:** copy a folder into `~/.claude/skills/`.
- **Any other AI tool:** paste `context.md` and `decision-log.md` into the chat before you ask for a plan.

Then ask something like: "Plan a 3-session webinar series for [your ICP] using this context."

## What's anonymized

Real numbers, no names. Company names, speaker names and internal CRM details are removed. Speakers are described by role and company type.

For context: the company sells an API platform to enterprise and banking teams. The audience is API, platform and engineering leaders.

## About me

I'm Aaina Narang. 4 years in B2B marketing. I've worked on four events that together generated a seven-figure pipeline.

I'm building in public at the intersection of GTM and AI-native execution.
