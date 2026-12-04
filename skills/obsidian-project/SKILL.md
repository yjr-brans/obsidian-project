---
name: obsidian-project
description: Turn the current folder into a Project dashboard in an Obsidian Workspace, or set up a Workspace. In an empty folder it only creates the structure. In a folder with existing content it scouts that content and asks the user questions to build a full starting picture. Running it again refreshes the rules and the dashboard tables.
disable-model-invocation: true
---

# /obsidian-project

The plugin root is `${CLAUDE_PLUGIN_ROOT}`. It holds the master rules (`notes-rules.md`) and the templates (`templates/`). Follow the rules in `notes-rules.md` for everything you write.

**Target**: the session's working directory, unless the user names another folder. `<name>` is the target's folder name.

## 1. Find out where you are

Look for the **Workspace**: the target itself or the nearest folder above it whose `CLAUDE.md` imports a `notes-rules.md`. Then take the first case that fits:

| Situation | Do |
|---|---|
| The target is the Workspace | **Refresh the Workspace** (step 2), then refresh every Project in `projects/` that has a `notes/<name>.md` (step 3, refresh only). |
| The target is `<Workspace>/projects/<name>` | Step 2 (refresh only, quietly), then **set up the Project** (step 3). |
| The target is somewhere else inside the Workspace | Stop. Explain that Projects live directly in `<Workspace>/projects/`. |
| No Workspace above, and the target is empty* | Ask one question: make this folder a new **Workspace**, or is it meant as a Project (then it must be moved into an existing Workspace's `projects/` first). Language is part of that question: English or Dutch. For a Workspace: step 2. |
| No Workspace above, and the target has content | Stop, change nothing. Explain: a Vault only shows folders inside it, so a Project has to live in a Workspace's `projects/` folder. Tell the user to move this folder into `<Workspace>/projects/` (or create a Workspace first by running `/obsidian-project` in a new empty folder), then open a session there and run `/obsidian-project` again. |

\* **Empty** means nothing but dotfiles and dot-folders (`.git`, `.claude`, `.gitignore`, `.obsidian`).

## 2. Workspace

Create what's missing; never remove anything.

1. `CLAUDE.md` from `templates/workspace-CLAUDE.md`, with the chosen language. If a `CLAUDE.md` exists, keep it. If it doesn't import a `notes-rules.md` yet, add the language line and `@.claude/notes-rules.md` to it. If it already imports one from somewhere else, leave that import alone.
2. Copy `notes-rules.md` to `.claude/notes-rules.md`, overwriting an older copy.
3. `Home.md` from `templates/home.md`, if it doesn't exist. In a Dutch Workspace, the headings are `Projecten`, `Recent` and `Te doen`. If `Home.md` exists, add what's missing from the template: the `## Recent` section with its table before `## Todo`, and `## Todo` at the end. A `## Recent` that is still a ```` ```base ```` table becomes the template's empty Markdown table.
4. `projects/` folder.
5. **Shared tables**: copy every file in `templates/bases/` to `bases/` in the Workspace, overwriting older copies (the plugin owns them). In a Dutch Workspace, translate the view names as the Language table says (keep the file names). Leave other `.base` files in `bases/` alone, except `Ticket status.base`, which is no longer used: move it to the Recycle Bin. Project indexes and Tickets embed these files, so each table lives once instead of in every Note.
6. Report what was created or refreshed. A new Workspace: tell the user to open this folder as a Vault in Obsidian (1.9 or newer) and open `Home.md`. For a Project, they make an empty folder in `projects/`, open a Claude Code session in it, and run `/obsidian-project`.

## 3. Project

Read the Notes language from the Workspace `CLAUDE.md`. Templates are English: translate headings, view names and status labels as the Language table in the rules says. Keep property names and values English.

**Already set up** (`notes/<name>.md` exists, perhaps from a colleague in a cloned repo): don't add or change Notes. Only:
- do steps 3d and 3e;
- bring the index's tables up to date: replace every inline ```` ```base ```` table under `## Tickets`, `## Decisions`, `## Learnings` and `## Research` with the embed line (`![[Tickets.base]]`, …) from `templates/project-index.md` and `templates/type-section.md`. Other types: move their table into a shared `bases/<Plural>.base` as `type-section.md` says.
- bring every Ticket up to the body in the rules: remove a `![[Ticket status.base]]` line, add `compact-log: false` to its properties, give each step status its marker (`done` → `🟢 done`), and make `## Decisions`, `## Learnings` and `## Research` the `Ticket notes.base` embeds. Items written under those headings become Notes: each item that is a `[[link]]` moves to the Ticket's Log (a line `- <today>: Produced [[…]]`), and each written-out item becomes its own Note with `ticket: "[[<Ticket title>]]"` (save-note bodies). This is the one case where the refresh adds Notes.
- group the Key things: give every `key` Note a `group` and turn the index's `## Key things` into the grouped list the rules show.
- add `description:` to the index properties if it's missing, from its first line.

Then report and stop.

**Empty folder**: no questions. Do 3a, then 3c–3f. The description stays empty and the body says it isn't described yet. The user describes the Project in a later session.

**Existing content**: do all of 3a–3f.

### 3a. Structure
`notes/` with `keys/` and `tickets/`, each with a `.gitkeep`. Other type folders appear with their first Note.

### 3b. Scout and interview (existing content only)

The goal is a starting picture that gives a later session the whole context: what the Project is, its Key things, what's decided, and what work is open.

1. **Scout** without changing anything. Read, roughly in this order: README files, `CLAUDE.md` / `AGENTS.md` / `CONTEXT.md`, a `docs/` folder, ADRs, TODO and CHANGELOG files, manifests (`package.json`, `pyproject.toml`, `*.csproj`, …), the folder tree (skip `node_modules`, build output, `.git`), and `git log --oneline -30` with the branch list if it's a git repo. Look at a few central source files or documents to see what the Project actually does. Skip binaries and large data. For a large Project, send an Explore agent and keep only its conclusions.
2. **Draft privately**: a description; 2–6 Key things; decisions you can see (with their reasons, if they are written down); gotchas and how-tos; open work and its state; and what you couldn't work out.
3. **Interview** the user with AskUserQuestion, one question at a time. Give your best guess from the files as the first option, so the user can confirm with one click. Ask about what the files don't tell: the Project's goal and who it's for, where it stands now, which Key things you have right, what work is open and in what order, constraints and choices that aren't written down, and what to leave out. Follow up when an answer opens something new. Stop after about 10 questions, or sooner if the user says that's enough.
4. **Show the plan in chat** in a few lines: the description, the Key things, the Tickets, and the Decisions/Learnings you'll save. Then write it without waiting, unless the user asked to review first.

### 3c. Project index
`notes/<name>.md` from `templates/project-index.md`, with the description from 3b (or empty) and the Key things list grouped as the rules show (or no list items yet).

### 3d. `CLAUDE.local.md`
Create it, or add the missing lines to an existing one without removing anything:
```markdown
# Project notes
This Project's Notes live in `notes/`. The Project index:
@notes/<name>.md
```
The rules come from the Workspace `CLAUDE.md`. If an older `CLAUDE.local.md` still imports `.claude/notes-rules.md` from the Project, remove that line and the file `.claude/notes-rules.md` (Recycle Bin, command in `tidy-notes`).

### 3e. Git
If the target is a git repo, add `CLAUDE.local.md` to `.git/info/exclude` if it's not there yet (this leaves the shared `.gitignore` alone). Don't exclude `notes/`: Notes are committed with the Project. Tell the user colleagues will see `notes/`.

### 3f. Notes from the interview (existing content only)
With the `save-note` procedure:
- one `key` Note per Key thing;
- a Decision for each choice found or confirmed with its reason, and a Learning for each gotcha. Only what the files say or the user said; name the file a fact came from;
- **Tickets for the open work, small**: about one session each, 3–8 steps (see Tickets in the rules). Split every larger piece of work into several Tickets. If the user named an order, write it in each Ticket's Log line ("after *…*").

### 3g. Report
In a few lines: what was created, which Notes and Tickets were saved, and that:
- a new session in this folder loads the index (the current session doesn't yet);
- the dashboard is `notes/<name>.md` in the Workspace Vault and it's listed on Home;
- for an empty Project: the next step is a session to describe it, add the important files, and grill the plan.
