# PixelBall — Dynamic Tournament Scheduling (DTS)

## 1. Introduction

One of the major engineering challenges in PixelBall was designing a tournament scheduling system capable of distributing match processing workloads across the entire day.

The challenge was not simply finding an available time for each tournament. Time itself had become a shared and limited resource that needed to be allocated fairly and efficiently.

To address this problem, PixelBall evolved from an initial fixed-capacity scheduling approach into a more dynamic scheduling mechanism called **DTS (Dynamic Tournament Scheduling)**.

DTS was designed to distribute tournament rounds across the day, progressively increase scheduling capacity, and prevent scheduling conflicts for participating clubs.

## 2. The Engineering Problem

### 2.1 Tournament Processing Workload

A tournament round can involve substantial backend processing.

Depending on the tournament, a single round may require simulating multiple matches, sometimes up to 16 games.

Each match involves several operations, including:

- Fetching relevant data from PostgreSQL.
- Processing match simulation logic.
- Inserting, updating, and deleting database records where required.
- Processing match results and related game information.
- Updating tournament and league statistics.
- Generating visual assets, including league and top-scorer tables.

Consequently, scheduling multiple tournament rounds without considering their processing workload could concentrate resource-intensive operations into limited periods of the day.

### 2.2 Time as a Shared Resource

Tournament rounds were not intended to execute simultaneously.

This introduced a scheduling problem: the system had to distribute a limited number of execution opportunities among multiple tournaments.

The scheduling mechanism needed to satisfy several requirements:

- Distribute tournament rounds across the full day.
- Prevent multiple tournaments from occupying the same time slot.
- Limit the number of daily scheduling slots assigned to each tournament.
- Prevent participating clubs from receiving conflicting match schedules.
- Release occupied scheduling capacity when tournaments ended or were cancelled.
- Support increasing numbers of tournaments without concentrating all activity into a small portion of the day.

## 3. Initial Scheduling Approach

The initial design divided the day into fixed three-minute intervals.

A full day contains:

\[
\frac{24 \times 60}{3} = 480
\]

Therefore, the scheduling system had **480 available time slots per day**.

The initial allocation rules were:

- Each time slot could be assigned only once.
- Each tournament could receive a maximum of four time slots per day.
- Tournament rounds were distributed across these predefined intervals.

This approach provided a predictable scheduling structure and prevented multiple tournaments from being assigned to the same slot.

However, a fixed single-use allocation model did not provide a flexible way to increase overall capacity while maintaining balanced distribution throughout the day.

This limitation led to the development of DTS.

## 4. Dynamic Tournament Scheduling (DTS)

DTS introduced a progressive capacity allocation mechanism.

Instead of treating all time slots as permanently limited to a single allocation, the system organizes allocation into successive capacity levels.

### 4.1 Daily Time Slot Structure

The day is divided into 480 three-minute intervals.

Each interval represents a scheduling opportunity for a tournament round.

The system maintains information about how frequently each time slot has been allocated.

### 4.2 Progressive Capacity Allocation

The central idea behind DTS is to distribute allocations evenly before increasing the utilization of individual time slots.

The allocation process follows successive capacity levels:

**Level 1 — First Allocation**

The system attempts to use every one of the 480 time slots once before assigning any slot for a second time.

As long as an unused time slot exists, an already-used slot cannot be selected again.

**Level 2 — Second Allocation**

After all 480 slots have received their first allocation, the system can begin assigning time slots for a second time.

The same distribution principle applies: the system attempts to complete the second allocation level across the day before increasing utilization further.

**Level 3 and Subsequent Levels**

The same process continues for additional capacity levels.

The system progressively increases the number of allocations available across the day rather than concentrating new tournament rounds into a small number of already-popular intervals.

This creates a balanced, tier-based allocation strategy.

### 4.3 Tournament Allocation Limit

Despite the progressive capacity mechanism, each tournament is limited to a maximum of four scheduled time slots per day.

This constraint prevents an individual tournament from consuming an excessive share of the available scheduling capacity.

## 5. Club Scheduling Conflict Prevention

Balanced global time allocation alone is not sufficient.

A tournament scheduling system must also consider the schedules of individual clubs.

A club may participate in multiple tournaments, so allocating two different tournament rounds too close together could create a scheduling conflict.

DTS enforces a minimum interval of three minutes between scheduled matches involving the same club.

This constraint is evaluated in several situations:

- When a tournament is created.
- When a tournament schedule is changed.
- When a club joins a tournament.

The purpose is to ensure that a new scheduling decision does not introduce conflicts into an existing club schedule.

## 6. Scheduling Capacity Lifecycle

Allocated time slots must remain reusable.

If a tournament is cancelled or completed, its occupied scheduling capacity is released.

This allows the scheduling system to reuse previously allocated time slots for future tournament rounds.

Capacity management therefore covers the full lifecycle of a tournament:

1. Scheduling allocation.
2. Tournament execution.
3. Tournament completion or cancellation.
4. Release of allocated capacity.
5. Reuse of released scheduling opportunities.

This prevents completed or cancelled tournaments from permanently consuming scheduling resources.

## 7. Concurrency and Scheduling Integrity

Tournament scheduling involves shared resources.

Multiple scheduling operations may attempt to allocate or modify time slots concurrently.

Therefore, the allocation process must protect shared scheduling state and prevent conflicting assignments.

Database-level coordination is an important part of maintaining scheduling integrity.

PixelBall also uses PostgreSQL advisory locking in its scheduling-related concurrency handling to coordinate critical operations.

This helps ensure that concurrent requests do not independently make conflicting allocation decisions.

## 8. Why DTS Matters

DTS addresses more than the problem of finding an available time.

Its main design goals are:

- **Balanced Distribution:** Spread tournament activity across the full day.
- **Progressive Capacity:** Increase scheduling capacity in successive allocation levels.
- **Fair Resource Utilization:** Avoid repeatedly selecting a small group of time slots while unused intervals remain.
- **Tournament Isolation:** Limit each tournament to four daily scheduling slots.
- **Club Conflict Prevention:** Enforce a minimum three-minute interval between matches involving the same club.
- **Capacity Reusability:** Release scheduling allocations when tournaments end or are cancelled.
- **Concurrency Safety:** Coordinate critical scheduling operations.

## 9. Engineering Significance

DTS evolved from an initial fixed-slot scheduling approach into a dynamic allocation mechanism designed around shared-resource utilization.

The main engineering challenge was balancing three competing requirements:

1. Distributing processing workloads across the day.
2. Increasing total tournament capacity as demand grows.
3. Preserving scheduling constraints for individual clubs.

By treating time slots as reusable, capacity-managed resources and introducing progressive allocation levels, DTS provides a structured approach to tournament scheduling in PixelBall.

It represents one of the project's major backend engineering challenges and an example of evolving an initial implementation into a more sophisticated system based on operational requirements.
