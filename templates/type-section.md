Section for a Note type on the Project index, added after `## Tickets` with the type's first Note. The heading is the type's plural in the Notes language.

For Decisions, Learnings and Research the table is a shared file in the Workspace's `bases/` folder, so the section is two lines:

```markdown
## Learnings
![[Learnings.base]]
```

The shared file filters on the folder of the Note that embeds it, so the same file serves every Project.

For any other type, make a shared file for it the same way: copy `bases/Learnings.base` to `bases/<Plural>.base` in the Workspace, change the `type ==` line and the view name, and embed it. The checkbox column comes first; the date is used for sorting but not shown.
