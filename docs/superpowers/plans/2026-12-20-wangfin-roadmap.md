# WangFin build roadmap

The design (`docs/superpowers/specs/2026-12-20-wangfin-design.md`) covers four independent parts: the TV app, the WangFin service, the update pipeline and the device gate. Each plan below produces working, testable software on its own. Plans are written one at a time, each after the previous one has been carried out, so later plans can use what earlier ones actually built.

| # | Plan | Produces | Needs | Design sections |
| --- | --- | --- | --- | --- |
| 1 | **Foundation** (`2026-12-20-wangfin-plan-1-foundation.md`) | A signed, WangFin-branded release APK installed next to the official app on both Shields, living room first. Also: the build host's JDK and Android toolchain, version and signing tooling, the Bitwarden key backup, a proven downgrade, and the hook and override inventory | — | 7.1, 8.5 (backup rules), 8.7, 9, 10 (except the items below) |
| 2 | **Playback features** | Anti-recency shuffle with shuffle memory, accelerating seek, early and ordered progress reporting, log redaction | 1 | 8.1, 8.6, 8.10, 8.8 (logs) |
| 3 | **Profiles** | "Who's watching?", one-press switching, safe session switching; also the remaining hard-coded Jellyfin app names (the startup caption, Settings' "Jellyfin app version") | 1 | 8.5, 8.7 |
| 4 | **WangFin service** | The Python service on the media server: recommendations, Discover, search, requests with confirm and undo, plus its container (§10) | — (independent of 1–3) | 7.2, 8.3, 8.4, 10 (service container) |
| 5 | **Home, Discover and Search in the app** | WangFin's Home rows, the Discover tab, "Not in your library" search results, the Request flow | 1, 4 | 8.2, 8.3 |
| 6 | **Update pipeline and device gate** | The nightly upstream check, rebase, build, playback gate, rollout and rollback, Telegram reports; also the gate's test profile and the one-time living room checks (§10) | 1 (and gates 2, 3, 5 as they land) | 7.3, 8.8, 8.9, 10 (test profile, one-time checks) |

Until plan 6 exists, every WangFin build is installed by hand through plan 1's tooling, during the day, with the owner at home, using the rollback route plan 1 proved. If that route is Android's own rollback, every upgrade uses `--enable-rollback`.
