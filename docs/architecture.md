# PixelBall — Software Architecture

## 1. Architecture Overview

PixelBall follows a modular **Handler / Service / Model** architecture, supported by a dedicated Database Layer.

The application separates Telegram interactions, business logic, application data models, and low-level database operations into distinct responsibilities.

The main architectural components are:

- **Handler Layer:** Processes Telegram updates and user interactions.
- **Service Layer:** Implements application logic, game mechanics, and business rules.
- **Model Layer:** Organizes data-related operations around application entities.
- **Database Layer:** Provides database connectivity and reusable query execution utilities.
- **PostgreSQL:** Stores persistent application data.

## 2. High-Level Architecture

```mermaid
flowchart TD
    U[Telegram User] --> T[Telegram Bot API]
    T --> H[Handler Layer]
    H --> S[Service Layer]
    S --> M[Model Layer]

    M --> D[Database Layer]
    D --> P[Connection Pool]
    D --> Q[queries.py]
    P --> DB[(PostgreSQL)]
    Q --> DB
```

The Database Layer is responsible for providing the infrastructure used by Models to interact with PostgreSQL.

## 3. Handler Layer

The Handler layer is responsible for receiving and processing incoming Telegram updates.

Its responsibilities include:

- Handling commands and user messages.
- Processing callback queries and interactive actions.
- Managing Telegram-specific interactions.
- Collecting and validating user input.
- Coordinating requests with the Service layer.
- Sending responses and updates back to users.

Handlers act as the entry point between the Telegram interface and the application's internal logic.

## 4. Service Layer

The Service layer contains the application's core logic.

It implements game mechanics and coordinates operations across different parts of the system.

Its responsibilities include:

- Executing game-related business rules.
- Coordinating operations involving multiple models.
- Processing game actions and state changes.
- Implementing transaction-related logic.
- Managing interactions between different game systems.

Keeping this logic separate from Telegram handlers helps prevent application rules from becoming tightly coupled to the user interface.

## 5. Model Layer

The Model layer organizes data-related operations around application entities and game systems.

Models use the Database Layer to perform database operations.

This separation allows application-level data operations to remain distinct from the underlying connection management and query execution mechanisms.

## 6. Database Layer

PixelBall includes a dedicated Database Layer implemented in the project's `database/` directory.

This layer provides reusable database utilities and manages communication with PostgreSQL.

Its main components include:

### Connection Pool Management

Responsible for managing database connections and providing connections to application operations.

Connection pooling helps reuse database connections instead of repeatedly establishing new connections.

### Query Utilities (`queries.py`)

Contains reusable Python functions for common database operations, including:

- Fetching records.
- Inserting records.
- Updating records.
- Deleting records.
- Executing database queries.

Models use these functions to perform data-access operations without having to independently implement the underlying query execution logic.

This creates a lightweight, project-specific database access abstraction.

## 7. Request and Data Flow

A typical database-backed application operation follows this sequence:

1. A user performs an action through Telegram.
2. Telegram sends the corresponding update to the bot.
3. A Handler processes the incoming update.
4. The Handler invokes the relevant Service operation.
5. The Service applies the required business rules.
6. The Service uses the relevant Model.
7. The Model calls reusable functions from `database/queries.py`.
8. The Database Layer obtains the required connection through the connection pool and executes the database operation.
9. The result returns through the application layers.
10. The Handler sends an appropriate response to Telegram.

Not every application operation requires database access.

## 8. Architectural Benefits

This architecture provides several benefits:

- **Separation of Concerns:** Telegram interactions, business logic, data operations, and database infrastructure have distinct responsibilities.
- **Reusability:** Common database operations are implemented once and reused across Models.
- **Maintainability:** Database connection management and query utilities are centralized.
- **Consistency:** Models use a shared approach for accessing PostgreSQL.
- **Extensibility:** New game systems can use the existing architectural layers.

## 9. Technology Stack

| Component | Technology |
|---|---|
| User Interface | Telegram |
| Bot Framework | python-telegram-bot |
| Application Logic | Python |
| Data Access Organization | Handler / Model / Service |
| Database Access | Custom Database Layer |
| Database | PostgreSQL |
| Operating System | Ubuntu Linux |

## 10. Design Considerations

PixelBall is a stateful multiplayer application in which different game systems interact with shared data.

The separation between application logic, Models, and database infrastructure provides a structured approach to managing these interactions.

The custom Database Layer also avoids duplicating common connection and query execution logic throughout the codebase.
