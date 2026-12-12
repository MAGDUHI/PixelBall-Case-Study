# Company Economy and Sponsorship Lifecycle

PixelBall includes a player-driven business system in which eligible clubs can establish companies, manage production, sell products in a simulated market, and sponsor other clubs.

## Company Production Cycle

Each company operates a recurring production and sales cycle.

```mermaid
flowchart TD
    A["Company Configuration"] --> B["Set Production Volume"]
    A --> C["Set Unit Price"]
    A --> D["Market Demand Parameters"]

    B --> E["Production Cycle Starts"]
    C --> E
    D --> E

    E --> F["Record Current Market Parameters"]
    F --> G["Wait 12 Hours"]
    G --> H["Simulate Product Sales"]

    H --> I["Calculate Estimated Sales"]
    H --> J["Calculate Production Costs"]
    H --> K["Determine Unsold Inventory"]

    I --> L["Calculate Net Profit"]
    J --> L
    K --> L

    L --> M["Update Company Balance"]
    M --> N["Next Production Cycle"]
    N --> E
```

## Sponsorship Lifecycle

```mermaid
flowchart TD
    A["Company Owner"] --> B["Manage Sponsorship Settings"]
    B --> C["Receive Club Contract Requests"]

    D["Club"] --> E["Submit Sponsorship Request"]
    E --> C

    C --> F{"Owner Decision"}
    F -->|"Reject"| G["Request Rejected"]
    F -->|"Accept"| H["Sponsorship Agreement Created"]

    H --> I["Contracted Club Participates in Matches"]
    I --> J["Advertising Exposure Increases"]
    J --> K["Company Reputation"]
    K --> L["Market Demand"]

    H --> M["Weekly Settlement"]
    M --> N["Pay Contracted Clubs"]
    N --> O["Update Company Balance"]
```

## Company Financial Risk

Company balances are affected by production results and weekly sponsorship obligations.

If the company balance becomes negative during production or settlement, the company enters bankruptcy. Sponsorship agreements are cancelled until the owner restores the company balance to a positive amount.

This system connects production, market demand, advertising exposure, reputation, sponsorship contracts, and financial management into one player-driven economic ecosystem.
