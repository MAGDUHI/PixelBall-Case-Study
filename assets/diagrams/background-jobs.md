# Background Jobs and Recovery

PixelBall uses PTB JobQueue for runtime scheduling and PostgreSQL for persistent callback information.

The following diagram illustrates the lifecycle of a time-dependent operation.

```mermaid
flowchart TD
    A["User Initiates Timed Operation"] --> B["Process Operation Request"]
    B --> C["Calculate Completion Time"]
    C --> D["Persist Callback in PostgreSQL"]
    D --> E["Schedule Job in PTB JobQueue"]

    E --> F{"Execution Time Reached?"}
    F -->|"No"| E
    F -->|"Yes"| G["Execute Callback Handler"]

    G --> H["Update Game State"]
    H --> I["Finalize Callback Record"]

    subgraph RECOVERY["Application Restart Recovery"]
        R["Application Starts"] --> S["Retrieve Persisted Callbacks"]
        S --> T["Read Stored End Times"]
        T --> V{"Callback Expired?"}
        V -->|"No"| W["Calculate Remaining Time"]
        W --> X["Restore Job in JobQueue"]
        V -->|"Yes"| Y["Handle Expired Callback"]
    end
```

## Recovery Strategy

Callback information is stored independently of the in-memory job queue.

During application startup:

1. Persisted callback records are retrieved from PostgreSQL.
2. Their scheduled completion timestamps are inspected.
3. Remaining execution times are calculated.
4. Future jobs are restored to the runtime scheduler.
5. Expired callbacks are handled through the recovery flow.

This mechanism allows time-dependent gameplay operations to survive application restarts without automatically restarting their original countdown periods.
