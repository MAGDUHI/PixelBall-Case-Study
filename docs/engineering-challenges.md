# PixelBall — Engineering Challenges & Solutions

## 1. Overview

Developing and operating PixelBall involved engineering challenges beyond implementing individual game features.

As a multiplayer application, different users and game systems interact with shared data and resources. This introduces challenges related to concurrency, data consistency, scheduling, and system reliability.

This document highlights selected engineering challenges encountered during the development and operation of PixelBall.

## 2. Dynamic Tournament Scheduling (DTS)

### Challenge

Tournament scheduling was one of the most complex engineering problems encountered during PixelBall's development.

Tournament rounds can involve substantial processing workloads, including multiple match simulations, database operations, statistics updates, and image generation.

Since tournament rounds were not intended to execute simultaneously, time became a shared and limited resource that had to be distributed among tournaments.

The initial fixed-slot scheduling approach provided a basic allocation mechanism, but increasing tournament activity required a more dynamic and balanced solution.

### Solution

The initial approach evolved into **DTS (Dynamic Tournament Scheduling)**.

DTS divides the day into 480 three-minute intervals and progressively increases scheduling capacity.

Its allocation strategy prioritizes using every available time slot once before assigning any slot for a second time. The same principle applies to subsequent capacity levels.

Additional constraints include:

- A maximum of four scheduled slots per tournament per day.
- A minimum three-minute interval between matches involving the same club.
- Conflict validation when creating or modifying tournaments and when clubs join.
- Releasing allocated capacity when tournaments are completed or cancelled.
- Database-level coordination using PostgreSQL advisory locks for critical scheduling operations.

DTS is designed to distribute tournament processing workloads across the day while progressively increasing total scheduling capacity.

**Detailed documentation:** [Dynamic Tournament Scheduling (DTS)](tournament-scheduling-dts.md)

## 3. Concurrent Database Operations

### Challenge

Multiple users and application operations may access or modify shared database records concurrently.

This is particularly important in systems where simultaneous operations can affect shared resources or application state.

Without appropriate coordination, concurrent operations may lead to conflicting updates or inconsistent results.

### Engineering Approach

PixelBall uses PostgreSQL as its primary database and a dedicated Database Layer to centralize connection management and query execution.

For operations that require coordination, database-level concurrency control is used where appropriate.

The goal is to ensure that concurrent operations do not interfere with critical application state.

## 4. Financial Operations and Transfer Consistency

### Challenge

The transfer market involves multiple entities and financial operations.

A player transfer may require coordinating changes to player ownership, club information, and financial balances.

If related operations are not handled consistently, the application may end up with incorrect ownership or financial data.

### Engineering Approach

Transfer operations are organized around explicit business rules and a centralized service layer.

The system must carefully coordinate related database changes and apply appropriate transaction handling to preserve data consistency.

Financial calculations and transfer rules are handled as part of the application's business logic rather than being scattered across individual Telegram handlers.

## 5. Match Simulation and Result Processing

### Challenge

Match simulation is a core component of PixelBall.

A tournament round may involve processing multiple matches and updating related game information, statistics, and visual reports.

Reliable result processing is important because match outcomes affect other interconnected game systems.

### Engineering Approach

Match simulation and related processing are implemented as part of the application's backend logic.

The modular architecture separates Telegram interaction from the underlying game operations, allowing match-related logic to be maintained independently of individual handlers.

## 6. Database Connection Management

### Challenge

A continuously running multiplayer bot performs database operations throughout its execution.

Repeatedly establishing new database connections for individual operations can introduce unnecessary overhead and inefficient resource usage.

### Engineering Approach

PixelBall uses a dedicated connection pool management component within its Database Layer.

The application reuses managed database connections and centralizes connection handling.

Reusable query utilities in `queries.py` also reduce duplicated database access code across Models.

## 7. Production Deployment and Maintenance

### Challenge

Operating a continuously available Telegram game requires more than developing application features.

The application must run reliably on a Linux server, maintain database connectivity, and remain manageable during updates and troubleshooting.

### Engineering Approach

PixelBall is deployed and operated on an Ubuntu Linux server.

Development and maintenance responsibilities include:

- Server configuration and administration.
- Application deployment and service management.
- Database operation and maintenance.
- Debugging production issues.
- Performance monitoring and optimization.
- Continuous feature development and bug fixing.

## 8. Lessons Learned

Developing PixelBall provided practical experience in several areas of software engineering:

- Designing modular backend architectures.
- Building scheduling algorithms around shared and limited resources.
- Managing concurrent operations in relational databases.
- Coordinating shared resources in multiplayer systems.
- Maintaining consistency across financial operations.
- Building reusable database access abstractions.
- Operating and maintaining a production application on Linux.

The evolution of DTS is a particularly important example of how real operational requirements can drive the design and improvement of backend systems.
