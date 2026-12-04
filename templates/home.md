---
type: home
---
## Projects
```base
filters:
  and:
    - type == "index"
views:
  - type: table
    name: Projects
    order:
      - file.name
      - description
    sort:
      - property: file.name
        direction: ASC
    columnSize:
      file.name: 260
      note.description: 520
```

## Recent
```base
filters:
  and:
    - file.inFolder("projects")
    - file.ext == "md"
    - type != "index"
views:
  - type: table
    name: Recent
    limit: 15
    order:
      - file.name
      - project
      - type
      - file.mtime
    sort:
      - property: file.mtime
        direction: DESC
    columnSize:
      file.name: 420
      note.project: 140
      note.type: 100
      file.mtime: 170
```

## Todo
- [ ] 
