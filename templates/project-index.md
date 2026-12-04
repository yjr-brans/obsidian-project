---
type: index
project: <name>
date: <today>
description: <one sentence, or empty>
---
<one or two sentences on what the Project is; in an empty Project: "Not described yet.">

## Key things
- [[<Key thing>]]

## Tickets
```base
filters:
  and:
    - type == "ticket"
    - project == "<name>"
formulas:
  state: 'if(status == "done", "🟢 done", if(status == "active", "🔵 active", if(status == "review", "🟠 review", if(status == "blocked", "🔴 blocked", "⚪ todo"))))'
properties:
  formula.state:
    displayName: Status
views:
  - type: table
    name: Open
    filters: status != "done"
    order:
      - remove
      - file.name
      - formula.state
    sort:
      - property: date
        direction: DESC
    columnSize:
      note.remove: 70
      file.name: 520
      formula.state: 130
  - type: table
    name: All
    order:
      - remove
      - file.name
      - formula.state
    sort:
      - property: date
        direction: DESC
    columnSize:
      note.remove: 70
      file.name: 520
      formula.state: 130
  - type: table
    name: Active
    filters: status == "active"
    order:
      - remove
      - file.name
      - formula.state
    sort:
      - property: date
        direction: DESC
    columnSize:
      note.remove: 70
      file.name: 520
      formula.state: 130
  - type: table
    name: Review
    filters: status == "review"
    order:
      - remove
      - file.name
      - formula.state
    sort:
      - property: date
        direction: DESC
    columnSize:
      note.remove: 70
      file.name: 520
      formula.state: 130
  - type: table
    name: Blocked
    filters: status == "blocked"
    order:
      - remove
      - file.name
      - formula.state
    sort:
      - property: date
        direction: DESC
    columnSize:
      note.remove: 70
      file.name: 520
      formula.state: 130
  - type: table
    name: Todo
    filters: status == "todo"
    order:
      - remove
      - file.name
      - formula.state
    sort:
      - property: date
        direction: DESC
    columnSize:
      note.remove: 70
      file.name: 520
      formula.state: 130
  - type: table
    name: Done
    filters: status == "done"
    order:
      - remove
      - file.name
      - formula.state
    sort:
      - property: date
        direction: DESC
    columnSize:
      note.remove: 70
      file.name: 520
      formula.state: 130
```
