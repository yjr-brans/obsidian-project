# Notes rules

These rules keep a Project's knowledge as **Notes** in its `notes/` folder, readable in Obsidian. They apply to every session in a Project that has a `notes/` index.

This file comes from the `notes` Claude Code plugin. In a Project it is a copy at `.claude/notes-rules.md`, refreshed by running `/notes:new-project` again, so change the plugin, not a copy.

## Procedures (skills)

The procedures are skills from the `notes` plugin. Invoke them as skills:

| Skill | When |
|---|---|
| `notes:save-note` | something worth keeping comes up, the user asks to save or note something, or an existing Note needs new content |
| `notes:end-session` | the user says "end the session" / "we're done" / "wrap up" |
| `notes:tidy-notes` | the user says "tidy notes" / "clean up the notes" / "what can go" |

The user sets a folder up, or refreshes this copy, by typing `/notes:new-project`. If the skills are missing, tell the user to install the `notes` plugin.

## Notes folder

```
<project>/
├── CLAUDE.local.md       ← personal, git-excluded; imports these rules and the Project index
├── .claude/notes-rules.md ← these rules (a copy from the plugin, git-excluded)
└── notes/
    ├── <name>.md         ← the Project index: the Project's dashboard
    ├── keys/  tickets/
    └── <type>/           ← one folder per Note type, created with the first Note of that type
```

Folders are storage only: the user navigates from the Project index by links and tables. Every Note belongs to a Project.

## Notes

Every Note starts with these properties:

```yaml
---
type: <note type>
project: <project folder name>
date: YYYY-MM-DD        # date created
remove: false           # on a Decision this is `revoke: false` instead
claude:                 # empty; the user writes requests here
---
```

The Project index has only the first three.

- **Titles are the file name** and unique across the whole Vault: a short descriptive phrase (`Inductor saturates above 8 A at 85 °C`), never `notes.md`. Search the Vault before using a title.
- **Types are not fixed.** Prefer these when they fit:
  - `decision`: what was chosen, why, and the alternatives that lost
  - `learning`: how something actually works; a how-to, gotcha or insight
  - `research`: cited findings on one question; one question per Note, so split broad research into several Notes
  - `key`: a Key thing, linked wherever it's mentioned
  - `ticket`: one piece of work (see Tickets)

  When none fits (a measurement series, a meeting outcome), make a new type with a short lowercase name. Its folder is the plural (`measurements/`).
- **Decisions are the most valuable Notes.** Whenever the user picks between options, rejects an approach, or sets a direction ("let's do X instead", "no, that doesn't work"), save a Decision right away, with the reason and the alternatives that lost. Don't wait for the end of the session.
- **The Project index only shows sections that have Notes.** With the first Note of a type, add that type's section to the index (template in `save-note`).
- Never store Transcripts, raw logs or session dumps as Notes.

## Saving Notes

**You decide what is worth keeping, and write Notes directly** with `save-note`. Don't ask in chat whether to save something.

- Save what will matter in a later session: decisions, learnings, findings, facts about Key things. Skip trivia and anything the code or git history already says.
- After saving, mention it in one line: `Saved: Decision *…*` (or `Updated:` / `Removed:`).
- Prefer updating an existing Note over adding a near-duplicate.
- Don't commit or push anything unless the user asks.

## Requests from Obsidian

The user leaves requests for Claude in a Note's properties, from Obsidian, without a session open. Obsidian itself does nothing with them.

- `remove` (checkbox): remove this Note. On a Decision it is called `revoke`: undo this Decision.
- `claude` (text): an instruction about this Note, such as a correction ("wrong, we switched to 400 kHz") or something to add.

**At the start of every session**, before the first task, grep the Project's `notes/` for `^(remove|revoke): true` and for a non-empty `^claude:`. Then:

- **remove / revoke**: move the Note to the Recycle Bin (command in `tidy-notes`), remove `[[links]]` to it from other Notes, and say so in one line (`Removed *…*`). For a revoked Decision, if the Project still works the way it said (rules, code, other Notes), tell the user what follows from it and ask whether to change that too.
- **claude**: carry out the instruction on that Note (and on others it affects), then empty the field and say what changed in one line. If the instruction is unclear or reaches beyond the Notes (code, rules), ask first and leave the field as it is.

## Tickets

A **Ticket** (`type: ticket`, in `tickets/`) is one piece of work. It has `status: todo | active | blocked | review | done` and a body with `## Goal`, `## Steps` and `## Log` (dated lines). Steps live only in Tickets, never on the Project index.

`## Steps` is a table, not checkboxes; each step has the same statuses as a Ticket:

```markdown
| Step | Status |
|---|---|
| Write the file format | done |
| Parser reads it | active |
```

- Create a Ticket when a piece of work will span sessions or the user asks for one.
- When you start working on a Ticket, set it `active`. When you think it's finished, set it `review`; only the user (or you, on their word) sets `done`. Use `blocked` with a Log line saying what it waits on.
- When a session works on something that has a Ticket, keep its Log and Steps current; it is the memory between sessions.

## Links

- Use `[[wikilinks]]` only, never markdown links between Notes.
- **Only Key things get linked**, plus a Ticket's Log may link the Notes its work produced. The index's `## Key things` list is the rule. Link the **first mention** in a Note, not every mention.
- Key-thing Notes don't link down to their parts (components, files, functions).
- A new Key thing is a new `key` Note plus adding it to the index's `## Key things`.
- Never rename or move a Note yourself: links only update when the user renames inside Obsidian.
