---
name: proposal
description: Builds a sales proposal as two documents - the internal documentation (context, decisions, risks, estimate and sources) and the clean proposal for the client (context, goals, approach, scope, out of scope, phases, timeline, investment and next steps) - from meetings, email and the CRM. Also rescopes to a budget and prepares follow-on proposals. Use with requests like "build the proposal for X", "they asked me for a quote", "prepare a [service] proposal for X", "the client has [amount], rescope it", "new phase for X".
---

# Sales proposal

Goal: a proposal the client understands, the team can deliver and that leaves nothing out that gets argued about later. It is built as two separate documents: internal matters stay in the documentation and only the proposal reaches the client.

Work the whole proposal in the same conversation (one opportunity, one conversation), so changes and review keep their context.

## 1. Gather the context

Search whatever is connected: meeting notes or transcripts, email threads, the deal in the CRM, earlier proposals to the same client and the team's estimate if it exists.

## 2. Check what's missing

Go over the qualifying questions: client and decision, need, history, where they are heading, technology, budget, their team and constraints. Ask the user only what you can't find, in a single message and five questions at most. Whatever is still unanswered is marked as pending.

The investment comes from the user or from the team's estimate. If you don't have it, don't calculate it: leave it as "[pending]".

## 3. Write the internal documentation

Follow the template in `references/templates.md`. Include the source of every important detail, the decisions made and why, the risks and what is still pending.

## 4. Write the client proposal

Follow the template in `references/templates.md`. Clarity over length: short sentences, the client's benefit before your internal process, and out of scope always written down.

## 5. Check before handing over

- Phases add up to the total.
- The timeline comes from the estimate, not from a wish.
- Everything promised has effort behind it.
- Out of scope is written down.
- The price says what it includes and what it doesn't.
- No made-up data. Whatever is missing is marked.
- Nothing internal in the proposal: costs, margins, internal rates, team names that shouldn't appear, notes from internal meetings or other clients.

If the `review-proposal` skill is installed, offer to run it.

## 6. Save and update

With the user's OK: save both documents in their docs tool (or deliver them as documents in the conversation) and propose the deal update in the CRM (stage, amount, close date) showing before and after.

## Variants

- **The client's budget is lower:** cut scope to reach the figure. Essentials first and the rest as a next phase or option. Write clearly what comes out.
- **New phase or continuation:** review what was done and what was left pending, and frame the proposal as a continuation.
- **Options:** if the user wants to offer a choice, prepare two or three tiers with different scope and investment and a recommendation.
- **Optional extra:** goes at the end and marked as optional, with its own price.

## Rules

- Never make up figures, dates, success stories or client names.
- What the client shouldn't see isn't deleted: it moves to the internal documentation.
- Nothing is saved, shared or written to the CRM without an OK.
- Reply in the user's language. The proposal goes in the client's language and register.
