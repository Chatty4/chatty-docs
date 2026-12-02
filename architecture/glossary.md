# Glossary

Plain meanings for the hard words.

## Terms

| Term | Meaning |
|---|---|
| Team | A workspace: a group of people with their own channels. One person can be in many teams |
| Team role | `owner`, `admin` or `member`. Owners and admins manage the team; only owners delete it or make other owners |
| Channel | A room inside a team. **Public**: any team member can find and join it. **Private**: only people added to it |
| Default channel | A channel every new member joins automatically, like `general` |
| DM | A direct-message channel between 2 to 8 people of one team. Nobody can join, leave, add people to or rename it; it can only be hidden |
| Channel role | `owner` or `member`. A channel owner can rename, archive and remove people |
| Archived | Read-only. An archived channel can't get new messages or members |
| Invite code | The 8 characters at the end of an invite link. Whoever has the link can join the team |
| Deactivated | A user who can't log in or use the API any more. Their rows stay; users are never deleted |
| Access token | A short-lived (15 minutes) signed JWT sent on every request as `Authorization: Bearer` |
| Refresh token | A long-lived token used once to get a new token pair. One per logged-in device |
| Rotation | Every refresh replaces the refresh token; the old one stops working |
| Service token | The shared secret chatty-chat sends to chatty-core's `/internal` API in `X-Service-Token` |
| Rate limit | A cap on how often one IP, email or user can try something, counted in Redis |
| Fail open | When Redis is down, the rate limits are skipped instead of blocking everyone |
| Cursor pagination | Lists come in pages; the response has `next_cursor` to ask for the next page |
| Contract | The exact request and response of an endpoint or event, in chatty-infra/docs |
| `core.events` | The Redis channel chatty-core publishes membership, role, channel, team and deactivation changes on; chatty-chat listens, clears its cache and updates open WebSockets |
| `seq` | A channel's own counter. Every message, edit, delete, reaction change, pin and unpin takes the next number, so `seq` gives the order of everything in a channel and shows gaps |
| `client_msg_id` | A UUID the web app makes for each message. Sending it again returns the first message instead of a second one |
| Channel event | One change in a channel (`message.created`, `message.edited`, `message.deleted`, `reaction.added`, `reaction.removed`, `pin.added`, `pin.removed`) with its `seq`. Stored in `channel_events` and sent live |
| Reaction | An emoji a user puts on a message. One user can add several emoji to a message, each once; the message shows a `count` per emoji and `me` when I am one of them |
| Reply | A message that quotes an earlier message of the same channel (`reply_to`). A reply to my message counts like a mention for unread badges and push |
| Forward | A copy of a message, with its files, sent to another channel or DM of the same team by whoever forwards it. It only says "Forwarded", never who wrote it, where or when (D-20) |
| Read receipt | The ✓ / ✓✓ on my own messages in a private channel or DM: who has read up to that message, from the members' read positions (D-19) |
| Read position | How far a user has read a channel (`last_read_seq`). It only moves forward, and drives unread badges and read receipts |
| Labeler | A chatty-chat job that reads attachments from MinIO and stores their colors, objects and text, so file search can find them |
| Voice message | A recording made in the composer with the browser's `MediaRecorder`, sent as an ordinary audio attachment |
| Pin | A message marked so the channel can find it again. Any member who can write pins or unpins; max 100 per channel |
| Pub/sub | Redis channels that pass a message to whoever listens at that moment. Nothing is stored |
| Gateway | The part of each chatty-chat process that holds its WebSockets: one Redis subscription, forwarding events to the local sockets |
| Heartbeat | The message the web app sends every 20 s on the WebSocket. None for 60 s closes the socket |
| Presence | Whether a user is online: at least one open WebSocket. Shown per team, and sent as `online` or `offline` only when it changes |
| Optimistic send | The web app shows a message as pending right away, then as sent or failed when chatty-chat answers |
| Typing | A short signal that someone is writing, sent at most every 3 s. Never stored, so a lost one doesn't matter |
| Watch | Following one public channel on the WebSocket without joining it |
| Sync | Getting the events missed while offline: `POST /sync` with the last `seq` of each channel |
| Cache hit / miss | Hit: the answer is in Redis. Miss: it isn't, so chatty-chat asks chatty-core and stores it |
| Version counter | A Redis counter per cached key that events increment; a cache write is refused if it changed meanwhile |
| Close code | The number a WebSocket is closed with; it tells the web app whether to refresh the token, log out or just reconnect |
| Presigned URL | A MinIO link with a signature in it, valid a few minutes. Whoever has it can do that one thing (upload or download that file) without a token |
| Attach / detach | chatty-chat telling chatty-core a file is now in a message, or that its message is gone. An attached file is never cleaned up |
| Outbox | The `channel_events` table, also used as a queue: the relay sends its unsent rows to Kafka, so an event is sent only if its change was saved |
| Relay | The process that reads the outbox and sends it to Kafka in order. Only one runs at a time (a Postgres advisory lock) |
| Kafka | A log of events that consumers read at their own pace and can read again; here, the topic `chat.events` |
| Web Push | A notification the browser shows even when Chatty is closed, sent through the browser's push service |
| Push subscription | What a browser gives for Web Push: a push service URL (`endpoint`) and two keys to encrypt the message |
| VAPID | The key pair that proves a push comes from Chatty: the push worker signs with the private half, the browser subscribes with the public one |
| Full-text search | Finding messages by words, not exact text: Postgres matches word stems ("deploy" finds "deployed") |
