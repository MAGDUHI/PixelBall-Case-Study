# Infrastructure and Deployment

## Overview

PixelBall is deployed and operated on a Linux-based VPS environment. Its production infrastructure is built around Ubuntu Server, Python, PostgreSQL, and a systemd-managed application service.

The deployment is designed to keep the Telegram bot and its database operational as persistent services rather than relying on manual application execution.

## Technology Stack

| Component | Technology |
|---|---|
| Operating System | Ubuntu Server 24.04 LTS |
| Programming Language | Python 3.12 |
| Telegram Bot Framework | python-telegram-bot (PTB) |
| Database | PostgreSQL 16 |
| Process Management | systemd |
| Database Connection Management | Connection Pooling |
| Backup Automation | Custom Linux Shell Script |

## Application Runtime

PixelBall is implemented in Python and uses the `python-telegram-bot` framework to communicate with the Telegram Bot API.

PTB handles Telegram updates and provides the application with the mechanisms required to process user interactions, commands, callbacks, and other bot events.

The application runs as a persistent Python service on the production server.

## Server Environment

The production application runs on Ubuntu Server 24.04 LTS.

The Linux environment provides the runtime and system-level services required by the application, including:

- Python runtime and virtual environment.
- PostgreSQL database service.
- Application process management.
- System-level service configuration and logging.

## Process Management with systemd

PixelBall is managed through a dedicated systemd service named `pixelball.service`.

Using systemd allows the application to run independently of an interactive terminal session and provides a standard mechanism for managing its lifecycle.

The service can be controlled through standard systemd operations, including:

- Starting and stopping the application.
- Restarting the service when necessary.
- Inspecting service status.
- Reviewing application service logs.

This setup makes production operation and routine maintenance more manageable.

## Database Infrastructure

PixelBall uses PostgreSQL 16 as its primary relational database.

The application communicates with PostgreSQL through a dedicated database access layer and connection pooling mechanism.

Database connection management is separated from the application logic, allowing database access to be organized and reused across different parts of the codebase.

Further details about the database architecture and access layer are covered in:

[Database Architecture](database.md)

## Database Backup and Retention

PixelBall uses an automated database backup mechanism implemented through a custom Linux shell script.

The script runs every 12 hours and creates a new backup of the PostgreSQL database. Backups are stored on the server to provide recovery points in case of data loss or database-related incidents.

To control storage usage, the backup process retains only the five most recent backups and automatically removes older ones.

This retention policy provides:

- Automated backups twice per day.
- Five retained recovery points.
- Coverage of approximately the most recent 60 hours (2.5 days).
- Automatic cleanup of outdated backup files.

The backup process is managed independently through a scheduled Linux script, reducing the need for manual backup operations.

This mechanism provides a rolling backup history for the production database and supports basic operational recovery.

## Application Architecture and Runtime Flow

At runtime, Telegram interactions are received through the PTB framework and processed by the application's handler layer.

Handlers delegate application operations to services, which interact with models and the database access layer when persistent data is required.

The application relies on PostgreSQL to maintain persistent game state, including clubs, players, matches, tournaments, transfers, and economic data.

## Deployment and Maintenance

The production environment is hosted on a Linux VPS and maintained through direct server administration.

Operational responsibilities include:

- Managing the Ubuntu server environment.
- Maintaining the Python runtime and application dependencies.
- Operating the PostgreSQL database.
- Managing the application through systemd.
- Monitoring service status and investigating operational issues.
- Performing application maintenance and production updates.
- Maintaining automated database backups and retention.

## Operational Responsibility

The infrastructure and deployment environment are part of the project's independently managed production setup.

The development and operation of PixelBall involve both application-level engineering and practical Linux server administration, including runtime management, database operation, deployment, backup management, and ongoing maintenance.

## Summary

PixelBall runs on a production stack consisting of Ubuntu Server 24.04, Python 3.12, python-telegram-bot, PostgreSQL 16, and systemd.

A custom backup script creates database backups every 12 hours and maintains a rolling history of the five most recent backups.

Together, these components provide the foundation for operating and maintaining a persistent, database-backed multiplayer Telegram application.
