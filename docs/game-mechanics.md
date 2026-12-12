# Game Mechanics

## Overview

PixelBall is a multiplayer football club management simulation in which players take the role of club managers. Each manager is responsible for building and developing a squad, managing club resources, improving facilities, training players, and competing against other clubs.

The game combines several interconnected systems, including squad management, player development, match simulation, tournament participation, club infrastructure, and an in-game economy.

## 1. Player Registration and Club Creation

When a user starts the Telegram bot for the first time, they are immediately guided through the registration process.

During registration, the user selects:

- Club name
- Stadium name
- Player nationality

Once registration is completed, PixelBall automatically generates a fictional football squad for the new club.

The initial squad consists of 22 players. Player names are randomly generated according to the selected nationality, and players are assigned to four general position groups:

- **GK** — Goalkeepers
- **DF** — Defenders
- **MF** — Midfielders
- **FW** — Forwards

Player attributes and initial ratings are assigned through a predefined generation mechanism.

All newly created clubs start with equivalent initial conditions, providing a balanced foundation for competition. Differences between clubs are developed through player progression and managerial decisions rather than initial advantages.

## 2. Squad and Player Management

Club managers have control over their squad and can configure their team's lineup, select players, and choose tactical approaches before competing in matches.

Player development is not limited to numerical ratings.

Each player gradually builds an individual performance profile based on achievements and contributions throughout their career. Historical performance indicators include:

- Goals scored
- Assists
- Clean sheets
- Man of the Match awards

These achievements give players an individual competitive identity. A player with a lower numerical rating may still demonstrate exceptional performance in specific aspects of the game.

This creates a distinction between a player's overall rating and their actual contribution on the pitch.

## 3. Player Training and Development

Player ratings can be improved through the training system.

Each player can receive training once per week. The amount of rating improvement depends on factors such as the player's age and current rating range.

Training is a time-based activity rather than an instant action. A typical training process takes approximately two to three hours to complete.

This progression model encourages managers to make long-term decisions about squad development and player improvement.

## 4. Club Infrastructure

PixelBall includes eight upgradeable club facilities. Each facility represents a different aspect of club management and development.

| Facility | Purpose |
|---|---|
| Stadium | Stadium development and matchday infrastructure |
| Medical Center | Medical and player-care infrastructure |
| Legal Office | Legal and administrative infrastructure |
| Scouting Camp | Player scouting and talent discovery |
| Transfer Office | Transfer-related infrastructure |
| Media Office | Media and club communication |
| Training Camp | Player training and development |
| Analysis Center | Match analysis and performance evaluation |

Facility upgrades are time-based processes. Managers must plan their development activities rather than completing every upgrade instantly.

## 5. Match Simulation Engine

Matches in PixelBall are processed by an internal simulation engine.

Rather than selecting a result randomly, the engine evaluates multiple factors to determine the competitive performance of both teams.

The evaluation considers several inputs, including:

- Player ratings and overall squad strength
- Team tactics
- Selected formation or playing system
- Weather conditions
- Home advantage
- Average squad age
- Star-player composition
- Other secondary match factors

The engine evaluates the participating teams and calculates their performance scores.

The `finalize_score` method then converts the calculated scores into the final goal counts.

Following score calculation, the match engine generates and completes the match statistics.

### Match Statistics

The simulation produces a detailed statistical record of each match, including:

- Final score
- Goal scorers and scoring minutes
- Assists
- Man of the Match and its rating
- Ball possession
- Fouls
- Total shots and shots on target
- Yellow cards
- Team tactics and formations
- Overall and detailed squad ratings
- Penalties and penalty goals
- Spectator attendance
- Forfeit information, when applicable

These statistics provide the foundation for match reporting, player performance history, and other game systems.

## 6. Progressive Match Reporting

PixelBall includes a text-based match reporting system that transforms the statistics generated by the simulation engine into an interactive match experience.

Users can follow a match in the format of a progressive 90-minute football game.

The report is generated from the match data and presented through an editable Telegram message. As the match progresses, the message is updated to display different match minutes and events.

This approach provides a live-match experience within Telegram without requiring a separate graphical game client.

The reporting system is connected to the simulation output, ensuring that the displayed events are based on the match engine's generated data.

## 7. Competitions and Multiplayer Interaction

PixelBall provides multiple ways for clubs to compete and interact.

Managers can:

- Create their own tournaments.
- Participate in tournaments organized by other clubs.
- Play friendly matches against other clubs.
- View leaderboards and compare club performance.
- Communicate with other club managers through in-game messaging.

Tournament scheduling and allocation are handled by a dedicated scheduling system, documented separately in [Tournament Scheduling — DTS](tournament-scheduling-dts.md).

## 8. Additional Club Management Activities

Beyond squad management and competitions, managers can make several operational decisions that affect their clubs.

These include:

- Purchasing players through the transfer market.
- Managing the club's budget.
- Setting stadium ticket prices.
- Analyzing completed matches.
- Developing club facilities.
- Training individual players.

These activities connect the competitive side of the game with its economic and management systems.

## 9. Time-Based Game Processes

Several game activities require real-world time to complete, including player training and facility upgrades.

These processes are managed through scheduled background jobs integrated with Telegram bot callbacks.

To support long-running activities, their scheduling information is persisted in the database. The application also includes a job recovery mechanism that allows scheduled processes to be restored after an application shutdown or restart.

This makes time-based progression an integral part of the game rather than a collection of temporary in-memory timers.

## 10. Extended Economic Systems

PixelBall also includes a broader economic environment involving sponsorship activities and the creation of sponsorship companies.

This system has its own business rules and economic mechanics and is documented separately to keep the game mechanics documentation focused on the core club management and gameplay experience.

---

## Conclusion

PixelBall combines football squad management, player progression, club infrastructure, competitive match simulation, and multiplayer interaction into a unified Telegram-based experience.

Its gameplay is built around long-term club development, managerial decisions, and the interaction of multiple interconnected systems.
