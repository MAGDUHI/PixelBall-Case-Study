# PixelBall — Database Design & Data Management

## 1. Overview

PixelBall uses PostgreSQL as its primary relational database.

The database stores persistent application data required to operate the multiplayer football management game.

Multiple game systems rely on shared data, including clubs, players, matches, tournaments, transfers, and the in-game economy.

Database consistency and reliable data operations are essential to the application.

## 2. Database Architecture

PixelBall uses a custom Database Layer located in the project's root-level `database/` directory.

This layer centralizes database connection management and provides reusable query execution functions.

The database access architecture consists of two main responsibilities:

- **Connection Management:** Manages database connections and connection pooling.
- **Query Execution:** Provides reusable Python functions for interacting with database records.

The Model layer uses these utilities to perform data-access operations.

## 3. Connection Pool Management

The Database Layer manages PostgreSQL connections through a connection pool.

Connection pooling allows the application to reuse available database connections rather than creating a new connection for every operation.

The pool provides a centralized mechanism for managing database connectivity across application operations.

This approach helps reduce connection overhead and provides more controlled access to the database.

## 4. Query Utilities

The `queries.py` module contains reusable Python functions for common database operations.

These functions provide a shared interface for executing database queries.

The supported operation categories include:

- **SELECT:** Fetching records from the database.
- **INSERT:** Adding new records.
- **UPDATE:** Modifying existing records.
- **DELETE:** Removing records.

Instead of independently implementing common query execution logic in every Model, Models can reuse the functions provided by `queries.py`.

This creates a lightweight custom database access abstraction tailored to PixelBall's requirements.

Although this abstraction shares some goals with an ORM, it should not be considered a full Object-Relational Mapping framework unless it also provides object-relational mapping functionality.

## 5. Model and Database Interaction

The Model layer acts as the application-level interface to database operations.

Models use the reusable functions provided by `database/queries.py` to retrieve and modify persistent data.

This creates a clear separation between:

- Application-level data operations in Models.
- Query execution utilities in `queries.py`.
- Connection management in the Database Layer.
- Persistent storage in PostgreSQL.

## 6. Main Data Domains

The database supports the main functional areas of PixelBall.

These include:

- **Users and Clubs:** User accounts and club-related information.
- **Players:** Player records, attributes, and club associations.
- **Matches:** Match-related data and results.
- **Tournaments:** Competition information and scheduling data.
- **Transfers:** Player transfer requests and transaction records.
- **Economy:** Virtual currency, purchases, and financial operations.
- **Game Items:** Shop-related content and item information.

These categories describe the main functional areas of the application and are not intended to represent the exact database table names.

## 7. Data Consistency and Transactions

Some game operations involve multiple related data changes.

Examples include:

- Processing player transfers.
- Updating financial balances.
- Completing purchases.
- Updating match and tournament state.

Such operations require careful handling to avoid inconsistent application data.

Database transactions provide a mechanism for grouping related changes into a single atomic operation where appropriate.

## 8. Concurrent Operations

As a multiplayer application, PixelBall may receive operations from multiple users and game processes at the same time.

Concurrent access becomes particularly important in shared systems such as tournaments, transfers, and economic operations.

Database-level coordination and appropriate transaction handling help protect shared data from conflicting updates.

## 9. Reliability and Maintenance

Database reliability is important for maintaining persistent game state.

Database-related engineering responsibilities include:

- Managing database connections.
- Reusing common query execution utilities.
- Handling database errors.
- Applying schema changes and migrations.
- Monitoring database behavior.
- Maintaining backups and recovery capabilities.

## 10. Technology

| Component | Technology |
|---|---|
| Database Management System | PostgreSQL |
| Data Model | Relational |
| Application Language | Python |
| Connection Management | Connection Pool |
| Query Utilities | Custom Python Functions |
| Data Access Organization | Model Layer |
| Operating System | Ubuntu Linux |

## 11. Design Considerations

PixelBall's database supports multiple interconnected game systems.

The custom Database Layer centralizes connection management and common query operations, while the Model layer provides application-level data access.

This organization reduces duplicated database code and provides a consistent foundation for maintaining and extending the application's data operations.
