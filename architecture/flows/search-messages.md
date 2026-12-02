# Flow: search messages and files

> **In one minute:** Search finds messages by their words in one team. chatty-chat keeps a `tsvector` of each
> message body in Postgres, and `GET /search` matches the query against it, in every channel of the team the
> user can read. Results come best match first, with the found words marked. The web app shows them in a
> panel next to the channel; clicking one opens its channel and jumps to the message with `around_seq`.
> Files are searched the same way with `GET /search/attachments`, by their name and by the colors, objects
> and text a background job (the labeler) found in them.

## The picture

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as chatty-web
    participant H as chatty-chat
    participant R as Redis
    participant C as chatty-core
    participant DB as chat_db

    U->>W: Search panel: "deploy", from Ana, last 7 days
    W->>H: GET /api/chat/v1/search?team_id=…&q=deploy&from=…&after=…
    H->>R: my memberships (cached)
    opt cache miss
        H->>C: GET /internal/users/{user_id}/memberships
    end
    alt not in the team
        H-->>W: 403 not_a_team_member
    else in the team
        H->>H: Readable channels: mine in the team + its public ones
        H->>DB: tsv @@ plainto_tsquery, in those channels, not deleted, by rank
        H->>DB: reactions, pins, files of the page
        H-->>W: results (message + highlight), next_cursor
    end
    U->>W: Click a result
    W->>W: Open its channel (the panel stays open)
    W->>H: GET /channels/{id}/messages?around_seq={seq}
    H-->>W: a page around the message
    W->>W: Scroll to it and flash it
```

## Step by step

**What is searched**

1. Every message has a `tsv` column, a stored `tsvector` that Postgres builds from the body with the `english`
   configuration, after removing `<@user_id>` mentions. A GIN index makes the match fast. "deploy" also finds
   "deployed" and "deploys": Postgres matches word stems, not exact text.
2. Deleted messages have an empty body, and are left out anyway.

**The request** (`GET /search`)

1. `team_id` and `q` (2 to 200 characters) are required. Optional: `in` (one channel), `from` (one author),
   `before` and `after` (times with a timezone), `limit` (1 to 50, default 20) and `cursor`.
2. The team must be in the user's memberships (the cache, or chatty-core), else `403 not_a_team_member`.
3. The channels searched are the user's own channels in that team plus the team's public channels, from the
   same memberships. With `in`, only that channel, and only if it is one of those. A channel the user can't
   read gives no results instead of an error, so nobody learns it exists.
4. One query: `tsv @@ plainto_tsquery('english', q)` in those channels, with the filters, ordered by
   `ts_rank` (best match first), then newest, then `id`. `plainto_tsquery` treats `q` as plain words, so
   quotes and operators in it can't break the query.
5. One extra row tells if there is a next page. Then one query each for the page's reactions, pins and files,
   as in history.
6. Each result is the full message object and a `highlight`: `ts_headline` puts markers around the found
   words, then chatty-chat HTML-escapes the text and turns the markers into `<mark>`. Markers that land
   inside a mention's UUID are dropped.

**The cursor.** `next_cursor` holds the last result's rank, time and `id`, and a hash of `team_id`, `q` and
the filters. The next page continues after that row. A cursor sent with other filters, or one that can't be
read, is `400 invalid_cursor`, so pages of two searches can't mix.

**In the web app** (`SearchPanel`, opened with the search button in the channel header, `?search` in the URL)

1. The query needs at least 2 characters. Filters: a channel or DM, a person (the team's active members,
   found by name), and a date: today, 7 days, 30 days or a custom range in local days.
2. Changing a filter searches again right away. A newer search cancels the one still running, so a late
   answer can't replace newer results. "More results" sends the cursor with the same `q` and filters.
3. The highlight is split on `<mark>` into plain text parts, so nothing is ever rendered as HTML, and mentions
   show as `@Name`. My own messages are marked like my bubbles in the chat.
4. Clicking a result opens its channel if it's another one, with the panel still open, and calls `jumpTo`. If
   the message isn't loaded, the channel loads a page around it (`around_seq`), and newer pages follow on
   scroll (`after_seq`). The message scrolls into view and flashes. On a small screen the panel closes.

## Search files

`GET /search/attachments` takes the same `team_id`, `in`, `from`, `before`, `after`, `limit` and `cursor`,
and looks in the same readable channels. `q` is optional:

- **With `q`:** `tsv @@ plainto_tsquery('english', q)` on the `attachments` table, best match first, then
  newest message. Each file's `tsv` weighs its name first (split on `.`, `_` and `-`, so `report_q3.pdf`
  matches "report"), then its labels, then its text. The `highlight` marks the matched words in the name,
  labels and text.
- **Without `q`:** every file of those channels, newest message first, with an empty highlight. This is a
  channel's Files tab.

Each result is the file (`file_id`, `filename`, `mime`, `size`), its message object and the highlight.
Files of deleted messages are left out. The cursor holds the rank, the message's time and the `file_id`,
since one message can have several matching files; a cursor from `GET /search` is `400 invalid_cursor` here.
The limit is its own: 30 a minute.

**How files become searchable: the labeler.** `python -m app.jobs.label_attachments` runs on its own, one at a
time (a Postgres advisory lock), with chatty-chat's read-only MinIO key:

1. It claims the next attachment that has no labels yet, is in a message that isn't deleted, and has failed
   fewer than 3 times, new files before retries. It counts the attempt and commits **before** the work, so a
   file that crashes the job is tried at most 3 times.
2. It downloads the file from MinIO and, outside any transaction:
   - an image (PNG, JPEG, WebP, GIF): the color names that cover at least 10% of it, up to 3 of a fixed list
     of 35 objects that CLIP finds in it (`app/labeling/clip.py`), and the text in it (RapidOCR);
   - a PDF, DOCX, XLSX, PPTX or `text/*` file: its text, at most 200,000 characters;
   - anything else isn't downloaded: it matches by name only.
3. It saves `labels` and `content`; the `tsv` column recomputes itself. A failure is logged, and the file
   waits for its next attempt.
4. With nothing left, it waits 30 s.

A forwarded file gets its source's labels and text when the forward is saved, so it isn't read again. The
labeler needs about 400 MB more of packages and models (the Dockerfile's `labeler` stage), so it isn't
deployed on the server: it runs on a laptop through an SSH tunnel. Until it has run, new files match by
name only.

**In the web app.** The search panel has a Files tab next to Messages: the same filters, the placeholder says
what is searched (names, colors, objects, text), and without words it lists the newest files. A channel's
details also have a Files tab (`ChannelFiles`) with its newest files and "More". A click on a file shows an
image full screen, opens a preview for sound, video, PDF, Word and text files, and downloads the rest.

## If a step fails

| Step | What happens |
|---|---|
| No or bad token | `401 unauthorized` |
| `q` shorter than 2 or longer than 200, a bad `limit`, a time without a timezone | `400 validation_error` |
| Not in the team | `403 not_a_team_member` |
| `in` is a channel I can't read | `200` with no results |
| A cursor from another search, or a broken one | `400 invalid_cursor` |
| chatty-core unreachable and nothing cached | `503 core_unavailable` |
| More than 30 searches in a minute | `429 rate_limited` with `Retry-After` ([rate limits](../auth-and-security.md#rate-limits)); file searches count separately |
| The labeler can't read a file, or it is broken | Logged; tried again up to 3 times, then the file matches by name only |
| MinIO or `chat_db` unreachable for the labeler | Each file it claims fails one attempt; a database error makes it wait 5 s and go on |
| The web app: the search fails | The panel shows the error, or "Too many searches. Try again in N seconds." after a `429`; "More results" can be tried again |
| The web app: the message can't be loaded | A toast: "Couldn't load this message. Try again." |

## ⚠️ Known gaps

- **English only.** Stems and stop words are English; other languages match only exact words.
- **Uppercase mention IDs reach the index.** The `tsv` expression removes mentions with a lowercase-only
  pattern, so a `<@…>` written in uppercase is indexed as words.
- **The person filter can't pick me.** The web app leaves the current user out of the picker.
- **File search knows only a fixed list of objects,** and only reads images, PDF, DOCX, XLSX, PPTX and text
  files, and only while someone runs the labeler. See [known limitations](../known-limitations.md#attachment-search).

## Key code

| File | What is there |
|---|---|
| `chatty-chat/app/api/routers/search.py` | `GET /search` and `GET /search/attachments`: the parameters and their limits |
| `chatty-chat/app/services/search_service.py` | `SearchService.search`, `search_attachments`, `readable_channel_ids`, the cursor, `to_highlight` |
| `chatty-chat/app/repositories/messages.py` | `search_messages`, `search_attachments`: the full-text queries, rank and `ts_headline` |
| `chatty-chat/app/models/message.py` | The `tsv` columns of messages and attachments and their GIN indexes (`SEARCH_CONFIG`) |
| `chatty-chat/app/jobs/label_attachments.py`, `app/services/attachment_labeling.py` | The labeler: its lock and loop, one file per claim |
| `chatty-chat/app/repositories/attachments.py` | `claim_unlabeled`, `save_labels` |
| `chatty-chat/app/labeling/` | Colors, CLIP labels, OCR, document text |
| `chatty-web/src/features/search/ui/channel-files.tsx`, `file-result.tsx` | A channel's Files tab, one file in the results |
| `chatty-web/src/features/search/ui/search-panel.tsx` | The panel: query, filters, results, open a result |
| `chatty-web/src/features/search/utils/highlight.ts` | `parseHighlight`, `showMentions` |
| `chatty-web/src/features/search/utils/date-range.ts` | The date filter as `after` / `before` |
| `chatty-web/src/features/messages/utils/jump-to-message.ts` | Scroll to the message and flash it |
