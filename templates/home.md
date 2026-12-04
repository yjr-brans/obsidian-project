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
| Project | Date | Note |
|---|---|---|

## Todo
- [ ] 
