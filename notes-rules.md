# Notes rules

These rules keep each Project's knowledge as **Notes** in its `notes/` folder, readable in Obsidian. They apply to every session inside a Workspace.

This file comes from the `notes` Claude Code plugin. A Workspace holds a copy at `.claude/notes-rules.md`, and running `/obsidian-project` again refreshes it. Change the plugin, not a copy.

## Workspace

```
<Workspace>/                   ← one folder = one Obsidian Vault
├── CLAUDE.md                  ← imports these rules; says the Notes language
├── .claude/notes-rules.md     ← these rules (a copy from the plugin)
├── Home.md                    ← every Project's dashboard, and a Todo checklist
├── bases/                     ← the shared tables (.base files) that indexes and Tickets embed
└── projects/<name>/           ← one Project per folder, usually its own git repo
    ├── CLAUDE.local.md        ← personal, git-excluded; imports the Project index
    └── notes/
        ├── <name>.md          ← the Project index: the Project's dashboard
        ├── keys/  tickets/
        └── <type>/            ← one folder per Note type, created with its first Note
```

- **Every Project lives in `projects/`.** Claude Code loads the Workspace `CLAUDE.md` in every session below it, so the rules apply to every Project.
- **A session in a Project folder** works on that Project. Its index is loaded through `CLAUDE.local.md`.
- **A session at the Workspace root** works across Projects, for example to compare two related ones. Read `Home.md` and the indexes of the Projects involved first. Every Note still belongs to exactly one Project. Save it in the Project it is about, or ask if that's unclear.
- **Home's `## Todo`** is the user's own checklist for loose todos that aren't Tickets (`- [ ] …`). When the user asks to put something on the todo list, add it there; tick it (`- [x]`) when the user says it's done or you finished it in a session. Remove ticked items only when the user asks. It never replaces a Project's Tickets.
- Folders are storage only. The user navigates from `Home.md` and the Project indexes by links and tables.

## Procedures (skills)

The procedures are skills from the `notes` plugin. Invoke them as skills:

| Skill | When |
|---|---|
| `notes:save-note` | something worth keeping comes up, the user asks to save or note something, or an existing Note needs new content |
| `notes:end-session` | the user says "end the session" / "we're done" / "wrap up" |
| `notes:tidy-notes` | the user says "tidy notes" / "clean up the notes" / "what can go" |

The user's only command is `/obsidian-project`. It sets up a Workspace or a Project and refreshes the rules. If the skills are missing, tell the user to install the `notes` plugin.

## Language

The Workspace `CLAUDE.md` says `Notes language: English` or `Notes language: Dutch`. Write Note text, titles, body headings, index headings, table view names and status labels in that language. **Property names and their values stay English** (`type: decision`, `status: active`, `remove`), so the tables work the same in every Workspace. Step statuses in a Ticket's table are values too, so they stay English.

| English | Dutch |
|---|---|
| Key things | Belangrijke zaken |
| Tickets | Tickets |
| Decisions / Learnings / Research | Beslissingen / Inzichten / Onderzoek |
| Goal / Steps / Log | Doel / Stappen / Logboek |
| Decision / Why / Alternatives | Beslissing / Waarom / Alternatieven |
| Question / Findings / Open | Vraag / Bevindingen / Open |
| Details / Facts | Details / Feiten |
| Step / Status | Stap / Status |
| views: Open, All, Active, Review, Blocked, Todo, Done | Open, Alles, Actief, Review, Geblokkeerd, Te doen, Klaar |
| labels: done, active, review, blocked, todo | klaar, actief, review, geblokkeerd, te doen |
| Projects / Todo (on Home) | Projecten / Te doen |
| none yet | nog niets |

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

The Project index has `type: index`, `project`, `date` and `description` (one sentence, shown on Home).

- **Titles are the file name** and unique across the whole Vault: a short descriptive phrase (`Inductor saturates above 8 A at 85 °C`), never `notes.md`. Search the Vault before using a title.
- **Types are not fixed.** Prefer these when they fit:
  - `decision`: what was chosen, why, and the alternatives that lost
  - `learning`: how something actually works; a how-to, gotcha or insight
  - `research`: cited findings on one question; one question per Note, so split broad research into several Notes
  - `key`: a Key thing, linked wherever it's mentioned
  - `ticket`: one piece of work (see Tickets)

  When none fits (a measurement series, a meeting outcome), make a new type with a short lowercase name. Its folder is the plural (`measurements/`).
- **Decisions are the most valuable knowledge.** Whenever the user picks between options, rejects an approach, or sets a direction ("let's do X instead", "no, that doesn't work"), record a Decision right away, with the reason and the alternatives that lost. Don't wait for the end of the session.
- **Ticket or Project?** Before saving a decision, learning or research finding, decide whether it matters beyond the current Ticket.
  - **Only for this Ticket** (how to do one step, a choice that only shapes this piece of work): write it into the Ticket itself, under `## Decisions`, `## Research` or `## Learnings` (see Tickets). No separate Note.
  - **For the whole Project** (still true after the Ticket is done, other work depends on it): a separate Note, which shows on the Project index.
  - When in doubt, keep it in the Ticket. The index holds only what is true for the whole Project, so it stays short.
- **The Project index only shows sections that have Notes.** With the first Note of a type, add that type's section to the index (template in `save-note`).
- Never store Transcripts, raw logs or session dumps as Notes.

## Saving Notes

**You decide what is worth keeping, and write it directly** with `save-note`. Don't ask in chat whether to save something.

- Save what will matter in a later session: decisions, learnings, findings, facts about Key things. Skip trivia and anything the code or git history already says.
- After saving, mention it in one line: `Saved: Decision *…*` (or `Updated:` / `Removed:`, or `Added to Ticket *…*: decision …`).
- Prefer updating an existing Note over adding a near-duplicate.
- Don't commit or push anything unless the user asks.

## Requests from Obsidian

The user leaves requests for Claude in a Note's properties, from Obsidian, without a session open. Obsidian itself does nothing with them.

- `remove` (checkbox): remove this Note. On a Decision it is called `revoke`: undo this Decision.
- `claude` (text): an instruction about this Note, such as a correction ("wrong, we switched to 400 kHz") or something to add.

**At the start of every session**, before the first task, grep the `notes/` folders in scope for `^(remove|revoke): true` and for a non-empty `^claude:`. In a Project that is its own `notes/`; at the Workspace root it is every `projects/*/notes/`. Then:

- **remove / revoke**: move the Note to the Recycle Bin (command in `tidy-notes`), remove `[[links]]` to it from other Notes, and say so in one line (`Removed *…*`). For a revoked Decision, if the Project still works the way it said (rules, code, other Notes), tell the user what follows from it and ask whether to change that too.
- **claude**: carry out the instruction on that Note (and on others it affects), then empty the field and say what changed in one line. If the instruction is unclear or reaches beyond the Notes (code, rules), ask first and leave the field as it is.

## Tickets

A **Ticket** (`type: ticket`, in `tickets/`) is one piece of work. It has `status: todo | active | blocked | review | done`.

**Keep Tickets small.** A Ticket is about one session of work, with 3–8 steps. Split anything bigger into several Tickets, each with a goal it can finish on its own. When planning work, make more, smaller Tickets rather than one big one. When a step turns out to be a multi-session job, make it a new Ticket and link it from the step. Ten small Tickets are better than two vague ones.

Body, in this order:

```markdown
![[Ticket status.base]]

## Goal
<what done looks like>

## Steps
| Step | Status |
|---|---|
| Write the file format | 🟢 done |
| Parser reads it | 🔵 active |

## Decisions
- <what was chosen for this Ticket>: <why>; not <alternative>, because <reason>

## Learnings
- none yet

## Research
- <finding> (<source>)

## Log
- YYYY-MM-DD: <what was done, what's next>
```

- The first line shows the Ticket's `status` with its colored marker. Change the property, never that line.
- `## Decisions`, `## Learnings` and `## Research` hold what is about this Ticket only (see "Ticket or Project?"). Every Ticket has all three; an empty one says `- none yet`. A Ticket may also link Project-wide Notes its work produced there.
- Steps live only in Tickets, never on the Project index. Each step has the same statuses as a Ticket, written with their marker: 🟢 done, 🔵 active, 🟠 review, 🔴 blocked, ⚪ todo.
- Create a Ticket when a piece of work will span sessions or the user asks for one.
- When you start working on a Ticket, set it `active`. When you think it's finished, set it `review`. Only the user (or you, on their word) sets `done`. Use `blocked` with a Log line saying what it waits on.
- When a session works on something that has a Ticket, keep its Log, Steps and sections current. The Ticket is the memory between sessions.
- **Done Tickets are kept.** Never remove one unless the user asks. When a Ticket goes to `done`, check its sections. Anything that turned out to matter for the whole Project gets its own Note, and the Ticket's item becomes a link to that Note.

## Links

- Use `[[wikilinks]]` only, never markdown links between Notes.
- **Only Key things get linked.** The exception: a Ticket may link the Notes its work produced and the Tickets split off from it. The index's `## Key things` list is the rule. Link the **first mention** in a Note, not every mention.
- Key-thing Notes don't link down to their parts (components, files, functions).
- A new Key thing is a new `key` Note plus adding it to the index's `## Key things`.
- Never rename or move a Note yourself: links only update when the user renames inside Obsidian.
