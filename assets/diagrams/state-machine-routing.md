# State Machine and Update Routing

## Architecture Overview

This diagram illustrates how Telegram updates enter PixelBall and are routed through the custom State Machine.

```mermaid
flowchart TD
    U["Telegram User"] --> API["Telegram Bot API"]
    API --> PTB["python-telegram-bot"]

    PTB --> MR["Message Router"]
    PTB --> CR["Callback Router"]

    MR --> MS["Message Routing Logic"]
    CR --> CS["Callback Routing Logic"]

    MS --> AC["Get Active Channel"]
    AC --> ST["Get Current State"]

    CS --> CC["Extract Channel from Callback Data"]
    CC --> CST["Get Current Channel State"]
    CST --> CV["Validate Callback State"]

    ST --> HR["Handler Resolution"]
    CV --> HR

    HR --> REG["CONVERSATION_HANDLERS"]
    REG --> FH["Feature Handler"]

    FH --> SVC["Service Layer"]
```

## State Machine Data Model

```mermaid
flowchart TD
    U["User ID"] --> CH["Channel States"]

    CH --> C1["Registration Channel"]
    CH --> C2["Tournament Channel"]
    CH --> C3["Transfer Channel"]
    CH --> C4["Sponsorship Channel"]

    C1 --> S1["Current State"]
    C1 --> P1["JSON Payload"]

    C2 --> S2["Current State"]
    C2 --> P2["JSON Payload"]

    C3 --> S3["Current State"]
    C3 --> P3["JSON Payload"]

    C4 --> S4["Current State"]
    C4 --> P4["JSON Payload"]

    U --> AC["Active Channel"]
```

## Persistent Storage and Recovery

```mermaid
flowchart TD
    DB[("PostgreSQL")]

    DB --> T1["STATES"]
    DB --> T2["ACTIVE_CHANNELS"]

    T1 --> L1["Load Channel States"]
    T2 --> L2["Load Active Channels"]

    L1 --> SM["State Machine"]
    L2 --> SM

    SM --> MEM["In-Memory State Dictionaries"]

    MEM --> R["Runtime Routing"]
    R --> H["Feature Handlers"]
```

## Callback Routing Lifecycle

```mermaid
flowchart TD
    A["Incoming Callback Query"] --> B["Extract Callback Data"]
    B --> C["Validate Callback Format"]
    C --> D["Extract Channel Name"]
    D --> E["Retrieve User's Current State"]
    E --> F{"Channel-State Registered?"}

    F -->|"No"| G["Answer: Menu Inactive"]
    F -->|"Yes"| H["Resolve Handler from Registry"]

    H --> I{"Handler Exists?"}
    I -->|"No"| J["Answer: Callback Inactive"]
    I -->|"Yes"| K["Execute Feature Handler"]
```

## Message Routing Lifecycle

```mermaid
flowchart TD
    A["Incoming Message"] --> B["Validate Update"]
    B --> C{"Group Message?"}

    C -->|"Yes"| D["Group Routing"]
    C -->|"No"| E{"Start Command?"}

    E -->|"Yes"| F["Start Handler"]
    E -->|"No"| G{"Initiation Handler?"}

    G -->|"Yes"| H["Execute Initiation Handler"]
    G -->|"No"| I["Retrieve Active Channel"]

    I --> J["Retrieve Current State"]
    J --> K{"Callback-Only State?"}

    K -->|"Yes"| L["Reject Ordinary Message"]
    K -->|"No"| M["Resolve Conversation Handler"]

    M --> N["Execute Feature Handler"]
```

## Design Principle

The State Machine manages interaction context, while the Router determines where incoming updates should be dispatched.

This separation keeps Telegram update handling independent from the business logic of individual game features.
