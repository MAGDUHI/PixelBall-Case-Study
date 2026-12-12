# PixelBall — Software Architecture

## 1. Architecture Overview

PixelBall uses a modular **Handler / Service / Model** architecture to separate Telegram interaction, application logic, and database operations.

The architecture is designed to keep different responsibilities organized and make the codebase easier to maintain as game systems become more complex.

At a high level, the application consists of three main layers:

- **Handler Layer:** Handles communication with Telegram and user interactions.
- **Service Layer:** Contains application logic, game mechanics, and business rules.
- **Model Layer:** Manages data access and database operations.

PostgreSQL is used as the primary relational database.

## 2. High-Level Architecture

The following diagram illustrates the main logical layers and their relationships:

```mermaid
flowchart TD
    U[Telegram User] --> T[Telegram Bot API]
    T --> H[Handler Layer]
    H --> S[Service Layer]
    S --> M[Model Layer]
    M --> DB[(PostgreSQL)]

    DB --> M
    M --> S
    S --> H
    H --> T
    T --> U
```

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

It is responsible for implementing game mechanics and coordinating operations across different parts of the system.

Its responsibilities include:

- Executing game-related business rules.
- Coordinating operations involving multiple models.
- Processing game actions and state changes.
- Implementing transaction-related logic.
- Managing interactions between different game systems.

Keeping this logic separate from Telegram handlers helps prevent application rules from becoming tightly coupled to the user interface.

## 5. Model Layer

The Model layer is responsible for data access and database operations.

Its responsibilities include:

- Retrieving application data.
- Inserting and updating records.
- Deleting data when required.
- Providing database operations for the Service layer.

The application uses PostgreSQL to store persistent game data.

## 6. Request and Data Flow

A typical application operation follows this logical sequence:

1. A user performs an action through Telegram.
2. Telegram sends the corresponding update to the bot.
3. A Handler processes the incoming update.
4. The Handler invokes the relevant Service operation.
5. The Service applies the required business rules.
6. The Service uses the Model layer to access or modify database records.
7. The result returns through the application layers.
8. The Handler sends an appropriate response to Telegram.

Not every operation necessarily requires database access, but this sequence represents the general interaction model.

## 7. Architectural Benefits

This separation of responsibilities provides several benefits:

- **Maintainability:** Changes to one responsibility can be made with less impact on unrelated parts.
- **Separation of Concerns:** Telegram interaction, business logic, and data access have distinct responsibilities.
- **Reusability:** Application logic can be organized independently of individual Telegram handlers.
- **Scalability of Codebase:** New game systems can be integrated into the existing structure.
- **Debugging:** Problems can be investigated by identifying the layer responsible for the operation.

## 8. Technology

| Layer | Technology |
|---|---|
| User Interface | Telegram |
| Bot Framework | python-telegram-bot |
| Application Logic | Python |
| Data Access | Model Layer |
| Database | PostgreSQL |
| Operating System | Ubuntu Linux |

## 9. Design Considerations

PixelBall is a stateful multiplayer application in which different game systems interact with shared data.

For this reason, maintaining clear boundaries between user interaction, business rules, and database operations is important.

The Handler / Service / Model structure provides the foundation for organizing these interactions and evolving the application over time.
