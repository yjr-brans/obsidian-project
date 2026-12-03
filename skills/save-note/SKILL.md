---
name: save-note
description: Save a new Note, or update an existing one, in the Project's notes/ folder. Use whenever something worth keeping comes up (a decision, a learning, research findings, a new Key thing, a new Ticket), when the user asks to "save this" or "note that", or when an existing Note needs new content.
---

# Save a Note

Follow the **Notes**, **Saving Notes** and **Links** sections of the Notes rules (`.claude/notes-rules.md` in the Project, loaded through `CLAUDE.local.md`; the master is `${CLAUDE_PLUGIN_ROOT}/notes-rules.md`). This skill is the procedure. You decide what is worth keeping; no approval step.

1. **Pick the type** (see Notes in `notes-rules.md`), and **the project**: the Project folder the session works in.
2. **New Note or update?** Glob the Vault for Notes on this. If an existing Note covers the same thing, update it instead of adding a new one.
3. **Title** (new Notes): a short, specific phrase; it is the file name, so leave out `/ \ : * ? " < > | # ^ [ ]`. Glob `**/<title>.md` to be sure it's unique.
4. **Write only what was said or established in the session.** No explanations, numbers or reasoning of your own. One sentence from the user can be a one-sentence Note.
5. **Link**: read the Project index's `## Key things`. Link the first mention of each. If the Note is about a Key thing it doesn't name, add a last line `About: [[Key thing]]`. Link nothing else.
6. **Write the file** at `notes/<type folder>/<title>.md` in the Project folder (the folder whose `notes/` holds the Project index you loaded). For the first Note of a type, also add that type's section to the Project index (below).
7. **Report** in one line: `Saved: <Type> *<title>*` (or `Updated: …`).

## Properties

Every Note gets the properties from `notes-rules.md`, ending with `remove: false` and an empty `claude:` (the user's request fields, see Requests from Obsidian). A Decision has `revoke: false` instead of `remove: false`. Keep both when updating a Note.

## Bodies

**decision**
```markdown
## Decision
<one or two sentences: what was chosen>

## Why
<the reasons>

## Alternatives
- <option>: <why not>
```

**learning**
```markdown
<the insight in one or two sentences, the first line readable on its own>

## Details
<how it works, how it was found, how to reproduce>
```
Leave out `## Details` when the session gave nothing more than the insight.

**research**: one question per Note; split broad research into several Notes.
```markdown
## Question
<the question>

## Findings
<findings, each with a source link>

## Open
<what's still unknown>
```

**key**
```markdown
<what this thing is, in one or two sentences>

## Facts
- <stable facts worth having at hand>
```

**ticket**: add `status: todo` (or `active` if work starts now) to the properties.
```markdown
## Goal
<what done looks like>

## Steps
| Step | Status |
|---|---|
| <step> | todo |

## Log
- YYYY-MM-DD: <created; why>
```

**Any other type**: a short body that fits; keep the first line readable on its own.

## Index section for a new type

Add it after `## Tickets`, with the type's plural as heading. The file name column is wide; date and the remove checkbox narrow:

````markdown
## Learnings
```base
filters:
  and:
    - type == "learning"
    - project == "<project>"
views:
  - type: table
    name: Learnings
    order:
      - file.name
      - date
      - remove
    columnSize:
      file.name: 520
      note.date: 110
      note.remove: 80
```
````

For **Decisions**, the checkbox column is `revoke`:

````markdown
## Decisions
```base
filters:
  and:
    - type == "decision"
    - project == "<project>"
views:
  - type: table
    name: Decisions
    order:
      - file.name
      - date
      - revoke
    columnSize:
      file.name: 520
      note.date: 110
      note.revoke: 80
```
````
