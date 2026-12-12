# PixelBall — Dynamic Tournament Scheduling (DTS)

## 1. Introduction

One of the most challenging engineering problems in PixelBall was designing a tournament scheduling mechanism that could distribute processing workloads across the entire day.

The challenge was not simply finding an available time for each tournament. Time had become a shared and limited resource that needed to be allocated fairly, efficiently, and consistently.

The initial fixed-slot scheduling approach eventually evolved into **DTS (Dynamic Tournament Scheduling)**, a scheduling mechanism built around progressive capacity allocation, club-level conflict prevention, and database-level concurrency coordination.

## 2. The Engineering Problem

### 2.1 Tournament Processing Workload

A tournament round can involve substantial backend processing.

Depending on the tournament, a single round may contain up to 16 matches.

Each match can involve several operations:

- Fetching relevant data from PostgreSQL.
- Executing match simulation logic.
- Inserting, updating, and deleting database records.
- Processing match results.
- Updating tournament and league statistics.
- Generating visual assets, including league tables and top-scorer tables.

These operations can create considerable processing workloads, particularly when multiple tournament rounds are executed within a short period.

### 2.2 Time as a Shared Resource

Tournament rounds were designed to execute at separate scheduled times.

This introduced a resource allocation problem: multiple tournaments needed access to a limited number of execution opportunities throughout the day.

The scheduling mechanism had to satisfy several requirements:

- Distribute tournament rounds across the entire day.
- Control how frequently each time slot is allocated.
- Limit the number of daily slots assigned to each tournament.
- Prevent scheduling conflicts for participating clubs.
- Release occupied capacity when tournaments ended or were cancelled.
- Support increasing tournament activity without concentrating workloads into a few specific hours.

## 3. Initial Scheduling Approach

The initial design divided the day into fixed three-minute intervals.

A full day contains:

\[
\frac{24 \times 60}{3} = 480
\]

This provided **480 global scheduling slots per day**.

The initial allocation rules were:

- Each time slot could be assigned only once.
- Each tournament could receive a maximum of four time slots per day.
- Tournament rounds were assigned to predefined intervals.

This provided a predictable scheduling structure, but a fixed single-use allocation model did not provide a flexible way to increase total capacity while maintaining balanced distribution.

This limitation led to the development of DTS.

## 4. Dynamic Tournament Scheduling (DTS)

DTS introduced a progressive capacity allocation algorithm.

Instead of permanently limiting each time slot to a single allocation, the system organizes allocations into successive occupancy levels.

### 4.1 Global Time Slot Structure

The day is divided into 480 three-minute intervals.

The implementation defines the following scheduling constants:

- `MIN_ROUND_GAP_MINUTES = 3`
- `GLOBAL_SLOT_COUNT = 480`
- `MAX_DAILY_SLOTS = 4`

The function `global_slot_index()` maps a daily clock time to its corresponding three-minute slot.

### 4.2 Progressive Capacity Allocation

The central principle of DTS is to distribute allocations evenly before increasing the utilization of individual slots.

For every allocation, the system calculates the minimum occupancy across all 480 slots:

\[
L = \min(C_1,C_2,\ldots,C_{480})
\]

Where:

- \(C_i\) represents the number of allocations assigned to slot \(i\).
- \(L\) represents the current minimum occupancy level.

A slot can be selected only if:

\[
C_i = L
\]

This creates successive allocation levels.

**Level 1 — First Allocation**

The system attempts to allocate every one of the 480 slots once.

As long as an unused slot exists, a slot that has already been allocated cannot be selected again.

**Level 2 — Second Allocation**

After every slot has received its first allocation, the minimum occupancy level increases.

The system can now begin allocating slots for a second time.

**Level 3 and Subsequent Levels**

The same principle continues as scheduling demand grows.

The system increases overall capacity progressively while attempting to preserve an even distribution across the day.

This mechanism is implemented through functions including:

- `allocate_global_slots()`
- `validate_schedule_sequence()`

### 4.3 Tournament Allocation Limit

Each tournament is restricted to a maximum of four scheduled rounds per day.

The limit is defined by `MAX_DAILY_SLOTS`.

This prevents an individual tournament from consuming an excessive share of the scheduling capacity.

## 5. Reconstructing Global Scheduling State

DTS does not rely exclusively on a temporary in-memory allocation counter.

The function `global_slot_state()` reconstructs global occupancy from persisted tournament schedules.

It:

1. Retrieves tournaments with active statuses.
2. Reads their stored `matches_time` values.
3. Converts each valid time into its corresponding three-minute slot.
4. Reconstructs the occupancy count for all 480 slots.
5. Collects exact scheduled minutes for additional conflict checks.

The reconstructed state provides the input required by the progressive allocation algorithm.

The implementation also supports excluding a specific tournament when reconstructing global occupancy, which is useful when validating changes to an existing tournament schedule.

## 6. Club Scheduling Conflict Prevention

Balanced global allocation alone is not sufficient.

A club may participate in multiple tournaments, so its schedule must be considered across all active tournament memberships.

### 6.1 Minimum Gap Enforcement

DTS enforces a minimum three-minute interval between matches involving the same club.

The implementation uses:

`MIN_CROSS_TOURNAMENT_GAP_MINUTES = 3`

The `schedule_conflicts()` function compares proposed times against the active schedules of the relevant clubs.

### 6.2 Circular Time Comparison

Daily schedules require special handling around midnight.

For example, the distance between a late-night match and an early-morning match must be calculated across the day boundary.

PixelBall uses `circular_minute_distance()` to calculate the minimum distance between two daily times:

\[
d(a,b)=\min(|a-b|,1440-|a-b|)
\]

This ensures that time conflicts are detected correctly even when they cross midnight.

### 6.3 Conflict Validation Points

Scheduling conflicts are checked in several situations:

- When a tournament is created.
- When a tournament schedule is modified.
- When a club joins a tournament.

The implementation retrieves active club schedules through `fetch_active_club_schedules()` and uses `schedule_conflicts()` to identify conflicting matches.

## 7. Alternative Time Suggestions

DTS also includes a mechanism for suggesting alternative scheduling times.

When a requested time fails validation, `suggest_available_time()` searches for a nearby valid minute.

The search considers:

- Distance from the requested time.
- The current global occupancy level.
- Reserved times within the submitted schedule.
- Globally scheduled times.
- Existing club schedules.

The candidate must belong to a slot at the current minimum occupancy level and must pass the relevant conflict checks.

The `check_time_interventions()` method uses this mechanism to return either a successful validation result or an alternative time suggestion.

This improves the scheduling experience by helping users resolve invalid time selections instead of simply rejecting them.

## 8. Concurrency and Scheduling Integrity

Tournament scheduling involves shared resources.

Multiple users or application operations may attempt to create, modify, or join tournaments concurrently.

Without coordination, two operations could make scheduling decisions based on the same outdated allocation state.

PixelBall uses PostgreSQL advisory transaction locks to coordinate critical scheduling operations.

Two important mechanisms are provided:

### 8.1 Global Scheduling Lock

The `lock_global_schedule()` function acquires a transaction-scoped advisory lock:

```sql
SELECT pg_advisory_xact_lock(426190, 480)
```

This provides a coordination mechanism for global schedule mutations without locking unrelated database operations.

### 8.2 Club-Level Scheduling Locks

The `lock_club_schedules()` function acquires transaction-scoped advisory locks for individual club identifiers.

Club identifiers are sorted before locks are acquired.

Using a stable acquisition order helps reduce the possibility of deadlocks when multiple operations need to lock overlapping sets of clubs.

These locks provide coordination mechanisms for critical scheduling and club-membership operations.

The final validation and database mutation must be performed within the appropriate transaction and locking workflow.

## 9. Scheduling Capacity Lifecycle

Allocated time slots must remain reusable.

When a tournament is completed or cancelled, its scheduling allocations are released so they can be considered for future assignments.

This allows DTS to manage scheduling capacity throughout the full tournament lifecycle:

1. Scheduling allocation.
2. Tournament execution.
3. Completion or cancellation.
4. Release of allocated capacity.
5. Reuse of scheduling opportunities.

Global occupancy is reconstructed from active persisted schedules, allowing released allocations to become available to subsequent scheduling operations.

## 10. Engineering Significance

DTS evolved from an initial fixed-slot scheduling approach into a dynamic resource allocation mechanism.

The main engineering challenge was balancing three requirements:

1. Distributing tournament processing workloads across the day.
2. Increasing scheduling capacity progressively as demand grows.
3. Preserving scheduling constraints for individual clubs.

The implementation combines:

- A 480-slot daily scheduling model.
- Progressive minimum-occupancy allocation.
- Tournament-level daily allocation limits.
- Club-level scheduling conflict detection.
- Circular time-distance calculations.
- Alternative time suggestions.
- PostgreSQL advisory transaction locks.
- Database-backed reconstruction of scheduling state.

DTS represents one of the major backend engineering challenges in PixelBall and demonstrates how operational requirements can drive the evolution of an application's scheduling architecture.
