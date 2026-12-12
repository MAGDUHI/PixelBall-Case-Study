# PixelBall

### Multiplayer Football Management Game for Telegram

**PixelBall** is an independently developed multiplayer football management game built on the Telegram Bot Platform.

It combines club management, player development, automated match simulation, competitive tournaments, player transfers, and an interconnected in-game economy.

Designed, developed, deployed, and operated independently, PixelBall represents several years of continuous product development and backend engineering.

---

## Project Overview

PixelBall provides a football management experience directly through Telegram.

Players manage their own clubs, build squads, develop players, participate in competitions, trade players, and interact with other clubs.

The platform consists of interconnected game systems that share application data, business rules, scheduling mechanisms, and economic operations.

## Key Features

- **Club Management:** Manage clubs, squads, facilities, and club development.
- **Player Management:** Recruit, train, and develop players with individual attributes.
- **Match Simulation:** Automated match simulation, statistical evaluation, and progressive match reporting.
- **Tournament System:** Player-driven competitions, match scheduling, and tournament management.
- **Transfer Market:** Club-to-club player transfers and a free-agent market.
- **In-Game Economy:** Virtual currency, pricing, transactions, and interconnected economic systems.
- **Sponsorship and Business:** Company management, production cycles, sponsorship agreements, and financial operations.
- **Multiplayer Interaction:** Competitive gameplay and interactions between independently managed clubs.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Telegram Framework | python-telegram-bot |
| Database | PostgreSQL |
| Application Architecture | Handler / Service / Model |
| Interaction Management | Custom State Machine and Routers |
| Database Access | Custom Database Layer |
| Operating System | Ubuntu Linux |
| Infrastructure | Linux VPS |

## Software Architecture

PixelBall uses a modular Handler / Service / Model architecture, supported by dedicated interaction-management and database layers.

- **Handlers:** Process Telegram updates and coordinate feature interactions.
- **Routers:** Dispatch incoming messages and callback queries to the appropriate handlers.
- **State Machine:** Manages user interaction states, channels, and associated payloads.
- **Services:** Implement application logic, game mechanics, and business rules.
- **Models:** Organize data-related operations around application entities.
- **Database Layer:** Provides connection pooling and reusable query utilities for PostgreSQL access.

The application uses a custom state-management and routing mechanism rather than relying on Telegram's built-in `ConversationHandler`.

For a detailed explanation, see [Software Architecture](docs/architecture.md).

## Engineering Highlights

The project involves several non-trivial backend engineering challenges:

- **Tournament Scheduling:** A custom scheduling mechanism that manages shared time slots, tournament constraints, and scheduling conflicts.
- **State Management:** Persistent, channel-based interaction state management across multiple game systems.
- **Match Simulation:** A multi-factor match evaluation system with statistical output and progressive reporting.
- **Background Jobs:** Persistent scheduled operations with recovery mechanisms after application restarts.
- **Database Operations:** Centralized query utilities, connection pooling, and coordination of data-related operations.
- **Game Economy:** Interconnected financial systems involving transfers, sponsorships, production, and club balances.
- **Production Operations:** Linux server deployment, service management, database backups, and ongoing maintenance.

Detailed explanations and architectural diagrams are available in the documentation.

## Documentation

This repository is a technical case study of PixelBall. It documents the product, its architecture, major game systems, engineering decisions, and operational infrastructure.

### Core Documentation

- [Project Overview](docs/project-overview.md)
- [Software Architecture](docs/architecture.md)
- [Database Design and Access Layer](docs/database.md)
- [Game Mechanics](docs/game-mechanics.md)

### Backend Systems

- [State Machine and Routing](docs/state-machine-and-routing.md)
- [Tournament System](docs/tournament-system.md)
- [Tournament Scheduling — DTS](docs/tournament-scheduling-dts.md)
- [Transfer System](docs/transfer-system.md)
- [Sponsorship and Business System](docs/sponsorship-and-business-system.md)
- [Background Jobs](docs/background-jobs.md)

### Infrastructure and Engineering

- [Infrastructure and Deployment](docs/infrastructure.md)
- [Security and Reliability](docs/security-and-reliability.md)
- [Engineering Challenges](docs/engineering-challenges.md)

### Architecture Diagrams

The repository also includes visual representations of the system architecture and selected application workflows.

See [`assets/diagrams/`](assets/diagrams/).

## My Role

**Founder & Lead Software Developer**

PixelBall has been independently conceived, designed, developed, deployed, and operated.

My responsibilities have covered the full product lifecycle:

- Product conception and system design.
- Game mechanics and feature development.
- Backend architecture and Python development.
- Database design and management.
- Algorithm design and implementation.
- Game economy and business logic.
- Linux server administration and deployment.
- Debugging, maintenance, and continuous improvement.
- Product operations, marketing, and user support.

## Project Status

An independently operated project with ongoing maintenance and continuous development.

---

*PixelBall — Built independently, from concept to production.*
