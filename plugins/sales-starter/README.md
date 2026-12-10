# sales-starter

A Claude plugin with 14 skills to run a complete sales process, from the moment a lead comes in to the renewal. Built by Emiliano Moretti from his own workflow. More information and videos at https://www.emilianomoretti.com/en/claude-for-sales/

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

1. Download `sales-starter.plugin`.
2. In Claude, open Customize > Plugins and upload the file. Plugins work on Claude's paid plans.
3. Type / in a conversation to see its skills.
4. Try it: "Prep my call with [company]".

On the free plan, download the individual skills from https://www.emilianomoretti.com/en/claude-for-sales/ and upload them in Customize > Skills.

If your organization has a plugin catalog, it can also be published there.

In Claude Code, install it in two steps:

```
/plugin marketplace add morettiemilianomartin-dev/claude-sales-skills
/plugin install sales-starter@claude-sales-skills
```

## Before using it

- Connect at least your CRM and your meeting notes tool (see CONNECTORS.md).
- If you already have other skills that do the same thing (another proposal skill, for example), turn one of them off so they don't compete.
- Recommended first test, because it only reads: "Prep my call with [company]".

## How every skill works

- They show you what they will write and wait for your OK. Emails stay as drafts.
- If a detail is missing, they mark it as pending. They don't make it up.
- Internal matters (costs, margins, notes) never appear in anything the client sees.
- They store no fixed personal data: they work for anyone on the team.

## Disclaimer

Use it at your own risk and always review what Claude proposes before approving it. You can adapt it to your process.

Version 1.0.0
