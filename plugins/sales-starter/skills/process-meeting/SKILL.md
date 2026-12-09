---
name: process-meeting
description: After a meeting with a client or prospect, turns the notes or transcript into an internal summary, a draft follow-up email, proposed CRM changes and open questions for next time. Use with requests like "process the call with X", "do the follow-up for today's meeting", "summarize the meeting and draft the email", "what did we agree with X?", or when the user pastes notes from a meeting that just ended.
---

# Process a meeting

Goal: five minutes after hanging up, the client has their follow-up, the CRM is up to date and the user knows what comes next.

## 1. Find the meeting

- If a meeting notes tool is connected, find the meeting by date, company or attendees. Read the summary and, for specific details (figures, deadlines, commitments), the transcript.
- If the user pastes their notes, work with them.
- If several meetings could match, ask which one.

## 2. Pull out what matters

- Attendees and their role.
- What the client needs and why now.
- Agreements and commitments: who does what and by when.
- Objections, doubts and risk signals.
- Buying signals: budget, timing, decision process.
- Questions left unanswered.
- Next step.

## 3. Deliver four pieces

**Internal summary.** Short bullets with the above. It's for the user and their team, so impressions and risks belong here.

**Follow-up email (draft).**
- Short: thanks, what was agreed, next steps with date and owner, and what was promised to send.
- In the user's tone (if there are earlier emails from them, match their style).
- Nothing internal: no impressions, no risks, no notes from other meetings.
- No figures or commitments that weren't said in the meeting.
- If email is connected and the user gives the OK, leave it as a draft in the thread with the client. Never send it.

**CRM changes (proposed).** Table with current and new value:

| Field | Now | Proposed | Why |
|---|---|---|---|
| Stage | Qualification | Proposal in progress | they asked for a proposal by the 15th |

Include a meeting note with the summary. Wait for an OK before writing. If the `log-to-crm` skill is installed and there are new contacts, use it to add them.

**Open questions.** The qualifying questions still unanswered, for the next call.

## 4. Next move

If a proposal was requested, offer to start it (`proposal` skill) or to prepare the brief for the team to estimate (`estimate-brief` skill).

## Rules

- Nothing is sent or written without an OK. Emails always stay as drafts.
- Don't put the client's words in quotes unless they are verbatim from the transcript.
- If something wasn't clear in the meeting, it goes in as an open question, not as an agreement.
- Notes from internal meetings are never quoted in anything the client sees.
- Reply in the user's language.
