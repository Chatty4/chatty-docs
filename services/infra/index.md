# chatty-infra

Docker Compose, contracts, setup and deploy scripts.

## At a glance

| | |
|---|---|
| Runs | `docker-compose.yml`: core-db, chat-db, redis, minio, kafka, core, chat, relay, push-worker, and the labeler with `--profile labeler` only. `core` also runs the refresh-token purge (daily) and the file cleanup (hourly), `chat` the event cleanup (daily), as loops next to uvicorn |
| Contracts | `docs/`: `api-core.md`, `api-chat.md`, `api-internal.md`, `core-events.md`, `events.md`, `decisions.md` |
| Scripts | `setup.bat`, `start.bat`, `stop.bat`, `restart.bat`, `migrate.bat`, `logs.bat`, `status.bat`, `test.bat`, `shell.bat`, `reset-db.bat`; `chatty.bat` is a menu for all of them. `deploy.sh` deploys on the server |
| Postman | `postman/`: a collection with every HTTP endpoint of chatty-core (public and `/internal`) and chatty-chat, and a local environment. The WebSocket can't be stored in a collection: open it in Postman with New > WebSocket |

How to start and which ports: the [chatty-infra README](https://github.com/Chatty4/chatty-infra#readme).

## Who talks to it

Developers, not services. Every service reads its `.env` (created by `setup.bat`) and connects to the
containers this repo starts.

## How it checks callers

It doesn't. Every port is published on `127.0.0.1` only, for local development. `setup.bat` creates the
shared secrets once: `CORE_SERVICE_TOKEN`, chatty-core's `SECRET_KEY`, the JWT key pair in
`chatty-core/keys/` (see [auth and security](../../architecture/auth-and-security.md#secrets-and-keys)),
a MinIO user for each service, and the VAPID key pair for Web Push (the private half in chatty-chat's
`.env`, the public half in chatty-web's).

## What it does

| Area | What it does |
|---|---|
| First setup | `setup.bat` clones the other repos on `dev`, creates every `.env` with matching secrets, creates the JWT and VAPID keys once, creates the VS Code workspace and can set up virtualenvs. Safe to run again |
| MinIO and Kafka | `setup.bat` creates the bucket `chatty`, its lifecycle rule (uploads expire after a day) and one user per service with the policies in `minio/`, and the Kafka topic `chat.events` (6 partitions, kept 7 days) |
| Daily | Start, stop, restart and rebuild containers; follow logs; check health and branches |
| Databases | Migrations for core and chat; `reset-db.bat` backs up to `backups\` before it wipes anything |
| Tests | `test.bat` runs the same checks as CI (ruff, pytest) inside the containers. CI checks the compose file, that `.env.example` and `docker-compose.yml` use the same variables, starts the infra containers, and lints the Markdown |
| Contracts | The single source of truth for APIs, events and decisions. Change them here first, in their own PR |
| Labeler | Not started by `docker compose up`: it needs the bigger `labeler` image (OCR and CLIP models). Locally `docker compose --profile labeler up -d labeler`; it reads attachments from MinIO and writes their labels to `chat_db` |

## Deploy

The server (Linux with Docker) has the repos cloned side by side, like a laptop. `bash deploy.sh` pulls
chatty-infra, chatty-core, chatty-chat and chatty-web, then rebuilds and replaces only what changed and
waits for its health checks (`bash deploy.sh chat web` or `all` picks the targets by hand):

1. A repo with local changes stops the deploy before anything is pulled further; so does a failed build or
   a container that doesn't get healthy within 180 s.
2. infra first (`docker compose up -d`), then core, then chat with the relay and the push worker (one
   image, always together), then web, whose served `index.html` is checked.
3. Migrations run when the core and chat containers start; the script prints chat's current one.

It runs `docker-compose.yml` with the server's own `docker-compose.prod.yml`, which isn't in git: it adds
chatty-web's Nginx image, Caddy in front of it and the production settings. The labeler isn't deployed
(it needs more memory than the server has); it runs on a laptop through an SSH tunnel to the server's
`chat_db` and MinIO. Details: the [chatty-infra README](https://github.com/Chatty4/chatty-infra#deploy-server).

## If something is down

| Problem | Fix |
|---|---|
| A container isn't healthy | `status.bat`, then `logs.bat <service> --errors` |
| Changed `.env` or compose | `restart.bat <service>` recreates it |
| Changed `requirements.txt` | `restart.bat <service> --build` |
| Connections stall on Windows | Use `127.0.0.1`, never `localhost` (Windows tries IPv6 first) |

## ⚠️ Known gaps

- No HTTPS and no Nginx in the dev stack. See [known limitations](../../architecture/known-limitations.md#infra).
- chatty-web isn't in `docker-compose.yml`; locally it runs with its own dev server, and on the server it
  comes from `docker-compose.prod.yml`.
- The server's settings live only in its untracked `docker-compose.prod.yml`; `docker-compose.yml` alone is
  a development setup with placeholder secrets.

## Key code

| File | What is there |
|---|---|
| `docker-compose.yml` | Every container, its ports, volumes and health check |
| `deploy.sh` | Pull, rebuild and replace on the server |
| `setup.bat` | First-time setup, step by step |
| `scripts/lib.bat` | Shared helpers for the scripts |
| `scripts/check-env-example.sh` | Checks that `.env.example` and `docker-compose.yml` use the same variables |
| `docs/` | The contracts |
