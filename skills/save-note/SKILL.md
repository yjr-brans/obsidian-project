---
name: save-note
description: Save a new Note or update an existing one in a Project's notes/ folder, for the whole Project or for one Ticket. Use whenever something worth keeping comes up (a decision, a learning, research findings, a new Key thing, a new Ticket), when the user asks to "save this" or "note that", or when an existing Note needs new content.
user-invocable: false
---

# Save a Note

Follow the **Notes**, **Saving Notes**, **Tickets** and **Links** sections of the Notes rules (`.claude/notes-rules.md` in the Workspace, loaded through its `CLAUDE.md`; the master is `${CLAUDE_PLUGIN_ROOT}/notes-rules.md`). This skill is the procedure. You decide what is worth keeping; no approval step.

1. **Pick the type and the Project.** The Project is the one the session works in; at the Workspace root, the one the Note is about (ask if unclear).
2. **Ticket or Project?** If it only matters for the Ticket being worked on, it gets `ticket: "[[<Ticket title>]]"` in its properties (see the rules). It then shows in that Ticket's tables, not on the index. A Ticket-only Key thing is not added to the index list; if the Ticket has no `## Key things` section yet, add `## Key things` with `![[Ticket notes.base#Key things]]` after its `## Goal`.
3. **New Note or update?** Glob the Vault for Notes on this. If an existing Note covers the same thing, update it instead of adding a new one.
4. **Title** (new Notes): a short, specific phrase in the Notes language. It is the file name, so leave out `/ \ : * ? " < > | # ^ [ ]`. Glob `**/<title>.md` to be sure it's unique.
5. **Write only what was said or established** in the session or in the Project's own files. No explanations, numbers or reasoning of your own. One sentence from the user can be a one-sentence Note.
6. **Link**: read the Project index's `## Key things` (and, for a Ticket or a Ticket-only Note, that Ticket's own Key things). Link the first mention of each. If the Note is about a Key thing it doesn't name, add a last line `About: [[Key thing]]`. Link nothing else.
7. **Write the file** at `projects/<project>/notes/<type folder>/<title>.md`. For the first Note of a type, also add that type's section (an embed line) to the Project index from `${CLAUDE_PLUGIN_ROOT}/templates/type-section.md`. A new Project-wide Key thing goes into the index's `## Key things` under its group's bullet (add the bullet if the group is new).
8. **Report** in one line: `Saved: <Type> *<title>*` (or `Updated: …`), adding `for Ticket *<title>*` when it belongs to one.

## Properties

Every Note gets the properties from the rules, ending with `remove: false` and an empty `claude:` (the user's request fields). A Decision has `revoke: false` instead of `remove: false`. A Ticket-only Note adds `ticket: "[[<Ticket title>]]"`; a `key` Note adds `group: <word>`; a Ticket adds `status` and `compact-log: false`. Keep all of them when updating a Note.

## Bodies

Headings in the Notes language (see the Language table in the rules).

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
Leave out `## Details` when there is nothing more than the insight.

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

**ticket**: add `status: todo` (or `active` if work starts now) and `compact-log: false` to the properties. Small: about one session, 3–8 steps. If the work is bigger, save several Tickets instead.
```markdown
## Goal
<what done looks like>

## Steps
| Step | Status |
|---|---|
| <step> | ⚪ todo |

## Decisions
![[Ticket notes.base#Decisions]]

## Learnings
![[Ticket notes.base#Learnings]]

## Research
![[Ticket notes.base#Research]]

## Log
- YYYY-MM-DD: <created; why>
```
The three tables fill themselves from the Notes that belong to the Ticket. In a Dutch Workspace the embeds name the translated views (`#Beslissingen`, `#Inzichten`, `#Onderzoek`).

**Any other type**: a short body that fits; keep the first line readable on its own.
