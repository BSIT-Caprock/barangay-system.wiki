## Before

```mermaid
flowchart
    code -- 1 --> commit
    commit -- 2 --> code
```

## Now

```mermaid
flowchart
    code -- 1 --> code
    code  -- 2 --> commit
    commit -- 3 --> commit
```
