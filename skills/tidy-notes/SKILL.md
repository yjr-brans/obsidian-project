---
name: tidy-notes
description: Go over a Project's Notes and remove, merge or update the ones that are no longer useful (outdated, duplicated, superseded). Use when the user says "tidy notes", "clean up the notes", or "what can go".
user-invocable: false
---

# Tidy a Project's Notes

You decide and act; the user reads the report.

1. **Read the Project index** and list every Note under the Project's `notes/`.
2. **Handle the user's requests** first (`remove` / `revoke` ticked, a filled `claude` field), as Requests from Obsidian in `notes-rules.md` says.
3. **Look for Notes that have lost their use**:
   - **Superseded**: a Decision that a later Decision overturned, a Learning that turned out wrong, Research whose question is settled by a Decision.
   - **Duplicated**: two Notes saying the same thing. Merge into the better one, remove the other.
   - **Outdated**: facts on a Key thing that no longer hold; **update** the Note, don't remove it.
   - **Ticket-only Notes**: a separate Decision, Learning or Research Note that only matters for one Ticket. Move its content into that Ticket's section and remove the Note.
   - **Done Tickets with Project-wide knowledge** in their sections: give that its own Note and turn the Ticket's item into a link. Never remove a done Ticket itself.
   - **Tickets that are too big** (more than about 8 steps, or open for many sessions): split the remaining work into new small Tickets.
   - **Key things** nothing links to any more, and that are no longer on the index list.
   - **Too broad**: a Research Note covering several questions; split it into one Note per question.
   - Empty or near-empty Notes.
4. **Keep**: Decisions that still stand, even old ones; they are the record of why. Done Tickets. When in doubt, leave it.
5. **Fix links**: Grep the Vault for `[[<title>]]` before removing or splitting a Note, and update the Notes that link to it.
6. **Remove** a Note by moving it to the Recycle Bin, not a permanent delete, so the user can get it back:
   ```powershell
   Add-Type -AssemblyName Microsoft.VisualBasic; [Microsoft.VisualBasic.FileIO.FileSystem]::DeleteFile('<full path>', 'OnlyErrorDialogs', 'SendToRecycleBin')
   ```
7. **Report** in two or three lines: what was removed, merged, split or updated, grouped by reason, and anything you were unsure about and left.
