# Tournament Scheduling — DTS

PixelBall uses a Dynamic Tournament Scheduling (DTS) mechanism to distribute tournament match schedules across the day while validating scheduling constraints.

## Global Slot Allocation

The day is divided into 480 slots, each representing a three-minute interval.

```mermaid
flowchart TD
    A["Tournament Schedule Request"] --> B["Parse Requested Match Times"]
    B --> C["Map Times to 480 Global Slots"]
    C --> D["Load Active Tournament Schedules"]
    D --> E["Reconstruct Slot Occupancy"]
    E --> F{"Requested Slots Valid?"}

    F -->|"No"| G["Reject Schedule"]
    F -->|"Yes"| H["Check Minimum Occupancy"]
    H --> I{"All Slots Equally Least Occupied?"}

    I -->|"No"| G
    I -->|"Yes"| J["Validate Schedule Constraints"]
    J --> K{"Any Conflicts?"}

    K -->|"Yes"| L["Suggest Available Alternative"]
    K -->|"No"| M["Schedule Passes Validation"]
```

## Scheduling Constraints

```mermaid
flowchart TD
    A["Validate Proposed Schedule"] --> B["Check Number of Match Times"]
    B --> C["Check Time Format"]
    C --> D["Check Duplicate Times"]
    D --> E["Check Minimum Round Gap"]
    E --> F["Check Global Tournament Conflicts"]
    F --> G["Check Club Schedule Conflicts"]
    G --> H["Check Global Slot Occupancy"]
    H --> I["Validation Result"]
```

## Core Parameters

| Parameter | Value |
|---|---:|
| Daily slot count | 480 |
| Slot duration | 3 minutes |
| Maximum daily slots per tournament | 4 |
| Minimum gap between rounds | 3 minutes |
| Minimum gap between cross-tournament schedules | 3 minutes |

The scheduling policy also supports finding alternative times based on proximity to the requested time and the current scheduling constraints.

See [Tournament Scheduling — DTS](../docs/tournament-scheduling-dts.md) for the detailed implementation.
