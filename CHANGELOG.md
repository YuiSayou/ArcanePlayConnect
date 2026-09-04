# Changelog

All notable changes to ArcanePlayConnect will be documented in this file.

## 0.1.0-alpha.1 — First public alpha release

This is the first official release, cut from the current `main` branch.
Alpha — work in progress. Core functionality exists, the UI is implemented,
and additional services, integrations, and features are still under development.
This is not production-ready software.

### Added

- Windows desktop app (WinUI 3 / Windows App SDK, .NET 8) with dashboard,
  mappings, command buttons, creature arena, follower database, overlays,
  Minecraft/RCON setup, profiles, and event log pages.
- TikTok Live intake: connect by username and receive chat, gift, follow,
  join, like, share, and subscribe events (via TikTokLiveSharp).
- TikFinity webhook intake: local listener (`http://localhost:{port}/event`)
  parsing TikFinity payloads.
- Action mappings: map triggers (gift, chat, follow, join, like, …) to
  Minecraft commands with placeholder substitution.
- Command buttons: saved one-shot and repeating (timer) buttons, executable
  manually or from events, with test mode.
- Command engine with Minecraft command autocomplete/suggestion data and a
  command-builder UI.
- Creature arena / tracker: summon parsing from events with HP / damage /
  kill tracking via server polling.
- Follower database: persistent local JSON store of TikTok followers.
- Profiles: per-streamer profiles (TikTok user, RCON host/port, mappings,
  buttons) stored as local JSON, with legacy format migration.
- Local overlays: built-in localhost HTTP server serving overlay pages and
  live JSON for OBS Browser Source.
- Cloud overlays: push overlay data to a Cloudflare Worker (Durable Object)
  relay; static pages on Cloudflare Pages read via WebSocket with HTTP
  polling fallback. Overlay types: vertical/horizontal rankings, gift walls,
  like rankings, gift rankings; 10 themes; compact/minimal styles.

### Implemented

- Minecraft RCON control with auto-reconnect and keep-alive; commands
  sendable from the UI and from mapped events.
- Local persistence under `%LocalAppData%\ArcanePlayConnect` (profiles,
  followers, saved commands, settings). No database server required.
- Per-streamer overlay channel isolation; localhost-only local servers;
  per-channel push-token guard on cloud writes (overlay reads are public
  shareable browser-source links by design).
- Publish profiles for Windows x86 / x64 / ARM64 (`Properties/PublishProfiles/`).

### Known Limitations

- Alpha: features may be incomplete, inconsistent, or change without notice.
- Windows only (WinUI 3 / Windows App SDK); no macOS/Linux support.
- TikTok connectivity depends on the third-party TikTokLiveSharp library and
  on TikTok itself; logins, rate limits, or site changes can break it.
- The default cloud relay is the author's personal deployment with no SLA;
  self-host for serious use (see README).
- Relay data channels are not private: anyone holding the overlay's
  streamer/overlay IDs can read live stats; writes are guarded only by the
  push token (first-writer-wins per relay instance). Never push secrets
  through the relay.
- Local HTTP servers and stored RCON passwords assume a trusted local machine.
- No license has been chosen yet; all rights reserved until the owner adds one.

### Planned

- Additional services and third-party integrations beyond TikTok + RCON.
- Extended overlay types, themes, and customization.
- Cloud relay hardening (stronger channel auth, rate limits) and documented
  self-hosting.
- General alpha cleanup driven by real streaming use.
