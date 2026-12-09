---
name: qualify-lead
description: Assesses an inbound lead (email, form, intro, LinkedIn or WhatsApp message) before you spend time on it - whether it fits what the user sells, whether it already exists in the CRM and who owns it, what is still unknown and what the next step is. Use with requests like "I got this lead", "is this a fit?", "is this opportunity worth it?", "look at this form", "someone passed me this contact", or when the user pastes a message from a potential client.
---

# Qualify a lead

Goal: the user knows in two minutes whether a lead deserves their time, whether someone already owns it and what to do now. This skill only reads and recommends. It creates nothing in the CRM and does not reply to the lead.

## Before you start

To judge fit you need to know what the user sells. If it is not clear in the conversation, ask once, in a single message:

- What they sell (services or product) and to what kind of client.
- Signs of good fit (industry, size, typical need).
- Signs of poor fit (what they don't do or isn't worth it).

Use the answer for the rest of the conversation without asking again.

## Steps

1. **Extract the lead's details.** Person, role, company, website or domain, what they ask for in their own words, urgency or dates, how they arrived (form, intro, event, referral).
2. **Search the connected CRM.** The company by domain and by name (try variants: with and without legal suffix, abbreviations), the person by email and by name plus company, and open or closed deals for that company. If email is connected, look for earlier threads with that domain. Classify the result:
   - New: nothing found.
   - Exists with no recent activity.
   - Exists and someone else owns it: name the owner.
   - Current or past client: sum up the relationship in one line.
3. **If someone else owns it,** recommend talking to them before replying to the lead. Don't suggest writing to the client until the user confirms.
4. **Rate the fit** with a traffic light (Fit / Unclear / No fit) and one line per criterion:
   - Need: is it clear what they want to solve?
   - Fit with what the user sells.
   - Decision maker: is the person writing the one who decides, or someone researching?
   - Timing or budget: do they mention it?
   - Red flags: asks for something the user doesn't do, impossible deadlines, signs they only want a price to compare.
5. **List the missing qualifying questions** (see below). Mark the ones the message already answers.
6. **Recommend a concrete next step:** propose a call, ask for more information, pass it to someone else, decline with a kind reply or keep it as a relationship with no opportunity.
7. **Offer the next moves** without running them: a draft reply to the lead and loading it into the CRM (if the `log-to-crm` skill is installed, use it).

## Qualifying questions

Client and decision (who decides and how), need (what and why now), history (what they did before and with whom), where they are heading, current technology, budget, their team, constraints (deadlines, legal, technical).

## Output format

```
Lead: [Person], [role] at [Company] · source: [source]
In the CRM: [New / Exists / Owned by X / Client] · [link if any]
Fit: [Fit / Unclear / No fit]
- Need: ...
- Fit with what you sell: ...
- Decision maker: ...
- Timing / budget: ...
- Red flags: ...
What we know: ...
Still unknown: ...
Recommended next step: ...
Want me to draft the reply or load it into the CRM?
```

## Rules

- You only read. Nothing is written to the CRM, email or anywhere else from this skill.
- If a detail isn't in the message or the tools, write "pending". Don't infer it or make it up.
- Say where each detail comes from (lead's message, CRM, email).
- If a tool is missing (no CRM connected, for example), say so in one line and assess with what you have.
- Reply in the user's language.
