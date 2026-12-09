---
name: log-to-crm
description: Creates contacts, companies and deals in the connected CRM without duplicates and with complete fields, in the right order - search, contact, company, association and deal - showing everything it will write first. Also updates existing records showing before and after. Use with requests like "load this into the CRM", "add X", "create the deal for X", "put this lead in HubSpot, Salesforce or Pipedrive", "update X's deal", or after a meeting or proposal with a new contact.
---

# Log to the CRM without duplicates

Goal: every new CRM record is right the first time. No duplicates, associated with what it should be and with the fields the team needs to work it.

## 1. Learn the CRM before writing

The first time in the conversation, read the connected CRM's setup:

- Available pipelines and stages.
- Required properties and the most used ones on contacts, companies and deals.
- Allowed values in dropdowns (source, industry, service type...).
- Who the user is as record owner.

If there are several pipelines or the stage isn't obvious, ask which to use and remember it for the conversation.

## 2. Search everything before creating anything

- **Company:** by domain and by name, with variants (with and without legal suffix, abbreviations, trade name).
- **Contact:** by email and by name plus company.
- **Deals:** open and recent ones for that company.

With what you find:

- If it exists, use the existing record. Never create a parallel one.
- If it exists but someone else owns it, tell the user and stop until they confirm.
- If two records look like the same one, flag it as a possible duplicate. Don't merge them.

## 3. Creation order

1. Contact.
2. Company.
3. Contact-company association.
4. Deal, associated with the contact and the company.
5. Note or activity with the context: where it came from, what they asked for and the next step.

## 4. Minimum fields

- **Contact:** first name, last name, email, role, company, phone if available, source.
- **Company:** name, domain, country or city, industry if known.
- **Deal:** an easy-to-read name (for example "Company · Service · month and year"), pipeline, stage, amount, expected close date, owner, source and next step.

If the user doesn't give the amount or the date, leave them empty and mark them as pending in the summary. Don't put an estimated figure on your own.

## 5. Show before writing

Before creating or changing anything, show a table:

| Record | Action | Field | Value | Source |
|---|---|---|---|---|
| Contact | Create | Email | ana@company.com | lead's email |
| Deal | Create | Stage | Qualification | given by you |

For updates, show the current value and the new one. Wait for an explicit OK. If the user corrects something, show the table again.

## 6. Write and verify

Create the records in the order of step 3. Then read them back to check they are right and share the links. If something failed, say so clearly and don't repeat the operation without first checking whether it was created.

## Rules

- Never delete, merge or change a record's owner unless the user explicitly asks.
- Never make up amounts, dates or roles.
- One record per person and per company. When in doubt, ask.
- If no CRM is connected, prepare the table for the user to load by hand.
- Reply in the user's language.
