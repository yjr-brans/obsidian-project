# notes: project Notes for Claude Code

Version 0.1.3

A Claude Code plugin that keeps each project's knowledge in its own `notes/` folder: decisions and why, how things work, research, and small tickets for ongoing work. Claude writes the Notes as you work. You read them in Obsidian: all your projects sit in one folder (the **Workspace**), which you open as one Vault. `Home.md` links to every project's dashboard.

```
Workspace/            ← open this folder as the Vault in Obsidian
├── Home.md           ← every project's dashboard
└── projects/
    ├── project-a/    ← each project usually its own git repo, with notes/ inside
    └── project-b/
```

A session in a project folder works on that project. A session in the Workspace folder can look across projects, for example to compare two related ones.

## Install (once)

In Claude Code, type these two commands:

```
/plugin marketplace add yjr-brans/obsidian-project
/plugin install notes@notes-workflow
```

## One command: `/obsidian-project`

(also available as `/notes:obsidian-project`)

1. **Make a Workspace**: create an empty folder, open it in Claude Code, and run `/obsidian-project`. You choose English or Dutch Notes. This creates `CLAUDE.md` with the rules, `Home.md` and `projects/`.
2. **New project**: create an empty folder in `projects/`, open it in Claude Code, and run `/obsidian-project`. It creates the structure without asking anything. Then use a session to describe the project, add your important files, and grill the plan.
3. **Existing project**: move the folder into `projects/` first, then run `/obsidian-project` in it. Claude scouts the content (README, docs, code, git history), asks you questions about what the files don't say, and writes a starting dashboard: description, Key things, decisions, and small Tickets for the open work.

Run it again at any time to refresh the rules and the dashboard tables. If you cloned a project a colleague already set up, run it once too: it keeps the existing Notes.

## Use it

- **In Claude**: just work. Say "wrap up" at the end of a session, or "tidy notes" to clean up.
- **In Obsidian** (1.9 or newer): open `Home.md` for every project's dashboard and the Notes changed last, then a project's dashboard. In any Note you can tick `remove` (`revoke` on a decision) or write an instruction in the `claude` field; in a ticket, tick `compact-log` to shorten a long log. The next Claude session handles it.

## Update

```
/plugin marketplace update notes-workflow
/plugin update notes@notes-workflow
```

Then run `/obsidian-project` in the Workspace folder to refresh the rules and every project's tables.

---

## Nederlands

Een Claude Code-plugin die de kennis van elk project bewaart als Notes in de map `notes/` van dat project: beslissingen en waarom, inzichten, onderzoek en kleine tickets. Al je projecten staan in één map (de **Workspace**) die je in Obsidian als één Vault opent. `Home.md` linkt naar het dashboard van elk project.

- **Installeren**: zie de twee commando's hierboven.
- **Workspace maken**: open een lege map in Claude Code en typ `/obsidian-project`. Kies daar Nederlands: Claude schrijft de Notes en dashboards dan in het Nederlands.
- **Nieuw project**: maak een lege map in `projects/`, open die in Claude Code en typ `/obsidian-project`. Er worden geen vragen gesteld; beschrijf het project daarna in een eigen sessie.
- **Bestaand project**: verplaats de map eerst naar `projects/` en typ daar `/obsidian-project`. Claude leest de inhoud, stelt vragen en maakt een startdashboard.
- **Gebruik**: zeg "wrap up" aan het eind van een sessie, of "tidy notes" om op te ruimen. In Obsidian kun je bij elke Note `remove` aanvinken of een opdracht in het veld `claude` zetten, en bij een ticket `compact-log` aanvinken om een lang logboek in te korten.
