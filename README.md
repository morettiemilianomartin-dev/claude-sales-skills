# Claude sales skills

![Claude sales skills](docs/social-preview.jpg)

[![License: MIT](https://img.shields.io/badge/license-MIT-black.svg)](LICENSE)
![Skills: 14](https://img.shields.io/badge/skills-14-black.svg)
![Languages: EN · ES](https://img.shields.io/badge/languages-EN%20%C2%B7%20ES-black.svg)

Two Claude plugins with 14 skills to run a complete B2B sales process, from the moment a lead comes in to the renewal. One in English (`sales-starter`) and one in Spanish (`ventas-starter`).

I'm Emiliano Moretti. I've been in sales since 2011, and in 2026 I rebuilt my sales process on Claude, connected to my CRM, my meeting notes and my email. These skills are the public version of that workflow, with nothing from my company or my clients. I explain the whole process, with short videos, at [emilianomoretti.com/en/claude-for-sales](https://www.emilianomoretti.com/en/claude-for-sales/).

**[Leer en español](README.es.md)**

## What's inside

| Skill | What it does | Writes to your tools |
|---|---|---|
| qualify-lead | Tells you whether a lead fits, whether it's already in the CRM and what to do | No |
| log-to-crm | Creates contact, company and deal without duplicates | Yes, with your OK |
| prep-call | One-page brief before every call | No |
| process-meeting | Summary, follow-up email and CRM changes | Yes, with your OK |
| estimate-brief | Brief for the team to estimate and a comparison with the proposal | Only if you ask |
| proposal | Internal documentation and client proposal | Yes, with your OK |
| review-proposal | Checks figures, scope and internal data before sending | Only if you ask |
| send-and-follow-up | Proposal email in two variants and follow-ups | Drafts, with your OK |
| pipeline-hygiene | Duplicates, empty fields and stuck deals | Only with your OK, item by item |
| weekly-summary | Pipeline summary for you or your manager | No |
| handoff | Handoff to the team when you win; reason and lesson when you lose | Yes, with your OK |
| account-renewal | Account review, renewal, cross-sell and reactivation | Yes, with your OK |
| tenders | Go/no-go, eligibility, criteria, checklist and calendar | No |
| create-skill | Turns a task you repeat into your own skill | Only if you save it |

## How to install

### In Claude Code

```
/plugin marketplace add morettiemilianomartin-dev/claude-sales-skills
/plugin install sales-starter@claude-sales-skills
```

For the Spanish version, use `ventas-starter`.

### In the Claude app (web or desktop)

1. Download `sales-starter.plugin` from the [latest release](../../releases/latest).
2. In Claude, open Customize > Plugins and upload the file. Plugins work on Claude's paid plans.
3. Type / in a conversation to see the skills.
4. Try it: "Prep my call with [company]".

### Single skills (free plan)

Download the `.zip` of the skill you want from the [latest release](../../releases/latest) and upload it in Customize > Skills > Create skill > Upload a skill, without unzipping it. Code execution has to be turned on.

## What you need to connect

The skills don't depend on a specific brand. They use whatever tools you have connected to Claude in each category:

| Category | Examples |
|---|---|
| CRM | HubSpot, Salesforce, Pipedrive |
| Meeting notes | Granola, Fireflies, Otter |
| Email | Gmail, Outlook |
| Calendar | Google Calendar, Outlook |
| Docs | Notion, Google Drive, Confluence |
| Team chat | Slack, Teams |

Start with your CRM and your meeting notes. More detail in [CONNECTORS.md](plugins/sales-starter/CONNECTORS.md).

## How every skill works

- They show you what they will write and wait for your OK. Emails stay as drafts.
- If a detail is missing, they mark it as pending. They don't make it up.
- Internal matters (costs, margins, notes) never appear in anything the client sees.
- They store no fixed personal data, so they work for anyone on the team.

## Repository structure

```
.claude-plugin/marketplace.json   Marketplace with both plugins
plugins/sales-starter/            English plugin
plugins/ventas-starter/           Spanish plugin
```

## Feedback

If something doesn't work or you'd like a new skill, [open an issue](../../issues/new/choose). If you adapt them to your process, I'd like to hear how: [emilianomoretti.com](https://www.emilianomoretti.com/en/).

## License

MIT. Use it at your own risk and always review what Claude proposes before approving it.
