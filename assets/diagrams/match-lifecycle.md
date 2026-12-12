# Match Lifecycle and Simulation

This diagram illustrates the main stages of a PixelBall match, from match preparation to simulation results and progressive Telegram reporting.

```mermaid
flowchart TD
    A["Match Preparation"] --> B["Load Participating Clubs"]
    B --> C["Load Lineups and Player Data"]
    C --> D["Load Tactical Configurations"]
    D --> E["Evaluate Match Conditions"]

    subgraph ENGINE["Match Simulation Engine"]
        E --> F["Calculate Team Strength"]
        F --> G["Evaluate Tactical and Environmental Factors"]
        G --> H["Calculate Team Scores"]
        H --> I["Finalize Goal Counts"]
        I --> J["Generate Match Statistics"]
    end

    J --> K["Match Results"]
    K --> L["Scorers and Assists"]
    K --> M["Player Ratings and MOTM"]
    K --> N["Possession and Match Events"]
    K --> O["Other Match Statistics"]

    L --> P["Match Reporting System"]
    M --> P
    N --> P
    O --> P

    P --> Q["Progressive Telegram Match Report"]
    Q --> R["Final Match Report"]
```

## Match Evaluation Factors

The simulation engine evaluates multiple factors, including:

- Player strength and team composition.
- Tactical configuration and formation.
- Weather conditions.
- Home advantage.
- Average squad age.
- Star-player composition.
- Additional secondary factors.

## Match Reporting

The reporting system uses the generated match statistics to produce a progressive match presentation.

Users can follow the match through an editable Telegram message that is updated as the simulated match advances through its 90-minute timeline.

The match engine and reporting system are separate responsibilities: one calculates the match outcome and statistics, while the other presents those results to users.
