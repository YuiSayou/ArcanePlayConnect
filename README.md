# Arcane Play Connect

A Windows desktop application that bridges **TikTok Live** to a **Minecraft server** (PaperMC-compatible) and provides production-ready stream overlays for OBS / TikTok Studio.

Connect to a live TikTok room — directly, or via a TikFinity webhook — map viewer events (gifts, chat, follows, joins, likes, shares, subscriptions) to Minecraft commands, and dispatch them to the server over RCON. Real-time leaderboards, gift walls, and like rankings can be displayed through built-in local overlay pages or relayed through Cloudflare, so overlays work as browser sources with **no port forwarding**.

---

## Table of Contents

- [Status](#status)
- [How It Works](#how-it-works)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Application Overview](#application-overview)
- [Command Syntax and Placeholders](#command-syntax-and-placeholders)
- [Setup and Build](#setup-and-build)
- [Configuration Reference](#configuration-reference)
- [Cloud Overlays and Self-Hosting](#cloud-overlays-and-self-hosting)
- [Data Storage and Privacy](#data-storage-and-privacy)
- [Project Structure](#project-structure)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)

---

## Status

> **Alpha — Work in Progress**

- The primary UI is implemented: dashboard, trigger mappings, command buttons, creature arena, follower database, overlays, Minecraft/RCON setup, profiles, and event log.
- Core functionality is implemented: TikTok Live intake, webhook intake, RCON command execution, action mappings, creature tracking, and local + cloud overlays.
- Additional services, integrations, and features are still under development; some planned functionality is not yet available.
- Expect rough edges, changing behavior, and incomplete areas. This is **not** production-ready software.

---

## How It Works

1. **Intake** — The app connects to a TikTok Live room by username (via [TikTokLiveSharp](https://github.com/DevLXZ/TikTokLive-Sharp)) or receives events from a local TikFinity webhook.
2. **Processing** — Every incoming event flows through a central event processor that matches it against your configured **action mappings**.
3. **Execution** — Matched mappings send Minecraft commands to the server over RCON, optionally routing through the **command button** or **creature tracker** subsystems for summons, buffs, and arena tracking.
4. **Presentation** — Session statistics (likes, coins, creature combat stats) are served to **overlay pages** either locally (`http://localhost:7700`) or through a Cloudflare relay, ready to be added as OBS Browser Sources.

```text
TikTok Live ──▶ TikTokLiveService ──┐
TikFinity ────▶ WebhookListener ────┼──▶ EventProcessor ──▶ RconService ──▶ Minecraft
                                    │
                                    ├──▶ CreatureTrackerService ──┐
                                    ├──▶ FollowerService          ├──▶ OverlayServer (localhost :7700)
                                    └──▶ LiveStatsTrackerService ──┘        │
                                                                            ▼ (optional cloud relay)
                                                                   Cloudflare Worker (Durable Object)
                                                                   Push:  POST /api/data/{streamer}/{overlay}
                                                                   Overlay browsers:  WS /api/ws/{streamer}/{overlay}
                                                                                     GET /api/data/{streamer}/{overlay} (fallback)
                                                                   Static pages: Cloudflare Pages deployment
```

---

## Features

### Implemented

**Event intake**

- **TikTok Live intake** — connect to a TikTok Live room by username and receive chat, gift, follow, join, like, share, and subscribe events, with automatic retry (exponential backoff) and actionable connection-error diagnostics.
- **TikFinity webhook intake** — legacy/alternative local webhook listener (`http://localhost:{port}/event`, default port `5000`) that parses both form-encoded and JSON TikFinity payloads.

**Minecraft control**

- **RCON client** — native Source RCON implementation (PaperMC-compatible) with request/response ID matching, stale-packet draining, 15-second keep-alive heartbeat, OS-level TCP keep-alive tuning, and automatic reconnection with stored credentials.
- **Command engine with suggestions** — Minecraft command autocomplete/suggestion data and a visual command-builder UI.
- **Command buttons** — saved multi-command buttons in three flavors:
  - *General* — run any sequence of RCON commands,
  - *Summon* — structured creature summons with custom entity, position, health, and attack (boss entities can be summoned repeatedly),
  - *Buff* — heal or damage a viewer's active creature, optionally with extra commands.
  Buttons can be one-shot or **repeating** (configurable interval), executed manually, from events, or via **global keyboard shortcuts** (Win32 hotkeys, e.g. `Ctrl+Shift+F1`), with a test mode.
- **Action mappings** — map any trigger (gift, chat, follow, join, like, share, subscribe) to a raw RCON command template or to a command button, with placeholder substitution (player nicknames, usernames) and per-trigger conditions (specific gifts, chat keywords, minimum like counts).

**Creature arena**

- **Summon tracking** — viewer-summoned creatures are tagged in-world (`apc_*` tags) and tracked with one-creature-per-viewer or unlimited modes.
- **Combat stats** — health, damage dealt, damage taken, kill counts, and killer attribution, polled from the companion ArcanePlayConnect PaperMC plugin.
- **Buffs** — heal/damage effects applied from trigger events.
- **Auto-respawn** — optional respawn of dead creatures with separate buttons for followers and non-followers.
- **Follower upgrades** — known followers joining the stream are automatically promoted to follower-tier actions, with optional replacement of their join-tier mob.

**Data and presentation**

- **Follower database** — persistent local JSON store of TikTok followers (username, display name, avatar, first-follow date, notes).
- **Live session stats** — per-viewer like counts and coin totals (with gift breakdown), kept in memory for the current session.
- **Profiles** — per-streamer profiles (TikTok user, RCON host/port/password, mappings, buttons) stored as local JSON, with migration of legacy formats.
- **Event log** — in-app categorized log (system, webhook, chat, gift, follow, join, like, share, subscribe) with per-category filters.
- **Local overlays** — built-in HTTP server (`http://localhost:{port}/overlay/{id}`, default port `7700`) serving overlay pages and live JSON for OBS Browser Source.
- **Cloud overlays** — push overlay data to a Cloudflare Worker (Durable Object) relay; static overlay pages hosted on Cloudflare Pages read it via WebSocket (with HTTP polling fallback). No port forwarding required.

**Overlay catalog**

| Type | Orientations |
|---|---|
| Arena ranking (creature damage / kills / HP) | Vertical, horizontal |
| Like ranking | Vertical, horizontal |
| Gift ranking (coins) | Vertical, horizontal |
| Gift wall | Horizontal, vertical |

10 color themes (Cyberpunk, Neon Fire, Arctic Frost, Dragon Forge, Sakura Bloom, Void Shadow, Midnight Gold, Toxic Waste, Ocean Depth, RetroWave) and 3 display styles (default, compact, minimal), with configurable stat columns, player count, and refresh interval.

### In Development

- Additional services and third-party integrations beyond TikTok + RCON.
- Extended overlay types, themes, and customization.
- Hardening of the cloud relay (see [Known Limitations](#known-limitations)).

### Planned

- Future integrations and features as the project direction settles. Nothing listed here should be assumed to exist yet — see [Implemented](#implemented) above for what actually works today.

---

## Technology Stack

| Layer | Technology | Version |
|---|---|---|
| Runtime | .NET (C#, nullable enabled) | 8.0 |
| UI framework | WinUI 3 via Windows App SDK | 1.8 |
| MVVM | CommunityToolkit.Mvvm | 8.4.0 |
| Windowing | WinUIEx (WindowEx) | 2.9.0 |
| TikTok integration | TikTokLive-Sharp | 1.2.3 |
| Build tools | Microsoft.Windows.SDK.BuildTools | 10.0.26100.x |
| Cloud | Cloudflare Pages (static overlays) + Worker with Durable Object (WebSocket fan-out relay) | — |
| Persistence | JSON files under `%LocalAppData%\ArcanePlayConnect` | — |

- **Target framework:** `net8.0-windows10.0.19041.0` (Windows 10 2004+).
- **Architectures:** x86, x64, ARM64.
- **Packaging:** unpackaged `WinExe` (`WindowsPackageType=None`); MSIX tooling available.

---

## Architecture

The codebase is organized into three layers with a unidirectional flow from intake to execution:

```text
ArcanePlayConnect/
├── Core/                  # Domain logic, no UI or network dependencies
│   ├── EventProcessor.cs  # Event → mapping → command routing (incl. summon parsing)
│   ├── MinecraftCommandEngine.cs
│   ├── TikTokGiftLibrary.cs
│   └── Models/            # WebhookEvent, Profile, ActionMapping, CommandButton,
│                          # SummonedCreature, OverlayConfig, Follower, LogEntry, …
├── Services/              # Infrastructure: transport, persistence, tracking
│   ├── RconService.cs             # Source RCON client (auto-reconnect, keep-alive)
│   ├── TikTokLiveService.cs       # TikTokLiveSharp wrapper (retry, diagnostics)
│   ├── WebhookListenerService.cs  # Local HTTP listener (TikFinity payloads)
│   ├── CreatureTrackerService.cs  # In-world entity tracking, stats polling, respawn
│   ├── CommandButtonExecutor.cs   # Button sequences + repeating timers
│   ├── FollowerService.cs         # Follower JSON persistence
│   ├── LiveStatsTrackerService.cs # Session likes/coins aggregation
│   ├── OverlayServerService.cs    # Local overlay HTTP server (OBS browser source)
│   ├── OverlayDataPushService.cs  # Cloudflare DO push (hash dedup, adaptive idle)
│   ├── GiftImageService.cs        # Gift image download/caching
│   ├── KeyboardShortcutService.cs # Win32 RegisterHotKey global hotkeys
│   ├── ProfileService.cs          # Profile JSON persistence + legacy migration
│   └── LoggingService.cs          # Categorized in-app event log
├── UI/
│   ├── Views/             # ShellPage + Dashboard, EventLog, Triggers, Actions,
│   │                      # Minecraft, Overlays, Followers, Profiles, editors
│   ├── Controls/          # CommandBuilderPanel, CommandSuggestionBox
│   ├── ViewModels/        # MainViewModel (MVVM, singleton)
│   ├── Themes/            # CyberpunkTheme.xaml
│   └── Converters/
├── cloudflare-overlay/    # Static overlay pages for Cloudflare Pages
│   ├── ranking-vertical/ ranking-horizontal/
│   ├── likes-vertical/ likes-horizontal/
│   ├── gift-ranking-vertical/ gift-ranking-horizontal/
│   ├── gift-wall/ gift-wall-vertical/
│   └── shared/            # overlay-core.js (WS + polling engine), theme.css
└── Assets/                # App icons, splash screen
```

**Key design decisions**

- **Single event path.** Both TikTok Live and webhook intake normalize into one `WebhookEvent` model, so trigger behavior is identical regardless of source.
- **Mapping-first execution.** Mappings decide *what* fires; buttons decide *how* it executes. Mappings can target raw commands or structured buttons, keeping the trigger layer simple.
- **Stateless RCON transport.** The RCON client is a thin, thread-safe wrapper (semaphore-locked request/response) so all higher-level services can issue commands safely from any thread.
- **Local-first.** All local HTTP servers bind **localhost only** (webhook listener, overlay server). Nothing listens on the public network.
- **Quota-aware cloud relay.** The Durable Object relay holds data in memory (zero KV reads/writes), overlays receive instant WebSocket pushes (zero polling), and the desktop app deduplicates unchanged data client-side before pushing.

---

## Application Overview

| Page | Purpose |
|---|---|
| **Dashboard** | Connection status (TikTok Live, RCON), viewer/like counters, quick actions |
| **Event Log** | Categorized, filterable log of all system and stream activity |
| **Triggers** | Create and manage action mappings (trigger → command/button) |
| **Actions** | Command button library: create, edit, test, assign keyboard shortcuts |
| **Minecraft** | RCON connection settings, command console, saved commands |
| **Overlays** | Overlay configuration: type, theme, style, stats, local vs. cloud URLs |
| **Followers** | Follower database with search, notes, and avatar previews |
| **Profiles** | Per-streamer profiles: TikTok user, RCON credentials, mappings, buttons |
| **Creature Arena** | Live creature leaderboard with HP, damage, kills, and respawn settings |
| **Add Action / Button Editor** | Detail editors for individual mappings and command buttons |

---

## Command Syntax and Placeholders

Command templates (in mappings and command buttons) support the following placeholders:

| Placeholder | Replaced with |
|---|---|
| `{nickname}` | The triggering viewer's TikTok display name |
| `{username}` | The triggering viewer's TikTok login handle |
| `{safe}` | Alias for `{nickname}` (sanitized for JSON/NBT contexts) |
| `{{` / `}}` | Literal `{` / `}` (escape sequences) |
| `{tag}` | *(button commands only)* the entity tracking tag of the viewer's active creature |

Example:

```text
summon minecraft:zombie ~ ~ ~ {Passengers:[{id:"minecraft:villager", PassengerTarget:{CustomName:"{nickname}"}}]}
```

Gift triggers match by gift name (case-insensitive, multiple names supported per mapping); chat triggers match on keyword containment; like triggers can require a minimum like count.

---

## Setup and Build

### Prerequisites

- Windows 10 version 2004 (build 19041) or later
- Visual Studio 2022 17.14+ with the “.NET desktop development” and “Windows application development” workloads — or the .NET 8 SDK with Windows App SDK build tools
- A Minecraft Java server (PaperMC-compatible) with RCON enabled (`enable-rcon=true` in `server.properties`), reachable from this machine
- A TikTok account that is **live** when connecting
- For creature arena combat stats: the companion ArcanePlayConnect PaperMC plugin on the server

### Build

```powershell
dotnet restore
dotnet build ArcanePlayConnect.csproj -c Debug -p:Platform=x64
```

Then launch from Visual Studio (the *ArcanePlayConnect (Unpackaged)* startup profile) or run the built executable.

### Publish

Ready-to-publish profiles for all supported architectures are in `Properties/PublishProfiles/`:

| Profile | Architecture |
|---|---|
| `win-x86.pubxml` | 32-bit |
| `win-x64.pubxml` | 64-bit |
| `win-arm64.pubxml` | ARM64 |

```powershell
dotnet publish ArcanePlayConnect.csproj -c Release -p:Platform=x64
```

No API keys, tokens, or secrets are required to build or run the app.

---

## Configuration Reference

Everything is configured in the UI; there are no environment variables or secret files.

| Setting | Where | Default |
|---|---|---|
| TikTok username | Profile settings | — (you provide it) |
| RCON host / port / password | Profile settings | `127.0.0.1` / `25575` / — (you provide it) |
| Webhook listen port | Profile (legacy) | `5000`, localhost only |
| Overlay local port | Overlays page | `7700`, localhost only |
| Cloud relay (`WorkerUrl`) | Per overlay | `https://arcaneplayconnect-relay.yuisayou.workers.dev` |
| Pages base URL (`CloudflareBaseUrl`) | Per overlay | `https://arcaneplayconnect.pages.dev` |
| Creature stats polling interval | Creature Arena | `3 s` |
| Summon limit | Creature Arena | One creature per viewer (or unlimited) |
| Auto-respawn | Creature Arena | Disabled |

The default cloud URLs point at the author's Cloudflare deployment so overlays work out of the box. To self-host, see [Cloud Overlays and Self-Hosting](#cloud-overlays-and-self-hosting).

---

## Cloud Overlays and Self-Hosting

The cloud relay is a **Cloudflare Worker with a Durable Object**:

- **Push:** the desktop app `POST`s overlay data to `/api/data/{streamerId}/{overlayId}` with an `X-Push-Token` header (derived locally from the streamer ID) and an `X-Content-Hash` header used to skip unchanged pushes.
- **Read:** overlay browser tabs connect to `GET /api/ws/{streamerId}/{overlayId}` (WebSocket, instant push) with automatic fallback to `GET /api/data/{streamerId}/{overlayId}` polling.
- **Isolation:** each streamer overlay carries a unique channel ID (`s-…`), so multiple streamers can use the same deployment without cross-contamination.
- **Efficiency:** the Durable Object is hibernatable — it sleeps between messages, and overlay tabs ping at 4-minute intervals to keep channels warm without burning billable duration.

**Self-hosting:** deploy the static pages in `cloudflare-overlay/` to your own Cloudflare Pages project and run a compatible relay Worker implementing the three endpoints above, then set `CloudflareBaseUrl` and `WorkerUrl` in the overlay settings.

---

## Data Storage and Privacy

Local data (never committed to this repository) lives in `%LocalAppData%\ArcanePlayConnect\`:

| File | Contents |
|---|---|
| `Profiles\*.json` | Per-streamer profiles, including RCON passwords |
| `followers.json` | Follower database |
| `saved_commands.json` | Saved Minecraft commands |
| `settings.json` | Application settings |

**Security posture**

- Local HTTP servers and stored RCON passwords assume a **trusted local machine**.
- RCON credentials are entered in the UI and kept in memory plus the local profile JSON. They are never compiled into the app.
- **Cloud relay channels are not private:** anyone holding your overlay's streamer/overlay IDs can read the live stats, and channel writes are guarded only by the push token (first-writer-wins per relay instance). Treat overlay data as public — never push secrets through it. This mirrors how any stream overlay URL works: the URL is a shareable browser-source link.

---

## Project Structure

```text
ArcanePlayConnect/
├── App.xaml / App.xaml.cs          # Application entry, theme resources
├── MainWindow.xaml(.cs)            # Window bootstrap (WinUIEx, hotkey subclass)
├── ArcanePlayConnect.csproj        # Project file (net8.0-windows, WinUI 3)
├── app.manifest                    # DPI awareness / compatibility manifest
├── Package.appxmanifest            # App identity (unpackaged-aware)
├── Core/                           # Domain logic and models (see Architecture)
├── Services/                       # Infrastructure services (see Architecture)
├── UI/                             # Views, controls, view model, theme
├── cloudflare-overlay/             # Static Cloudflare Pages overlay app
├── Assets/                         # Icons and splash screen
└── Properties/                     # Publish profiles and launch settings
```

The repository intentionally does not track `bin/`, `obj/`, `*.user`, `*.Backup.tmp`, or `Output-*.txt` — these are local build artifacts (see `.gitignore`).

---

## Known Limitations

- **Alpha.** Features may be incomplete, inconsistent, or change without notice.
- **Windows only.** WinUI 3 / Windows App SDK; no macOS/Linux support.
- **TikTok dependency.** Connectivity relies on the third-party TikTokLive-Sharp library and on TikTok itself; logins, rate limits, or site changes can break it.
- **Companion plugin required for full arena stats.** Exact combat stats (damage dealt, kills, killed-by) are provided by the ArcanePlayConnect PaperMC plugin and its `/apcstats` command.
- **Personal relay by default.** The default cloud relay is the author's personal deployment with no SLA; for serious use, self-host.
- **Public overlay channels.** Relay data channels are not private — see [Data Storage and Privacy](#data-storage-and-privacy).
- **Local servers are localhost-bound** and stored RCON passwords assume a trusted local machine.

---

## Roadmap

Short, grounded direction (no dates promised):

- Finish in-progress services and integrations.
- More overlay types, themes, and options.
- Relay hardening (stronger channel authentication, rate limiting) and documented self-hosting.
- General alpha cleanup driven by real streaming use.
