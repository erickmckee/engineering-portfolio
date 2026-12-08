# Architecture diagrams

Conceptual, sanitized diagrams. They illustrate design ideas, not production topology, hosts, endpoints or configuration.

## KlearForge: guarded change transaction

```mermaid
sequenceDiagram
    participant U as User
    participant P as Planner (read-only)
    participant B as Builder
    participant G as Write guard
    participant V as Verifier
    U->>P: Outcome
    P-->>U: Plan
    U->>B: Approve plan
    B->>G: Proposed file operations
    G->>G: Back up touched files, block unsafe paths
    G->>V: Apply
    alt Checks pass
        V-->>U: Snapshot and ship-readiness evidence
    else Checks fail
        V->>B: Diagnostics (bounded repair attempts)
        V-->>U: Rollback if unresolved
    end
```

## Distributed execution: claim once, record, recover

```mermaid
flowchart TB
    R[Authorized request] --> C{Already claimed?}
    C -->|Yes| X[Refuse: no replay]
    C -->|No| D[Record claim] --> W[Execution worker]
    W --> E[Receipt and evidence]
    E --> O{Outcome verified?}
    O -->|Yes| S[Closed]
    O -->|No| RC[Recovery path] --> W
```

## Machine-paid service flow

```mermaid
sequenceDiagram
    participant A as Agent client
    participant S as Service
    participant F as Payment facilitator
    A->>S: Discover capabilities (free)
    A->>S: Request without payment
    S-->>A: Payment quote
    A->>S: Request with signed payment
    S->>S: Validate input
    S->>F: Verify and settle
    F-->>S: Settlement result
    S-->>A: Result and settlement proof
```

## Evidence-led automation

```mermaid
flowchart LR
    A[Discover opportunity] --> B[Assess evidence]
    B --> C{Evidence and integrations sufficient?}
    C -->|No| H[Restrict action]
    C -->|Yes| D[Decide] --> E[Execute] --> F[Verify real outcome]
    F --> G[Record receipt]
```
