# Security and Reliability

## Overview

PixelBall is a continuously operated multiplayer Telegram application that manages persistent user data, competitive activities, and in-game financial operations.

Maintaining reliable application behavior requires attention to database consistency, scheduled task recovery, server operations, and data protection.

This document describes the reliability mechanisms currently used in PixelBall, along with areas identified for future improvement.

## Database Reliability

PostgreSQL 16 is used as the primary persistent data store.

The application uses a dedicated database access layer and connection pooling to organize database interactions.

For operations involving related database changes, transactions are used where required to maintain consistency.

This is particularly important for operations involving multiple records or changes to persistent game state.

## Persistent Background Job Recovery

PixelBall uses PostgreSQL to persist scheduled callback information.

This allows the application to reconstruct scheduled operations after a shutdown or restart instead of depending entirely on in-memory timers.

During application startup, persisted callbacks are retrieved and their remaining execution times are calculated using their stored timestamps.

Further details are documented in:

[Background Jobs and Persistent Scheduling](background-jobs.md)

## Tournament Scheduling Protection

The tournament scheduling system includes validation mechanisms for detecting conflicts between tournament schedules and club participation schedules.

It also includes PostgreSQL advisory lock mechanisms for coordinating scheduling operations and reducing the risk of conflicting concurrent changes.

The scheduling policy and its implementation are documented separately:

[Tournament Scheduling — DTS](tournament-scheduling-dts.md)

## Automated Database Backups

PixelBall uses a custom Linux shell script to automate PostgreSQL database backups.

The backup process runs every 12 hours and retains only the five most recent backups.

Older backup files are automatically removed as new backups are created.

This provides a rolling recovery history covering approximately 60 hours.

The current backup mechanism stores backups on the production server. Maintaining an additional off-site copy is a potential improvement for protection against complete server or storage failure.

## Application Process Management

The production application is managed through systemd using a dedicated service named `pixelball.service`.

This provides a consistent way to start, stop, restart, and inspect the application process.

It also allows the bot to operate independently of an interactive terminal session.

## Operational Maintenance

The production environment is maintained through direct Linux server administration.

Operational responsibilities include:

- Managing the application runtime and dependencies.
- Operating the PostgreSQL database.
- Monitoring application service status.
- Investigating application and database issues.
- Maintaining automated database backups.
- Performing production updates and maintenance.

## Security Considerations and Future Improvements

Security is an ongoing engineering responsibility rather than a single implementation feature.

Some areas have been identified for further improvement as the project evolves:

- **Environment-based Configuration:** Moving sensitive configuration values from the application configuration file to environment variables.
- **Off-site Backups:** Maintaining backup copies outside the production server.
- **Backup Recovery Testing:** Regularly testing database restoration procedures to verify backup usability.
- **Secret Management:** Improving the separation of sensitive credentials from application source code.

These items represent potential improvements and are not presented as already implemented features.

## Summary

PixelBall incorporates several practical reliability mechanisms, including database-backed job recovery, automated database backups, connection pooling, tournament scheduling validation, and systemd-based process management.

These mechanisms support the ongoing operation of a persistent multiplayer application while providing a clear foundation for future improvements in security, backup resilience, and operational reliability.
