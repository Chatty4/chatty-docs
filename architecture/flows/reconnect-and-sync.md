# Flow: open a channel, reconnect and sync

> **In one minute:** Every change in a channel is an event with the channel's next `seq`, stored in
> `channel_events`. The web app keeps, per channel, the last `seq` it has applied. Live events come over
> the WebSocket; if one arrives with a gap in `seq`, or the socket was closed, the web app asks for the
> events it missed: `GET /channels/{id}/events` for one channel, `POST /sync` for all open channels at once.
> If too many are missing, it reloads the channel's history instead.

## The picture

```mermaid
sequenceDiagram
    autonumber
    participant W as chatty-web
    participant H as chatty-chat
    participant DB as chat_db

    W->>H: GET /channels/{id}/messages?limit=50 (open the channel)
    H->>DB: last_seq, then the 50 newest messages
    H-->>W: messages, has_more, last_seq
    Note over W: last_seen = last_seq

    H-->>W: WebSocket event seq = last_seen + 1
    Note over W: apply it, last_seen + 1

    H-->>W: WebSocket event seq = last_seen + 3 (a gap)
    W->>H: GET /channels/{id}/events?after_seq=last_seen
    H->>DB: events after last_seen, oldest first
    H-->>W: events, last_seq, has_more
    Note over W: apply in order, then the held-back event

    Note over W,H: the socket closes (4001, 1001, network…)
    W->>H: new WebSocket, then POST /sync {cursors: {channel: last_seen, …}}
    H->>DB: per channel: last_seq, events after the cursor
    H-->>W: per channel: events + last_seq, gap_too_large, or an error
```

## Step by step

**Open a channel** (`GET /channels/{channel_id}/messages`)

1. The user must be able to read the channel: a member, or anyone in the team for a public channel.
2. In one `REPEATABLE READ` transaction, so every read sees the same moment, chatty-chat reads the
   channel's `last_seq` **first**, then up to `limit` messages (1 to 100, default 50), newest first.
   Reading `last_seq` first means a message saved in between comes in this page and again from sync
   (dropped by `seq`), instead of being missed by both. The snapshot also keeps a reaction saved meanwhile
   from being counted in the page and again by its event.
3. Which messages, at most one of:

   | Parameter | Page | Used for |
   |---|---|---|
   | none | the newest | Opening the channel |
   | `before_seq` | `seq < before_seq` | Scrolling up |
   | `after_seq` | `seq > after_seq`, `has_more_after` tells if there are newer ones | Scrolling down after a jump |
   | `around_seq` | half older, half from `around_seq` on; it needn't be a message's own `seq` | Jumping to a message from search or a pin |

4. Deleted messages are included, empty, so the order doesn't jump. One extra row on each side tells
   `has_more` and `has_more_after`.
5. The web app sets `last_seen = last_seq` for the channel.

**A live event arrives** (the client rules, events.md)

| The event's `seq` | The web app |
|---|---|
| `<= last_seen` | Ignores it: a duplicate |
| `= last_seen + 1` | Applies it, `last_seen = seq` |
| `> last_seen + 1` | A gap: holds it back and fetches the missing ones |

**Fill a gap** (`GET /channels/{channel_id}/events?after_seq=…`)

1. Same read check as history.
2. Up to `limit` events (1 to 500, default 500) with `seq > after_seq`, oldest first, plus `last_seq` and
   `has_more`. With `has_more`, call again with the last `seq` as `after_seq`.
3. If the first event after `after_seq` is gone (deleted by the nightly 30-day cleanup), `409 gap_too_large`.

**Reconnect** (`POST /sync`)

1. After any close except `4003` (log out), the web app opens a new socket, with backoff. Events that
   arrive meanwhile are held back.
2. It sends `cursors`: channel ID → its `last_seen`, for every channel it has open, at most 500.
3. Each channel is checked on its own. One the user can't read any more answers
   `{"error": "cannot_read_channel"}` or `channel_not_found`; the others still return their events.
4. Per readable channel: if more than 500 events are missing, or the next one was cleaned up,
   `gap_too_large: true` with no events. Otherwise the events after the cursor and `last_seq`.
5. The web app applies each channel's events in order, then the held-back ones; duplicates are dropped by
   `seq`. A channel with `gap_too_large` is reloaded from history; one with an error is dropped.
6. It also calls `GET /unread?team_id=…` for the team on screen. `unread` messages are live only, so
   the ones sent while the socket was closed are lost, and the sidebar badges would stay stale (D-12).
   For the same reason it loads `GET /channels/{id}/reads` again for the private channels and DMs it shows
   read receipts in (D-19), reloads the sidebar, and sends `watch` again for a public channel it only views.

## If a step fails

| Step | What happens |
|---|---|
| History or events of a channel I can't read | `403 cannot_read_channel` |
| The channel doesn't exist | `404 channel_not_found` |
| `limit` or a `seq` out of range, or more than one of `before_seq`, `after_seq`, `around_seq` | `400 validation_error` |
| Events already cleaned up | `GET …/events`: `409 gap_too_large`; `POST /sync`: `gap_too_large: true` |
| `POST /sync` with more than 500 channels or a negative `seq` | `400 validation_error` |
| A channel in `POST /sync` I can't read any more | That channel's `error`; the others are answered |
| Over a rate limit: history or events 120 a minute, `POST /sync` 20 a minute | `429 rate_limited` with `Retry-After` ([rate limits](../auth-and-security.md#rate-limits)). The web app fills a gap again after the wait, holding only that channel's events meanwhile. It doesn't retry a `POST /sync` after a `429`: every live message waits for the sync, so it lets them through and each channel catches up through its own gap fill |

## ⚠️ Known gaps

- **Sync makes up to two queries per channel** (500 channels max). Batching is the fix if the load test
  shows it ([CHAT-224](https://assist-team-m66z4ph1.atlassian.net/browse/CHAT-224)).

## Key code

| File | What is there |
|---|---|
| `chatty-chat/app/services/message_service.py` | `list_history`: `last_seq` first, then the page |
| `chatty-chat/app/services/sync_service.py` | `SyncService.sync`, `list_channel_events`, the gap checks |
| `chatty-chat/app/repositories/channel_events.py` | `list_events_after` |
| `chatty-chat/app/repositories/channel_counters.py` | `get_last_seq` |
| `chatty-chat/tests/integration/test_message_history_real.py` | History pages and `last_seq` |
| `chatty-chat/tests/integration/test_sync_real.py` | Sync and channel events against the real database |
