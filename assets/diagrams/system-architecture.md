# System Architecture

This diagram illustrates the high-level architecture of PixelBall, from incoming Telegram interactions to persistent database operations.

```mermaid
flowchart TD
    U["Telegram Users"] --> T["Telegram Bot API"]
    T --> H["Handlers"]

    subgraph APP["PixelBall Application"]
        H --> S["Services"]
        S --> M["Models"]
        M --> Q["Database Query Utilities"]
        S -.-> Q
    end

    Q --> CP["Database Connection Pool"]
    CP --> DB[("PostgreSQL 16")]

    subgraph DATA["Persistent Data"]
        DB --> C["Clubs & Users"]
        DB --> P["Players"]
        DB --> MT["Matches"]
        DB --> TR["Tournaments"]
        DB --> E["Economy & Transfers"]
    end
```

## Architectural Responsibilities

| Layer | Responsibility |
|---|---|
| Handlers | Process Telegram updates and user interactions. |
| Services | Implement application logic and game rules. |
| Models | Organize entity-related data operations. |
| Database Query Utilities | Provide reusable database query operations. |
| Connection Pool | Manage database connections. |
| PostgreSQL | Persist application and game data. |

The architecture separates Telegram interaction handling, application logic, entity-related operations, and database access.
