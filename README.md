# notes: project Notes for Claude Code

A Claude Code plugin that keeps a project's knowledge in its own `notes/` folder: decisions and why, how things work, research, and tickets for ongoing work. Claude writes the Notes as you work. You read them in Obsidian, where each project gets a dashboard.

## Install (once)

In Claude Code, type these two commands. Replace `<repo-url>` with this repo's git URL.

```
/plugin marketplace add <repo-url>
/plugin install notes@notes-workflow
```

Or from a terminal:

```
claude plugin marketplace add <repo-url>
claude plugin install notes@notes-workflow
```

## Set up a project

1. Open the project folder in Claude Code. It can be an existing project with code and git.
2. Type `/notes:new-project`. Claude asks for a one-line description and the project's most important things, then creates:
   - `notes/`: the Notes and the project index (dashboard). These are committed with the project, so colleagues see them.
   - `.claude/notes-rules.md` and `CLAUDE.local.md`: the rules Claude follows. These stay on your machine and aren't committed.
3. Start a new session in that folder. From then on, Claude saves Notes on its own.

If you cloned a project a colleague already set up, run `/notes:new-project` once too. It only adds the rules and keeps the existing Notes.

## Use it

- **In Claude**: just work. Say "wrap up" at the end of a session, or "tidy notes" to clean up old Notes.
- **In Obsidian** (1.9 or newer): open the project folder as a Vault and open `notes/<project>.md`. In any Note you can tick `remove` (`revoke` on a decision) or write an instruction in the `claude` field. The next Claude session handles it.

## Update

When this repo changes:

```
/plugin marketplace update notes-workflow
/plugin update notes@notes-workflow
```

Then run `/notes:new-project` in a project to refresh its rules.
