# PixelBall — Software Architecture

## 1. Architecture Overview

PixelBall follows a modular **Handler / Service / Model** architecture, supported by a dedicated Database Layer and a custom State Machine and Routing system.

The application separates Telegram update handling, conversation management, business logic, data-related operations, and database infrastructure into distinct responsibilities.

The main architectural components are:

- **Handler Layer:** Processes Telegram updates and coordinates user interactions.
- **Routing System:** Directs incoming messages and callback queries to the appropriate handlers based on the user's current interaction context.
- **State Machine:** Manages user interaction states, active channels, and associated payloads.
- **Service Layer:** Implements application logic, game mechanics, and business rules.
- **Model Layer:** Organizes data-related operations around application entities.
- **Database Layer:** Provides database connectivity and reusable query execution utilities.
- **PostgreSQL:** Stores persistent application data, including application and interaction state.

## 2. High-Level Architecture

The following diagram illustrates the main application layers and their relationships.

```mermaid
flowchart TD
    U[Telegram User] --> T[Telegram Bot API]
    T --> R[Message and Callback Routers]

    R <--> SM[State Machine]
    R --> H[Feature Handlers]

    H --> S[Service Layer]
    S --> M[Model Layer]

    M --> D[Database Layer]
    D --> P[Connection Pool]
    D --> Q[queries.py]

    P --> DB[(PostgreSQL)]
    Q --> DB

    SM <--> DB
```

The routing and state management components handle the interaction flow, while the Handler / Service / Model architecture organizes the execution of application operations.

The related architecture and routing diagrams are maintained in the repository's [`assets/diagrams/`](../assets/diagrams/) directory.

## 3. Handler Layer

The Handler layer is responsible for processing Telegram updates and coordinating interactions with the application.

Its responsibilities include:

- Handling commands and user messages.
- Processing callback queries and interactive actions.
- Validating and collecting user input.
- Coordinating requests with the Service layer.
- Managing Telegram-specific interactions.
- Sending responses and updates back to users.

Feature handlers implement the interaction logic for individual game systems. They delegate application operations to the relevant services rather than directly owning the core business logic.

### Message and Callback Routing

PixelBall uses a custom routing mechanism to dispatch incoming Telegram updates.

Instead of relying on Telegram's built-in `ConversationHandler`, the application uses dedicated message and callback routers.

The routing system determines which handler should process an update using the user's current interaction context.

Its main responsibilities include:

- Dispatching ordinary messages based on the user's active channel and current state.
- Dispatching callback queries based on the channel identifier encoded in callback data and the user's current state for that channel.
- Resolving the appropriate handler through centralized handler registries.
- Validating callback structure and checking whether the corresponding channel-state combination is registered.
- Handling invalid or outdated interaction requests.

The application maintains separate routing paths for ordinary messages and callback queries.

## 4. State Machine

PixelBall implements a custom State Machine to manage multi-step user interactions across different game systems.

The State Machine maintains interaction information for each user, organized by channel.

Its main responsibilities include:

- Setting and retrieving user states.
- Managing interaction channels.
- Storing and updating state-associated payloads.
- Tracking the active channel used for ordinary message routing.
- Clearing individual channels or non-persistent interaction states.
- Loading previously stored interaction data during application initialization.

### State Persistence

The State Machine uses two PostgreSQL tables:

- **STATES:** Stores user interaction states and their associated payloads.
- **ACTIVE_CHANNELS:** Stores the active interaction channel for each user.

State payloads are stored as JSON data and parsed when loaded into the application.

The State Machine maintains an in-memory representation of interaction data and loads persisted information from PostgreSQL during initialization.

This allows supported interaction states to be restored after an application restart.

### Channel-Based State Management

A user can have interaction states associated with multiple channels.

However, ordinary text messages are routed according to the user's currently active channel.

Callback queries follow a separate routing mechanism: the channel is identified from the callback data, and the router checks the user's current state for that channel before resolving the appropriate handler.

Channel metadata also defines persistence-related behavior, allowing non-persistent channels to be cleared when required.

For further implementation details, see [State Machine and Routing](state-machine-and-routing.md).

## 5. Service Layer

The Service layer contains the application's core logic.

It implements game mechanics and coordinates operations across different parts of the system.

Its responsibilities include:

- Executing game-related business rules.
- Coordinating operations involving multiple models.
- Processing game actions and state changes.
- Implementing transaction-related logic.
- Managing interactions between different game systems.

Keeping this logic separate from Telegram handlers helps prevent application rules from becoming tightly coupled to the user interface.

## 6. Model Layer

The Model layer organizes data-related operations around application entities and game systems.

Models use the Database Layer to perform database operations.

This separation allows application-level data operations to remain distinct from the underlying connection management and query execution mechanisms.

## 7. Database Layer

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

## 8. Request and Data Flow

A typical database-backed interaction follows this sequence:

1. A user performs an action through Telegram.
2. Telegram sends the corresponding update to the bot.
3. The appropriate message or callback router receives the update.
4. The router determines the relevant interaction channel and state.
5. The routing system resolves the corresponding feature handler through the handler registries.
6. The Handler processes the interaction and invokes the relevant Service operation.
7. The Service applies the required business rules.
8. The Service uses the relevant Model.
9. The Model calls reusable functions from `database/queries.py`.
10. The Database Layer obtains the required connection through the connection pool and executes the database operation.
11. The result returns through the application layers.
12. The Handler sends an appropriate response to Telegram.

Not every interaction requires database access or a Service / Model operation. For example, some routing and state-management operations are handled directly by the interaction management components.

## 9. Architectural Benefits

This architecture provides several benefits:

- **Separation of Concerns:** Telegram interactions, routing, state management, business logic, data operations, and database infrastructure have distinct responsibilities.
- **Centralized Routing:** Message and callback dispatching follow a consistent, application-controlled mechanism.
- **Structured Interaction Management:** The custom State Machine supports multi-step interactions across different game systems.
- **Reusability:** Common database operations are implemented once and reused across Models.
- **Maintainability:** Database connection management, query utilities, and handler resolution are centralized.
- **Extensibility:** New game systems can use the existing architectural layers and interaction management mechanisms.

## 10. Technology Stack

| Component | Technology |
|---|---|
| User Interface | Telegram |
| Bot Framework | python-telegram-bot |
| Application Logic | Python |
| Application Architecture | Handler / Service / Model |
| Interaction Management | Custom State Machine and Routers |
| Data Access Organization | Models and Custom Database Layer |
| Database Access | Connection Pool and Query Utilities |
| Database | PostgreSQL |
| Operating System | Ubuntu Linux |

## 11. Design Considerations

PixelBall is a stateful multiplayer application in which different game systems interact with shared data and support multi-step user interactions.

The custom State Machine and routing mechanism provide centralized control over conversation states and update dispatching.

The Handler / Service / Model separation keeps Telegram-specific interaction logic distinct from application rules and data operations.

The dedicated Database Layer also avoids duplicating common connection and query execution logic throughout the codebase.

Together, these components provide a modular foundation for maintaining and extending the application's game systems.
