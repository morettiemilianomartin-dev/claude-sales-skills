---
name: pipeline-hygiene
description: Checks the health of the pipeline in the connected CRM - duplicates, empty required fields, deals with no activity or with an overdue close date, stages that don't match what happened, and opportunities discussed in email or meetings that aren't loaded - and returns a prioritized list of fixes. Use with requests like "review my pipeline", "clean up the CRM", "are there duplicates?", "what's stuck?", "is anything missing from the CRM?".
---

# Pipeline hygiene

Goal: a pipeline that reflects reality, so the user sees what's alive and doesn't lose forgotten opportunities. This skill reviews and proposes. It only fixes what the user approves, item by item.

## 1. Set the scope

By default, the open deals owned by the user. If they ask for something else (the whole team, a specific pipeline, a period), adjust. First read the CRM's pipelines, stages and required fields.

## 2. Checks

**Duplicates**
- Companies with the same domain or near-identical names.
- Contacts with the same email.
- Several open deals for the same company and the same service.

**Empty fields**
- Empty amount at proposal stage or later.
- No close date, no owner, no associated contact or company.
- No next step.

**Stuck deals**
- No activity (email, meeting, note, task) in the last 30 days. The user can change the threshold.
- Close date already passed and the deal still open.
- A long time in the same stage compared with the rest.

**Stage that doesn't match**
- There is a proposal email but the stage is still qualification.
- The client said no and the deal is still open.

**Missing from the CRM** (if email or meeting notes are connected)
- Recent conversations with new companies that have no deal in the CRM.

## 3. Deliver the list

Group by priority and give one action per item:

```
Pipeline review · [date] · [scope]
Deals reviewed: [n]

Urgent
- [Deal] · close date overdue by 20 days · proposed: move the date or close as lost · [link]

Important
- ...

Housekeeping
- ...

Possible opportunities not loaded
- [Company] · meeting on [date] · proposed: load with log-to-crm
```

The review's figures come from the CRM. Don't make sales forecasts.

## 4. Fix with an OK

Offer to fix the items one by one or in groups the user picks. Before each change, show the current and the new value. Then verify and share the link.

## Rules

- Never delete or merge records. Flag the possible duplicate and let the user decide (or do it in the CRM itself).
- Don't change owners or close deals without explicit permission.
- If no CRM is connected, explain what to check by hand with this same list.
- Reply in the user's language.
