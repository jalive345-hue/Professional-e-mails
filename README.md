# Professional Emails: a Claude Skill

A skill for [Claude](https://claude.ai) that writes and rewrites professional emails in **English**, in the tone you choose: **formal**, **friendly**, or **direct**.

Paste a rough draft (even in another language, such as Italian) and get a polished English email with a clear subject line, in a short and a full version.

## What it does

- Rewrites drafts in a formal, friendly, or direct tone
- Proposes a specific subject line
- Keeps your facts: never invents dates, amounts, or promises
- Asks a short question when key information is missing
- Handles requests, reminders, refusals, apologies, thank-yous, and introductions

## Install

1. Download `professional-emails.skill` (or zip the `professional-emails` folder so that `SKILL.md` is inside it).
2. In Claude, go to **Settings > Capabilities > Skills** and upload the file.
3. Make sure the skill is enabled.

## Usage examples

> Write a formal email to my professor asking for an extension on my thesis, deadline moved to 15 January.

> [paste a draft] Make it direct.

> Scrivi una email di sollecito pagamento per la fattura di novembre, tono cordiale.

## Structure

```
professional-emails/
├── SKILL.md
└── references/
    ├── tones.md
    └── examples.md
```

## License

MIT
