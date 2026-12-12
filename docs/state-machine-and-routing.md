# Custom State Machine and Update Routing

## Overview

PixelBall implements a custom state management and update routing system instead of relying on the built-in `ConversationHandler` provided by python-telegram-bot (PTB).

The system was designed to manage complex, multi-step user interactions across different game features while keeping conversation state separate from Telegram's update handling mechanism.

It consists of two main components:

- **State Machine:** Maintains user states, channel-specific payloads, and active interaction channels.
- **Router:** Directs incoming Telegram messages and callback queries to the appropriate handlers based on the user's current interaction state.

This architecture provides centralized control over interaction flow and allows different game features to maintain independent conversation states.

## 1. Channel-Based State Management

Instead of maintaining a single conversation state for each user, PixelBall organizes states by user and channel.

Each user can have multiple independent channel states.

The internal state structure follows this conceptual model:

```python
{
    user_id: {
        channel_name: {
            "state": "CURRENT_STATE",
            "payload": {}
        }
    }
}
```

A channel represents an independent interaction context associated with a particular feature.

For example, registration, transfer requests, tournament browsing, player management, and sponsorship operations can each maintain their own state.

This separation prevents unrelated interaction flows from sharing or overwriting the same state.

## 2. State and Payload Management

Each channel maintains two primary pieces of information:

**State**

Identifies the current step of the interaction.

For example, a club registration flow can move through the following states:

- `REGISTRATION_CLUB_NAME`
- `REGISTRATION_CLUB_NATIONALITY`
- `REGISTRATION_STADIUM_NAME`
- `REGISTRATION_CONFIRM`

**Payload**

Stores additional information collected during an interaction.

Payloads are represented as dictionaries and serialized into JSON for database storage.

The State Machine provides dedicated operations for:

- Creating a channel state.
- Updating an existing state.
- Retrieving the current state.
- Reading channel payloads.
- Updating payload data.
- Clearing channel state.

A safe JSON loading function is also used to handle empty, invalid, or unexpected payload values during state restoration.

## 3. Persistent State Storage

The State Machine maintains an in-memory representation of user states while also persisting state information in PostgreSQL.

Two database tables are used for separate responsibilities:

| Table | Responsibility |
|---|---|
| `STATES` | Stores user-specific channel states and their JSON payloads. |
| `ACTIVE_CHANNELS` | Stores each user's currently active message-routing channel. |

When the application starts, the State Machine loads the stored records into its in-memory dictionaries.

This provides fast access to the current interaction state without requiring a database query for every state lookup.

State changes are reflected in both the in-memory representation and the database through the State Machine's persistence operations.

## 4. Active Channel Management

A user may have several channel states stored simultaneously, but incoming ordinary text messages need a specific routing context.

PixelBall handles this through a separate `active_channel` mechanism.

The active channel identifies which interaction flow should receive the user's next ordinary text message.

For example, when a user starts club registration, the application activates the registration channel and sets its initial state:

```python
await run_sync(
    state_machine.set_active_channel,
    user_id=user,
    channel=start_channel
)

await run_sync(
    state_machine.set_state,
    user_id=user,
    state=REGISTRATION_CLUB_NAME,
    channel=start_channel
)
```

The active channel is stored separately from individual channel states, allowing the system to preserve multiple interaction contexts while maintaining a clear routing destination for text messages.

## 5. Persistent and Non-Persistent Channels

PixelBall supports channel-level persistence policies through the `CHANNEL_META` configuration.

Each channel can define metadata such as its update type and whether its state should persist.

For example:

```python
CHANNEL_META = {
    "available_tournaments_channel": {
        "type": "callback",
        "persistent": True
    }
}
```

The State Machine provides `clear_non_persistent_channels()` to remove states belonging to channels that are not configured as persistent.

This allows temporary interaction contexts to be cleaned up without removing channel states intended to survive application restarts.

## 6. Centralized Update Routing

PixelBall registers centralized message and callback routers with PTB rather than registering separate Telegram conversation handlers for every multi-step interaction.

The application entry point registers:

```python
application.add_handler(
    MessageHandler(
        filters.UpdateType.MESSAGE,
        message_router
    )
)

application.add_handler(
    CallbackQueryHandler(callback_router)
)
```

These routers act as the entry points for their respective update types.

They inspect the incoming update, determine the relevant interaction context, and delegate processing to the appropriate feature handler.

## 7. Message Routing

The `message_router` handles ordinary Telegram messages.

Its routing process follows several stages:

1. Validate the incoming update and user.
2. Handle group-specific commands and group handlers.
3. Process `/start` commands.
4. Check predefined initiation handlers.
5. Retrieve the user's active channel.
6. Read the current state for that channel.
7. Resolve and execute the corresponding conversation handler.

The router also checks whether the current state is callback-oriented.

If a channel is currently waiting for a callback interaction, an ordinary text message is not forwarded to that callback handler.

Instead, the user receives an invalid-command response.

This prevents message updates from being incorrectly processed by callback-specific interaction flows.

## 8. Callback Query Routing

The `callback_router` handles Telegram inline keyboard interactions.

PixelBall uses a channel-prefixed callback data convention:

```text
CHANNEL_NAME:ACTION_DATA
```

The router extracts the channel name from the callback data and retrieves the user's current state for that channel.

It then verifies that the `(channel, state)` combination is registered as a callback conversation state.

If the interaction is no longer valid, the callback is answered with an appropriate message instead of being dispatched to an outdated handler.

The handler is resolved through the centralized `CONVERSATION_HANDLERS` mapping.

This means callback routing is based on the user's current persisted interaction state and channel, rather than relying solely on the callback payload.

Special callback routes can also be handled explicitly before the general routing process.

## 9. Centralized Handler Registry

Feature handlers are registered through centralized mappings.

The `CONVERSATION_HANDLERS` mapping connects channels and states to their corresponding handler functions.

For example:

```python
CONVERSATION_HANDLERS = {
    start_channel: {
        REGISTRATION_CLUB_NAME: registration_club_name,
        REGISTRATION_CLUB_NATIONALITY: registration_club_nationality,
        REGISTRATION_STADIUM_NAME: registration_stadium_name,
        REGISTRATION_CONFIRM: registration_confirm,
    }
}
```

A separate `CALLBACK_CONVERSATION_STATES` collection identifies which channel-state combinations are intended for callback interactions.

This separation allows the router to distinguish between message-driven and callback-driven conversation states.

It also keeps the routing mechanism independent from the implementation of individual game features.

## 10. Handler Resolution

The router resolves handlers dynamically using the channel and current state.

Conceptually:

```python
handler = CONVERSATION_HANDLERS[channel][state]
```

The actual implementation uses an asynchronous resolution function and `run_sync` for the registry lookup.

Once resolved, the selected handler receives the original Telegram update and application context.

The router therefore does not need to contain the business logic of registration, transfers, tournaments, or other game systems.

## 11. Architectural Benefits

The custom State Machine and Router provide several architectural advantages:

- **Independent Interaction Contexts:** Each user can maintain multiple channel-specific states.
- **Centralized Routing:** Message and callback updates pass through dedicated routing entry points.
- **Persistent State:** Interaction state and payload information are stored in PostgreSQL.
- **Restart Recovery:** Stored states and active channels are reconstructed when the application starts.
- **Explicit Handler Mapping:** Feature handlers are registered centrally through channel-state mappings.
- **Update-Type Separation:** Message-driven and callback-driven interaction states are distinguished.
- **Feature Isolation:** Individual game systems can implement their own interaction flows without requiring separate conversation-handler registrations.

## Summary

PixelBall uses a custom, database-backed State Machine and centralized Router to manage Telegram interactions.

By separating channel-specific state, active message-routing context, callback routing, and feature-level handlers, the application provides a flexible interaction architecture tailored to the requirements of a large Telegram-based multiplayer game.

This design replaces the need for PTB's built-in `ConversationHandler` with an application-controlled state and routing mechanism.
