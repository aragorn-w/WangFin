# WangFin

WangFin is a personal fork of the official [Jellyfin Android TV app](https://github.com/jellyfin/jellyfin-androidtv), built for two NVIDIA Shield TV Pro boxes at home.

**Status: design stage.** WangFin has no features of its own yet. The code here is the official app at `v0.20.2`, plus WangFin's design documents.

## What it will do

- **Shuffle that feels random.** Shuffling a show draws a fresh random order every time, steers away from episodes you watched recently, and keeps the shuffle going after you resume.
- **A streaming-service Home.** Rows of things already in your library that you can play right now, picked for whoever is watching.
- **Discover.** Personalized picks you don't have yet, each with a request to Seerr/Jellyseerr. Search finds titles you don't have, too.
- **Fast profile switching.** "Who's watching?" when the app opens, and switching profiles from the top bar without signing in again.
- **Better seeking.** A tap moves 5 seconds. Holding accelerates, so the end of a movie is a few seconds away.
- **Follows official releases.** WangFin is rebuilt on each new official release. An update rolls out only after it passes an automated playback check on a real Shield; one that doesn't apply cleanly or doesn't pass waits for a fix.

The full design is in [`docs/superpowers/specs/2026-12-20-wangfin-design.md`](../docs/superpowers/specs/2026-12-20-wangfin-design.md).

## Relationship to Jellyfin

WangFin is **not affiliated with or endorsed by the Jellyfin project**. Please don't report WangFin problems to Jellyfin. The official app's own README is in [`README.md`](../README.md).

Like the official app, WangFin is licensed under the GNU General Public License v2.0 ([`LICENSE`](../LICENSE)). No WangFin builds are published.

WangFin is developed mainly with an LLM (Anthropic's Claude).
