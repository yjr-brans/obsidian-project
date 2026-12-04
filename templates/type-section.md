Section for a Note type on the Project index, added after `## Tickets` with the type's first Note. The heading is the type's plural in the Notes language. The checkbox column comes first; the date is used for sorting but not shown.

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
      - remove
      - file.name
    sort:
      - property: date
        direction: DESC
    columnSize:
      note.remove: 70
      file.name: 520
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
      - revoke
      - file.name
    sort:
      - property: date
        direction: DESC
    columnSize:
      note.revoke: 70
      file.name: 520
```
````
