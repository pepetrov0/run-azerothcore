# run-azerothcore

Run an [AzerothCore](https://github.com/azerothcore/azerothcore-wotlk) (WotLK 3.3.5) server in rootless Podman containers that share a single volume — either as three specialized containers or as one all-in-one image.

This repository contains only Containerfiles and scripts. Source, build output, client data and the database all live in the shared volume at [`data/`](data), which is ignored by git.

[Overview](#overview) · [Quick start](#quick-start) · [Commands](#commands) · [Configuration](#configuration) · [Volume layout](#volume-layout) · [Operations](#operations)

## Overview

| Container | Directory | Job |
|-----------|-----------|-----|
| `azeroth-fetch` | [`fetch/`](fetch) | Clones or fast-forwards the AzerothCore source and downloads the client data. |
| `azeroth-build` | [`build/`](build) | Compiles the source with clang/Ninja/ccache and installs it into the volume. |
| `azeroth-server` | [`server/`](server) | Runs MySQL, imports the database schema, then starts `authserver` and `worldserver`. |
| `azeroth-aio` | [`aio/`](aio) | All three stages in one container: fetch, build, then run the server. |

All images mount the same directory at `/vol` and run as your host user, so nothing in the volume is owned by root. Because the source path is identical everywhere (`/vol/src`), the paths compiled into the binaries stay valid at runtime.

## Quick start

**Requirements:** Podman (rootless) and roughly 15 GB of free disk space for source, client data and build output. The first build is long.

```bash
./azeroth images   # build the container images
./azeroth fetch    # source + client data
./azeroth build    # compile and install
./azeroth start    # start MySQL, import the DB, run auth + world servers
```

Or run the whole pipeline in a single container with the all-in-one image:

```bash
./azeroth images && ./azeroth aio
```

`aio` fetches and builds on first run, then starts the server detached under the name `azeroth` — the same container name `start` uses, so `logs`, `console` and `stop` work with it, and it restarts unless stopped. On later runs it skips straight to the server because the binaries are already in the volume. `FORCE_BUILD=1 ./azeroth aio` redoes the fetch and build; with `AC_PULL=1 ./azeroth aio` it instead fetches on every start and rebuilds only when the source commit differs from what is installed (an offline start is tolerated and falls back to the existing binaries). Follow the first run with `./azeroth logs`. The `azeroth-aio` image is much larger than the three specialized images because it keeps the compiler and MySQL tooling at runtime. Because `aio` and `start` share the container name, only one of them can run at a time.

Create an account from the worldserver console:

```bash
./azeroth console
account create <name> <password>
account set gmlevel <name> 3 -1
```

Detach with `Ctrl-P Ctrl-Q`.

> [!WARNING]
> `Ctrl-C` in the console stops the server. Use `Ctrl-P Ctrl-Q` to detach.

Point your 3.3.5a client's `realmlist.wtf` at the host running the server. The auth server listens on port `3724` and the world server on `8085`.

## Playerbot fork and modules

[mod-playerbots](https://github.com/mod-playerbots/mod-playerbots) needs its own core fork. Point `.env` at it, fetch, then clone the modules before building:

```sh
# .env
AC_REPO=https://github.com/mod-playerbots/azerothcore-wotlk.git
AC_BRANCH=Playerbot
```

```sh
./azeroth fetch
cd data/src/modules   # or $AZEROTH_VOL/src/modules
git clone https://github.com/mod-playerbots/mod-playerbots.git
git clone https://github.com/NathanHandley/mod-ah-bot-plus.git      # optional: auction house bot
git clone https://github.com/DustinHendrickson/mod-ollama-chat.git  # optional: LLM bot chat
```

The server creates the `acore_playerbots` database on first start. Switching an existing volume from upstream AzerothCore is untested; start with an empty `mysql/`.

**Module settings:** copy a module's `conf/*.conf.dist` to `$AZEROTH_VOL/etc/modules/*.conf` and edit it there. The server links those files to where `worldserver` reads them.

**Bot chat with Ollama Cloud:** in `mod_ollama_chat.conf` set `OllamaChat.Url = https://ollama.com/api/generate`, `OllamaChat.Model = deepseek-v4.1-flash` and `OllamaChat.ApiKey`. The API is metered, so also set `OllamaChat.EnableRandomChatter = 0` and a low `OllamaChat.MaxConcurrentQueries`. In `playerbots.conf`, set `Playerbots.EnableBroadcasts`, `RandomBotTalk`, `RandomBotEmote`, `RandomBotSuggestDungeons`, `EnableGreet` and `RandomBotSayWithoutMaster` to `0` so Playerbots does not talk over the module.

## Commands

Run `./azeroth help` for the full reference.

| Command | Description |
|---------|-------------|
| `images` | Build the container images, including `azeroth-aio`. |
| `fetch` | Clone or update the source; download client data when missing or when the upstream release changes. |
| `build` | Incremental compile and install (4 CPUs / 4 jobs). |
| `start` | Start the server in the background; restarts unless stopped. |
| `stop` | Gracefully stop the server (waits up to 90 s for saves). |
| `logs` | Follow the container output. |
| `console` | Attach to the worldserver console. |
| `update` | `fetch` + `build`, then restart. The server stops only after the build succeeds. |
| `aio` | Run fetch, build and the server in one detached container (same name and lifecycle commands as `start`). |

## Configuration

Settings are environment variables. Set them on the command line, or put them in a `.env` file next to the `azeroth` script so they apply to every run:

```bash
cp .env.example .env
$EDITOR .env
```

The file is read on every run. Variables already set in the environment take precedence over it, so `JOBS=8 ./azeroth build` overrides `JOBS` from `.env`. `.env` is ignored by git; `.env.example` documents the supported variables.

| Variable | Used by | Default |
|----------|---------|---------|
| `AZEROTH_VOL` | all | `data/` next to the script |
| `AC_REPO` | `fetch` | AzerothCore on GitHub |
| `AC_BRANCH` | `fetch` | `master` |
| `AC_CLIENT_URL` | `fetch` | latest [wowgaming/client-data](https://github.com/wowgaming/client-data) release |
| `JOBS` | `build` | `4` |
| `CTYPE` | `build` | `RelWithDebInfo` |
| `FORCE_BUILD` | `aio` | unset (set to `1` to redo fetch + build) |
| `AC_PULL` | `aio` | unset (set to `1` to fetch on start and rebuild only if the source changed) |

Server settings are in `$AZEROTH_VOL/etc/*.conf`. Defaults are copied there on first start and never overwritten; edit them and run `./azeroth stop && ./azeroth start`.

## Volume layout

| Path | Written by | Contents |
|------|-----------|----------|
| `src/` | fetch | AzerothCore git checkout |
| `client/` | fetch | `dbc`, `maps`, `vmaps`, `mmaps`, `Cameras`, plus the `.source` version stamp |
| `build/`, `ccache/` | build | CMake/Ninja tree and compiler cache (2 GB max) |
| `dist/` | build | Installed binaries, default configs, and the `.built-from` commit stamp |
| `mysql/` | start | MySQL data directory (all game data) |
| `etc/` | start | `authserver.conf`, `worldserver.conf`, `dbimport.conf`, `acore-db.pw` |
| `logs/` | start | Server, auth and MySQL logs |

## Operations

**Modules:** place them in `$AZEROTH_VOL/src/modules/` and run `./azeroth build`. `fetch` and `update` do not update modules; `git pull` each one.

**Client data updates:** `fetch` sends a HEAD request to the release URL and compares its size/ETag with `client/.source`; when upstream publishes a new release it re-downloads automatically. Delete `client/.source` to force a fresh download.

**Backups:** stop the server, then copy `mysql/` and `etc/`.

**Remote players:** the realm address defaults to `127.0.0.1`. Update `realmlist.address` in the `acore_auth` database.

> [!NOTE]
> MySQL runs with a 2 GB buffer pool and flushes its log about once a second, so a power cut or OS crash can lose the last second or so of progress.
>
> The database password is generated on first start into `etc/acore-db.pw` (mode 600). MySQL listens only inside the container; only ports 3724 and 8085 are published.
