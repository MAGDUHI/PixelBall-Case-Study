# Background Jobs and Persistent Scheduling

## Overview

PixelBall includes a background job system for managing time-dependent game operations.

Many gameplay activities do not complete immediately. Operations such as player training, facility upgrades, and other timed actions require the application to execute specific tasks after a defined period.

To support these operations, PixelBall uses the job scheduling capabilities of `python-telegram-bot` together with a database-backed callback persistence mechanism.

This design allows scheduled operations to survive application restarts.

## Background Job Scheduling

PixelBall uses the PTB JobQueue to schedule delayed tasks within the running application.

Jobs can be scheduled to execute after a specified delay or at a defined time, depending on the operation.

Examples of time-dependent operations include:

- Player training completion.
- Facility upgrade completion.
- Temporary game events and expiration handling.
- Other scheduled gameplay actions.

The job scheduler handles execution timing, while the database maintains the information required to recover scheduled operations.

## Persistent Callback Storage

Scheduled operations are represented by persistent callback records stored in PostgreSQL.

The `Callbacks` table maintains information associated with scheduled tasks, including:

| Field | Purpose |
|---|---|
| `Type` | Identifies the callback or operation type. |
| `Club` | Associates the operation with a club when applicable. |
| `Endtime` | Stores the scheduled completion time. |
| `Data` | Stores additional information required to execute the operation. |

This separation allows the application to reconstruct scheduled tasks without relying exclusively on the in-memory state of the running process.

## Job Recovery After Restart

One of the important characteristics of PixelBall's scheduling system is its recovery mechanism.

When the application starts, it retrieves persisted callback records from PostgreSQL and restores the corresponding jobs.

The recovery process uses each callback's stored `Endtime` to determine how much time remains before execution.

- **Future callbacks:** Restored with their remaining execution time.
- **Expired callbacks:** Detected during recovery and handled through the corresponding callback execution flow.

The system therefore does not simply restart every scheduled operation with a fresh delay. It uses the original persisted schedule to determine the correct execution timing.

This makes scheduled game operations resilient to application shutdowns and restarts.

## Callback Execution and Lifecycle

A typical time-dependent operation follows this lifecycle:

1. A user initiates an operation through the Telegram bot.
2. The application processes the request and determines its completion time.
3. A persistent callback record is stored in PostgreSQL.
4. A corresponding job is scheduled through PTB JobQueue.
5. When the scheduled time arrives, the callback handler processes the operation.
6. The operation's state is updated and its persistent callback record is removed or otherwise finalized as appropriate.

The database record acts as the persistent reference for the scheduled operation, while the job queue provides the runtime execution mechanism.

## Transactional Consistency

Database consistency is particularly important when scheduling operations that involve changes to game state or user balances.

For operations that combine state changes with callback creation, database transactions can ensure that related database updates are committed together.

For example, in the treasure activation workflow, the relevant game-state changes and callback record are written within a database transaction before the in-memory job is scheduled.

This reduces the risk of leaving partially applied database changes when an operation fails.

## Operational Reliability

The combination of persistent callback records and runtime job scheduling provides several operational benefits:

- Scheduled operations can be recovered after application restarts.
- Remaining execution time is preserved using stored timestamps.
- Expired callbacks can be identified during startup recovery.
- Scheduling information is maintained independently of process memory.
- Time-dependent gameplay operations do not depend solely on a continuously running in-memory timer.

## Summary

PixelBall implements a database-backed background job mechanism using PostgreSQL and the PTB JobQueue.

Scheduled operations are persisted through callback records and reconstructed during application startup. By separating persistent scheduling information from in-memory job execution, the system supports reliable handling of time-dependent gameplay operations across application restarts.
