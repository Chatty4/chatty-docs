# Flow: connect the WebSocket and keep it open

> **In one minute:** The web app opens one WebSocket per tab with the access token in the URL. chatty-chat
> accepts it, checks the token and the user, and subscribes the socket to every channel the user is in.
> The socket then mostly receives: channel events, `channel.updated`, `presence`, `typing`, `unread`,
> `read` and errors. The web app sends a heartbeat every
> 20 s and may watch one public channel. The socket is closed with a code that tells the web app what to
> do next: refresh the token, log out, or just reconnect and sync.

## The picture

```mermaid
sequenceDiagram
    autonumber
    participant W as chatty-web
    participant H as chatty-chat
    participant C as chatty-core

    W->>H: GET /api/chat/v1/ws?token=JWT
    H-->>W: accepted
    H->>H: check the token
    H->>C: memberships (cached 5 minutes)
    alt bad token / unknown user
        H-->>W: close 4001
    else deactivated
        H-->>W: close 4003
    else chatty-core unreachable
        H-->>W: close 1011
    else ok
        H->>H: subscribe the socket to the user's channels
        loop every 20 s
            W->>H: {"type": "heartbeat", "visible": true}
        end
        W->>H: {"type": "watch", "channel_id": …}
        H-->>W: events of my channels and the watched one
        alt token expires
            H-->>W: close 4001
        else no heartbeat for 60 s
            H-->>W: close 4002
        end
    end
```

## Step by step

1. **Connect.** `GET /api/chat/v1/ws?token=<access token>`: browsers can't set headers on a WebSocket, so
   the token is in the URL. uvicorn's log lines, the error and the access log, hide it (`token=***`).
2. **Accept, then check.** chatty-chat accepts first, so every rejection reaches the browser with our close
   code instead of `1006`. The token must be valid; the user must exist and be active.
3. **Subscribe.** The gateway adds the socket to every channel and team in the user's memberships. See
   [live events](../realtime.md#connecting-a-socket). The user's first socket also makes them
   [online](see-who-is-online.md).
4. **Heartbeat.** Every 20 s the web app sends `{"type": "heartbeat", "visible": …}`. Only a valid
   heartbeat resets the 60 s timer, and it also refreshes the user's presence. `visible: true` marks the
   tab as on screen in `visible:{user_id}`, so the push worker sends that user nothing
   ([get a push notification](get-a-push-notification.md)).
5. **Watch.** `{"type": "watch", "channel_id": …}` follows one public channel of the user's teams that they
   haven't joined; a new watch replaces the old one, `unwatch` ends it. Each watch loads the user's
   memberships again (the cache, or chatty-core), not the ones from connect, so someone who just left a
   team can't watch its channels, and a public channel newer than the cache is looked up in chatty-core.
   Not public in my teams, or chatty-core unreachable: `{"type": "error", "code": "cannot_watch"}`, and the
   socket stays open. At most one `watch` per second per socket counts: one sent sooner is ignored without
   an error, before chatty-core is asked, so a flood of watches can't reach chatty-core
   ([CHAT-286](https://assist-team-m66z4ph1.atlassian.net/browse/CHAT-286)). The web app watches a public
   channel the user opens without joining it, again after every reconnect, and keeps its watches at least
   1.1 s apart: one that comes sooner waits for its turn, and only the newest waiting one is sent
   (`src/lib/ws/watch-throttle.ts`).
6. **Typing.** `{"type": "typing", "channel_id": …}` tells the others in the channel, at most every 3 s. It is
   ignored without an error if the user can't write there, and it doesn't reset the 60 s timer. See
   [live events](../realtime.md#someone-is-typing).
7. **Anything else** (invalid JSON, unknown types, binary frames) is ignored. A message over 4 KB closes the
   socket with `1009`.
8. **Close and reconnect.** About a minute before the token's `exp` the web app refreshes it and opens a
   second socket with the new token; the old one is closed only once the new one is open, so the user
   never has no socket and others don't see them go offline and online. If the new one fails, the old one
   carries on until the server closes it with `4001`. After any close but `4003` it reconnects with backoff
   and calls `POST /sync` ([reconnect and sync](reconnect-and-sync.md)).

## If a step fails

| Close code | Why | The web app |
|---|---|---|
| `4001` | Bad or expired token, unknown user | Refresh the token, reconnect, sync |
| `4002` | No heartbeat for 60 s | Reconnect, sync |
| `4003` | Deactivated (at connect, or `user.deactivated` later) | Log out |
| `1001` | `gateway_restart` after Redis came back, or `too_slow` | Reconnect, sync |
| `1009` | A message over 4 KB | A bug in the web app; reconnect, sync |
| `1011` | chatty-core unreachable at connect, or no pong to uvicorn's ping | Reconnect with backoff, sync |
| `1012` | The process is shutting down | Reconnect with backoff, sync |

## ⚠️ Known gaps

- **`4008 too_many_messages` isn't sent yet.** `watch` (once a second) and `typing` (once every 3 s per
  channel) are limited; other client messages and connecting aren't.
- **A channel removal during the connect can be missed.** It arrives after the memberships are loaded but
  before the socket joins its channels, so the socket gets that channel's events until it reconnects
  (at most 15 minutes) ([CHAT-271](https://assist-team-m66z4ph1.atlassian.net/browse/CHAT-271)).

## Key code

| File | What is there |
|---|---|
| `chatty-chat/app/api/routers/ws.py` | `websocket_endpoint`, `handle_message`, `handle_typing`, the deadlines |
| `chatty-chat/app/schemas/ws.py` | `Heartbeat`, `Watch`, `Unwatch`, `ClientMessage` |
| `chatty-chat/app/services/gateway.py` | `connect`, `disconnect`, `heartbeat`, `can_type`, `can_watch`, `watch`, `unwatch` |
| `chatty-chat/app/core/codes.py` | `CloseCode` |
| `chatty-chat/tests/api/test_ws.py` | Close codes, heartbeats, watch and its limit |
| `chatty-web/src/lib/ws/watch-throttle.ts` | Keeps the web app's `watch` frames at least 1.1 s apart |
