---
name: new-project
description: Set up a folder as a Project with Notes (notes folder, Project index, CLAUDE.local.md, a copy of the Notes rules), or refresh the rules in a Project already set up. Use when the user says "new project", "set up notes for <project>", or "update the rules here".
disable-model-invocation: true
---

# Set up a Project

The master Notes rules are `${CLAUDE_PLUGIN_ROOT}/notes-rules.md`.

**Target**: the session's working directory, unless the user names another folder. `<name>` is the target's folder name. It may already contain code and be a git repo. Never touch files outside `notes/`, `.claude/notes-rules.md`, `CLAUDE.local.md` and `.git/info/exclude`.

**Rules come from a parent** when a `CLAUDE.md` or `CLAUDE.local.md` in a folder above the target already imports a `notes-rules.md` (for example an AIworkflow Workspace with Projects in `projects/`). Then skip step 4 and leave out the `@.claude/notes-rules.md` line in step 5.

1. **Check**:
   - The target doesn't exist: ask whether to create it.
   - `notes/<name>.md` already exists: the Project is set up (perhaps by a colleague, in a cloned repo). Only do steps 4–6, then report. Don't touch `notes/`.
   - Otherwise ask for a one-sentence description and for its first Key things (2–5 important things, or none yet).
2. **Create** `notes/` with `keys/` and `tickets/`, each with a `.gitkeep`. Other type folders appear with their first Note.
3. **Create the Project index** `notes/<name>.md` from the template below, and one `keys/<thing>.md` Note (type `key`, properties and body as in the `save-note` skill) per Key thing.
4. **Copy the rules**: `${CLAUDE_PLUGIN_ROOT}/notes-rules.md` → `.claude/notes-rules.md`, overwriting an older copy.
5. **`CLAUDE.local.md`**: create it, or add the missing lines to an existing one without removing anything:
   ```markdown
   # Project notes
   @.claude/notes-rules.md
   This Project's Notes live in `notes/`. The Project index:
   @notes/<name>.md
   ```
6. **If the target is a git repo**, add `CLAUDE.local.md` and `.claude/notes-rules.md` to `.git/info/exclude` if they're not there yet (this leaves the shared `.gitignore` alone). Don't exclude `notes/`: Notes are committed with the Project. Tell the user colleagues will see `notes/`.
7. **Report** what was created or refreshed, and that:
   - new sessions in the target folder load the rules and the index (the current session doesn't yet);
   - the Notes show in Obsidian by opening the target folder as a Vault;
   - after the plugin is updated, running `/notes:new-project` again refreshes the rules copy.

## Project index template

Only `## Key things` and `## Tickets` exist at the start. Sections for other types are added by `save-note` with their first Note. The file name column is wide; status and date narrow.

````markdown
---
type: index
project: <name>
date: <today>
---
<one-sentence description>

## Key things
- [[<Key thing>]]

## Tickets
```base
filters:
  and:
    - type == "ticket"
    - project == "<name>"
views:
  - type: table
    name: All
    order: [file.name, status, date, remove]
    sort:
      - property: date
        direction: DESC
    columnSize:
      file.name: 520
      note.status: 90
      note.date: 110
      note.remove: 80
  - type: table
    name: Active
    filters: status == "active"
    order: [file.name, status, date]
    sort:
      - property: date
        direction: DESC
    columnSize:
      file.name: 520
      note.status: 90
      note.date: 110
  - type: table
    name: Review
    filters: status == "review"
    order: [file.name, status, date]
    sort:
      - property: date
        direction: DESC
    columnSize:
      file.name: 520
      note.status: 90
      note.date: 110
  - type: table
    name: Blocked
    filters: status == "blocked"
    order: [file.name, status, date]
    sort:
      - property: date
        direction: DESC
    columnSize:
      file.name: 520
      note.status: 90
      note.date: 110
  - type: table
    name: Todo
    filters: status == "todo"
    order: [file.name, status, date]
    sort:
      - property: date
        direction: DESC
    columnSize:
      file.name: 520
      note.status: 90
      note.date: 110
  - type: table
    name: Done
    filters: status == "done"
    order: [file.name, status, date]
    sort:
      - property: date
        direction: DESC
    columnSize:
      file.name: 520
      note.status: 90
      note.date: 110
```
````
