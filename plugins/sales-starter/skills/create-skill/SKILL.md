---
name: create-skill
description: Helps turn a sales task the user repeats into their own skill with good rules - shows before writing to any tool, keeps internal matters apart from what the client sees, stores no fixed personal data and does one thing. Also improves existing skills. Use with requests like "I want to make a skill for X", "I do this all the time, can we automate it?", "create a skill that does Y", "improve this skill", or when the user describes a repetitive process in their work.
---

# Create your own skill

Goal: the user ends up with a skill that works the first time on their real cases and that they can share with their team.

## 1. Check it doesn't exist already

Review the skills the user has installed. If one does the same or nearly the same, suggest using or improving it instead of creating another: two similar skills compete and Claude may pick the wrong one.

## 2. Understand the task

Ask whatever is missing, in a single message:

- **When it's used:** the phrases the user would ask for it with.
- **What it needs:** which tools it checks and what data the user provides.
- **What it delivers:** a draft, a document, a message, a table, a change in a tool.
- **What it never does:** for example, send emails or touch the CRM without their OK.
- **A real example** of how they do it today, if they have one.

## 3. Write the skill

Format:

```
---
name: lowercase-name-with-hyphens
description: What it does and when to use it, in the third person, with the real phrases people use to ask for it.
---

# Title

Goal in one or two lines.

## Steps
1. ...

## Output format
...

## Rules
- ...
```

Good practices:

- The description decides when it triggers: include the phrases the user actually uses.
- Instructions in the imperative and concrete. One output example beats three paragraphs explaining it.
- One task per skill. If it does three things, it's three skills.
- If it needs long templates, they go in a separate file inside the skill's folder.

Rules every sales skill should carry:

- Show before writing: any change in a tool is shown and waits for approval. Emails stay as drafts.
- Keep internal and external apart: costs, margins, internal notes and team names never end up in anything the client sees.
- No fixed personal data (the user's name, email or clients), so it works for anyone on the team.
- If a detail isn't there, it's marked as pending. It's never made up.

## 4. Review with the user and save

Show them the full skill and adjust whatever they ask. Then save it with the tools Claude offers at that moment to create or save skills, or deliver it as a file for them to upload.

## 5. Test on real cases

Suggest two or three real cases to test it. If Claude doesn't use it when it should, add the missing phrases to the description. If the result isn't what they expected, adjust the steps or the format.

## 6. Share

If it helps the team, suggest sharing it as a file or including it in a plugin.

## Rules

- Don't save the skill without the user having seen it.
- Don't include credentials, keys or client data inside a skill.
- Reply in the user's language.
