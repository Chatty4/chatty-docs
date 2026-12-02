# Flow: forward a message

> **In one minute:** Forwarding sends a copy of a message I can read to a channel or DM I can write in, in
> the same team (D-20). It is an ordinary send, `POST /channels/{channel_id}/messages`, with `forward_of`
> instead of a body: chatty-chat copies the source's text, asks chatty-core to copy its files into new
> files of mine, and saves a new message with `forwarded: true`. The original author, channel and date are
> never shown, and nobody is mentioned again. The web app forwards to up to 5 places at once, one request
> each, with an optional comment sent first.

## The picture

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as chatty-web
    participant H as chatty-chat
    participant C as chatty-core
    participant M as MinIO
    participant DB as chat_db
    participant R as Redis

    U->>W: ↪ Forward, pick #design and a DM, write a comment
    opt a comment
        W->>H: POST /channels/{design}/messages {client_msg_id: c1, body: comment}
    end
    W->>H: POST /channels/{design}/messages {client_msg_id: f1, forward_of: m}
    H->>DB: Already sent with f1?
    H->>H: can I write in #design? can I read m's channel? same team? m not deleted?
    H->>DB: m's body and files
    opt m has files
        H->>C: POST /internal/files/copy {user_id, channel_id, file_ids}
        C->>C: lock and check the sources (attached, same team)
        C->>M: copy each object to a new key
        C->>C: check the sources again, save the new files, already attached
        C-->>H: the new files, in order
    end
    H->>DB: BEGIN, next seq, message (forwarded_from_id = m, mentions = []), attachments, labels copied, event row, my read position, COMMIT
    H->>R: PUBLISH chat.events:{design} message.created
    H-->>W: 201 the message object, forwarded: true
    Note over W: the same for the DM, at the same time
```

## Step by step

**In the web app** (`src/features/forward/`):

1. ↪ on a message's toolbar is offered on any sent message I can see, also in a public channel I only view
   or an archived one: the forward is written in the destination, not here.
2. The dialog lists the team's channels I'm in and my DMs, without archived ones, and lets me pick up to 5
   and write an optional comment.
3. For each destination, at the same time: the comment first, as a normal message, then the forward. Each
   message gets its own `client_msg_id` once, when the dialog sends, so Retry on a failed destination sends
   only what it still misses, and never twice. The dialog shows each destination's progress, and a `429`
   counts down like any failed send.
4. The forward isn't added to the open channel by hand: it arrives like any message, as `message.created`.

**In chatty-chat** (`MessageService.send`, `_forward_draft`):

1. **Validate.** With `forward_of`, `body`, `file_ids` and `reply_to_id` must be empty or missing, or it is
   `400 validation_error` with `fields.forward_of: "invalid"`.
2. **Retry check, first.** A message with this `client_msg_id` is returned with `200`, without looking at
   `forward_of` again ([send a message](send-message.md)).
3. **The destination.** I must be a member, and it must not be archived or in a deleted team, as for any
   send.
4. **The source.** It must exist, not be deleted, and be in a channel I can read; otherwise
   `404 message_not_found`, so nobody learns that a message they can't read exists. It must be in the
   destination's team, or `400 forward_wrong_team`.
5. **The draft.** The new message gets the source's `body` as it is now, empty `mentions` (the `<@user_id>`
   text stays, but nobody is notified again), no reply, and the source's files. A forward of a forward
   works the same way.
6. **The files** (D-20). Where a send would call `attach`, a forward calls chatty-core's
   `POST /internal/files/copy`, before the transaction. chatty-core locks the source files, checks that each
   is still in a message and of the destination's team, copies each object to a new key
   (`attachments/{team_id}/{new_file_id}`) outside its transaction, then checks the sources again under
   their lock and saves the new rows: owned by me, `ready` and already attached. If the source message was
   deleted meanwhile, the copy fails, and the forward is `404 message_not_found`. Copied objects whose rows
   weren't saved are deleted again.
7. **One transaction**, as for any send: the next `seq`, the message with `forwarded_from_id` (kept only for
   tracing, never returned), its attachments in the source's order, and the source attachments' search
   labels and text copied onto the new rows, so the labeler doesn't read the copies again. Then the event row
   and my read position.
8. **After the commit:** `message.created`, and a push like for any new message (without mention pushes,
   since `mentions` is empty).

Every file stays in exactly one message, so deleting the forward detaches only its own copies, and deleting
the original never touches the forward (D-03, D-17). Later edits of the original don't change the forward.

## If a step fails

| Step | What happens |
|---|---|
| `forward_of` together with a body, files or a reply | `400 validation_error`, `forward_of: invalid` |
| The source doesn't exist, was deleted, or I can't read its channel | `404 message_not_found`; the dialog says it can't be forwarded anymore, without Retry |
| The source is in another team | `400 forward_wrong_team`. The dialog only lists the team's channels, so it shows a generic error |
| Not a member of the destination, or it is archived | `403 not_a_member` / `409 channel_archived`, as for any send |
| The source was deleted while its files were copied | `404 message_not_found`; nothing is saved |
| MinIO fails during the copy | chatty-core answers `503 storage_unavailable` and removes what it copied; chatty-chat answers `503 core_unavailable`. Retry sends again with the same `client_msg_id` |
| chatty-core unreachable during the copy | `503 core_unavailable`. Copies may have been saved, already marked attached but in no message; nothing detaches them, so the cleanup never removes them (like a detach that keeps failing) |
| The message transaction fails after the copy | The copies are detached, so the cleanup removes them; the sources aren't touched |
| A comment fails | Its destination shows the reason and Retry; Retry sends the comment, then the forward |

## Key code

| File | What is there |
|---|---|
| `chatty-web/src/features/forward/ui/forward-dialog.tsx` | The dialog: destinations, comment, progress per destination |
| `chatty-web/src/features/forward/store/forward-sends.ts` | `planSends`, `runSend`: the comment, then the forward, each with its own `client_msg_id` |
| `chatty-web/src/features/forward/utils/destinations.ts` | Which channels and DMs are offered, and the 5-destination limit |
| `chatty-web/src/features/messages/ui/forwarded-mark.tsx` | The "Forwarded" label |
| `chatty-chat/app/services/message_service.py` | `send`, `_check_send_request`, `_forward_draft`, `_take_files` |
| `chatty-chat/app/clients/core.py` | `CoreClient.copy` |
| `chatty-chat/app/repositories/messages.py` | `copy_labels`: the source's labels onto the copies |
| `chatty-core/files/services.py` | `FileService.copy`, `_save_copies_sync`: the two checks under the lock, the object copies |
| `chatty-core/files/internal/views.py` | `POST /internal/files/copy` |
