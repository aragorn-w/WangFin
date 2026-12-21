# WangFin: design

Date: 2026-12-20. Status: draft for the owner's approval. Nothing has been built yet.

How to read this document:
- **[Owner]** marks a decision the owner made in conversation.
- **[Claude's call]** marks a decision Claude made on the owner's behalf, explained but not explicitly approved. The owner can overturn any of these.
- **Placeholders** like `<media-server>` or `<admin-profile>` stand for household details: hostnames, addresses and profile names. They are kept out of this public repository and mapped to real values in the local-only, git-ignored `local/household.md`.
- Facts about the existing setup come from the media server's admin session (read live on 2026-12-20) or from verified source-code research. The raw research, with file and line references at exact upstream tags, is in `docs/superpowers/research/`.

---

## 1. What WangFin is, and why

WangFin is a personal, rebranded fork of the **official Jellyfin Android TV app**. It runs on the apartment's two NVIDIA Shield TV Pro (2019) boxes, one in the living room and one in the bedroom. **[Owner]**

The owner wants the Shields to feel like a real streaming service (Netflix, Hulu) instead of stock Jellyfin. That means:
- watching anything in the library,
- discovering new things worth watching, with suggestions personalized to whoever is watching,
- requesting those things in one press,
- no rough edges in the things they do every day: shuffling a show, seeking, and switching profiles. **[Owner]**

The quality bar is that "everything should run perfectly": WangFin must be smoother and more bug-free than the official app. **[Owner]**

## 2. Who uses it

- **An admin profile, `<admin-profile>`.** This is the main profile. Two people often watch together on it, so its history reflects both of their tastes. **[Owner]**
- **`<partner-profile>`**, a second person's own profile.
- **`<friend-profile>`**, for a friend. It doesn't exist yet; the owner will make it when ready (see §10).
- Any other profiles on the server don't appear in WangFin unless they're signed in on that TV (§8.5).

## 3. Goals

1. **Shuffle that feels truly random.** Shuffling a show draws a fresh random order every time and steers away from episodes watched recently. The owner shuffles **within one show**, not across all shows. **[Owner]**
2. **A Netflix-style Home of things you can play right now.** It holds only titles already in the library. **[Owner, layout "B" chosen from mockups: `docs/superpowers/mockups/home-layout-b.png`]**
3. **A Discover tab.** It shows titles not in the library, personalized to the current profile, each with a **Request** button that sends the request to Jellyseerr. **[Owner]** Search also finds titles not in the library, with the same Request button. **[Owner]**
4. **Personalization that works for any profile,** including a brand-new profile with no history. **[Owner]**
5. **Requests from every profile are approved and download right away,** with no owner approval step. **[Owner]**
6. **Profile switching that is "incredibly quick and easy"** on the TV. **[Owner]**
7. **Better seeking.** A quick tap moves **5 seconds** (not 15). Holding the button **accelerates** like Netflix's player; holding right for ~3 minutes to reach the end of a movie is unacceptable. **[Owner]**
8. **WangFin name** (capital W and F) **and its own logo.** Direction "B": a bold W whose middle stroke shoots up into a shark fin. This is "B for now", provisional. **[Owner]**
9. **It keeps pulling in official Jellyfin improvements.** Each new official release of the Android TV app is brought in regularly (by rebasing, §7.3), and the updated WangFin **goes onto the Shields automatically** with no per-release approval. **[Owner]**
10. **It is smoother and more bug-free than the official app,** measured rather than claimed (see §8.8). **[Owner, the measures are Claude's call]**
11. **Anything you start shows up in Continue Watching right away,** even if you exit a few seconds in. Example: shuffle lands on a good episode, and you back out by accident without knowing its season and episode number (§8.10). **[Owner]**

## 4. Non-goals

- **Phones, iPad, laptop.** WangFin is TV-only. The owner plans custom forks of Swiftfin for phone and iPad **later, as a separate project**. **[Owner]** Because of that, the shared logic (recommendations, request handling) lives in a service those apps can reuse (§7.2), and the shuffle rule is written down precisely enough to port (§8.1).
- **Sending anything upstream.** No pull requests, issues or bug reports go to the Jellyfin project. WangFin carries its own fixes. **[Owner]**
- **Changing the Jellyfin server.** It stays the stock Docker image that Watchtower updates daily. No custom server build, and WangFin adds **no Jellyfin server plugins** (the ones already installed stay as they are). **[Claude's call]** Server *settings* may change when the owner decides, as with the resume threshold in §8.10. Research showed that plugins load only if the server's internal interfaces still match. A daily unattended update can silently disable one, and the 10.11 → 12.0 jump required every plugin to be rebuilt.
- **Shuffling across all shows at once.** The owner doesn't use it. Don't build it now.
- **Distributing WangFin builds.** The source is public on GitHub (`aragorn-w/WangFin`) **[Owner]**, but built APKs are installed only on the owner's two Shields and are not published.

## 5. Anti-goals (what would make this a failure even if it technically worked)

- **Any playback error.** Playback reliability outranks every feature. **[Owner]** Concretely: no WangFin change may make a title fail to start, stall, crash the app, lose audio or subtitles, or seek to the wrong place.
  - A file that already fails with the current known-good build (for example an AV1 file the hardware can't decode) is a known problem, not a WangFin regression.
  - Known problems are listed, reported every night, and fixed in WangFin where the app can fix them (§8.9).
- **Updates that interrupt viewing.** An install must never happen while something is playing or the TV is in use. **[Claude's call, from the owner's "automatic" decision]**
- **Updates that ship broken builds.** A build that fails any check must never reach the second TV. The first TV is rolled back at its next idle moment (§8.9). **[Claude's call]**
- **Disturbing the household at night.** The nightly test must not turn on a TV or make sound. **[Claude's call]**
- **Changing the Shields' HDMI-CEC or IR settings.** This is the owner's standing rule, especially for the bedroom Shield.
- **Being slower than the official app** at anything the owner does often. A measured slowdown against the official app is a top-priority bug (§8.8).

## 6. The existing setup (summary, 2026-12-20)

Detailed facts (hardware, addresses, accounts, schedules, settings) are in the local-only `local/household.md`. What a builder needs to know:

**Media server:**
- **Jellyfin 12.4.0** (git tag `v12.4`), the stock Docker image `jellyfin/jellyfin:latest`.
  - It is updated automatically overnight when a new image appears, and the container is recreated.
  - The Shields reach it over plain HTTP at the server's static LAN address.
  - Quick Connect is on, and trickplay (scrubbing thumbnails) is generated at 320 px.
  - The "minimum resume percentage" was changed from the default 5 to **0** on 2026-12-20 at the owner's request (§8.10). Its earlier configuration was backed up first.
  - It already runs some plugins, including Intro Skipper (media segments). WangFin adds none (§4).
- **Seerr 3.5.2** (`seerr-team/seerr`, the successor to Jellyseerr), with one Radarr and one Sonarr.
  - There is no separate 4K server, so requests never choose 4K.
  - Sonarr monitors every series for new seasons and grabs them automatically, so WangFin needs no "request missing seasons" action.
  - New accounts get request permission only, so each WangFin profile's account must be given auto-approve explicitly.
- **Adding a container:** the media stack is a Docker compose project whose source is the owner's public media-stack repo (`<media-stack-repo>`). The WangFin service's container entry belongs there, following that repo's rules:
  - config under `./config/<name>`
  - secrets only in the untracked `.env`
  - `restart: unless-stopped`
  - a disable label for the image auto-updater on locally built images
  - a health check
  - the independent review rule

**Library** (this matters for the playback test suite):
- A few hundred movies and a few dozen shows (a few thousand episodes). All have TMDB ids.
- Containers: nearly all MKV, plus one AVI.
- Video: mostly HEVC Main10 and H.264, then HEVC 8-bit, plus a handful of AV1, VC-1, MPEG-2 and MPEG-4 ASP files. Some 4K, some HDR10 and HDR10+, no Dolby Vision.
- Audio: mostly AAC, plus EAC3 (some Atmos), AC3 and a few TrueHD, DTS and DTS-HD MA. 5.1 and 7.1.
- Subtitles: all embedded SRT text. Some anime files carry two audio tracks.

**The Shields:**
- Both are Shield TV Pro 2019 on Android 11, running the official app 0.20.2.
- **Living room:** wired, straight into a TV with no soundbar. The TV's power is controlled by infrared from the remote, so the Shield can't wake it on its own. HDMI-CEC power features are off.
- **Bedroom:** 2.4 GHz Wi-Fi only, with a monitor and external speakers. CEC and IR are off on purpose.
- **Their addresses change** (DHCP), and the household router can't be configured, so no address reservation is possible.
- Network debugging (adb) is used for installs. Each computer has to be approved once on each TV, by the owner with the remote.

**Build host:** a Java 21 *runtime* and Docker are installed. It has no JDK compiler (`javac`), Android SDK or adb yet; plan 1 installs them. It already has a working Telegram notifier.

**The crash the owner hit:** a NullPointerException in `applyMediaSegments`. It happened on app **0.19.10** (October 2026), on the exact path upstream fixed in 0.20.2 (PRs #6026 and #6052). There's no evidence of it on 0.20.2.

## 7. Architecture

Three parts:

```
 ┌─────────── Shield (x2) ────────────┐        ┌───────── media server ─────────┐
 │ WangFin TV app                     │  LAN   │ Jellyfin 12.4 (stock)          │
 │  = official app @ release tag      │◄──────►│ Seerr 3.5.2 (stock)            │
 │  + WangFin code (own source set)   │        │ wangfin-service (new container)│
 │  shuffle, seek, picker run in-app  │◄──────►│  recommendations, Discover,    │
 └────────────────────────────────────┘        │  requests (holds API keys)     │
                ▲ adb over LAN                 └────────────────────────────────┘
 ┌──────────────┴── build host ────────────────┐
 │ update pipeline: watch upstream tags →      │
 │ rebase → build → test → device gate (living │
 │ room) → roll out (bedroom) → Telegram       │
 └─────────────────────────────────────────────┘
```

**Rule that ties it together [Claude's call]:** playback must never depend on the WangFin service.
- Playing, shuffling, seeking and switching profiles talk only to Jellyfin, exactly as the official app does.
- The service only powers recommendation rows, Discover and requests.
- If the service is down, the app falls back gracefully (§8.2, §8.3).

### 7.1 The TV app (fork of `jellyfin/jellyfin-androidtv`)

- **Base:** upstream **release tags** (`vX.Y.Z`, on the `release-X.Y.z` branches), never `master`. Upstream's README tells long-lived forks to do exactly this. Start from `v0.20.2`.
- **Shape [Claude's call]:** WangFin is a short stack of commits on top of an upstream tag. Almost all WangFin code lives in **its own files**:
  - **Resources:** same-named overrides live in the release build type's source set, `app/src/release/res`, which outranks `main`. Upstream has no `src/release`, so no conflicts. Debug builds therefore stay unbranded, and they are never installed on a Shield.
  - **Kotlin:** a WangFin-only package in new files under `app/src/main`, so it's in every variant and covered by unit tests. Optionally there's a plain module such as `:wangfin-core` for logic with no app dependencies.
  - **Tooling:** `tools/wangfin`, the Python build, version and brand tools.
  - Upstream files get only **small hook edits**. The research identified these:
    - `settings.gradle.kts`
    - `app/build.gradle.kts` (flavor, applicationId, versionCode, resValue overrides)
    - `di/KoinInitializer.kt` (append a `wangfinModule` last; Koin 4.2.2 lets the last definition win; the file is untouched since 2022)
    - `ui/home/HomeRowsFragment.kt` (hand row building to WangFin, §8.2)
    - `ui/shared/toolbar/MainToolbar.kt` (Discover, Shows, Movies and profile buttons)
    - the line in `PlaybackLauncher` that re-shuffles every shuffle uniformly, plus the legacy player's next-episode step (§8.1)
    - the seek handling in `CustomPlaybackOverlayFragment`, plus a small accessor in `PlaybackController` (§8.6)
    - the session switch path in `auth/repository/SessionRepository.kt` (serialize switches, clear credentials, §8.5)
    - the app's resume behavior for "Who's watching?" (`MainActivity` lifecycle, §8.5)
    - the search screen, adding "Not in your library" results (§8.3)
  - These are first estimates from the research. Keep the list as short as the features allow.
  - Keep `docs/wangfin/HOOKS.md` listing every upstream line WangFin touches and why. It is what makes rebase conflicts predictable.
  - Never edit upstream `strings.xml` or `libs.versions.toml`. Put WangFin strings and dependency pins in WangFin's own files.
- **Identity [Claude's call]:**
  - Its own applicationId, `com.wangfin.androidtv`, so it installs **next to** the official app, which stays as a fallback.
  - Keep upstream's `namespace` (`org.jellyfin.androidtv`), because changing it breaks every `R` import.
  - Override the two release resValues that upstream builds from the namespace (`app_search_suggest_authority`, `app_search_suggest_intent_data`). Otherwise Android TV search inside WangFin would query the official app.
- **Signing:** one WangFin keystore, made once and **never changed**. Android only accepts an update signed with the same key. A new key means uninstalling, reinstalling and signing every profile in again on both TVs. The build reads it through upstream's existing environment variables (`KEYSTORE_FILE`, `KEYSTORE_PASSWORD`, `SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`).
- **Version numbers [Claude's call]:** `versionCode = upstreamVersionCode × 100 + wangfinRevision`. For example, 0.20.2 is 200299, so the first WangFin build is 20029901. This keeps WangFin-only fixes on the same upstream tag always increasing. Always set the version explicitly: without it upstream builds versionCode 1. Each build also gets a **unique versionName** (the upstream version plus a WangFin suffix, for example `0.20.2-wangfin.1`), because the server reports only the versionName. The gate uses it to recognize which build is connected.
- **Build requirements at v0.20.2:** JDK 21; Android SDK platform 37 (37.1 on master); build-tools ≥ 36; AGP 9.5.3; the Gradle wrapper 9.9.2. Release builds are R8-minified, so WangFin code should avoid reflection-based JSON and resource lookups by name.
- **README:** WangFin's README lives at `.github/README.md`, which GitHub shows ahead of the root `README.md`. Upstream's root README stays untouched, so rebases never conflict on it.
- **License notices:** the repository is public, which distributes the source under GPL-2.0. Keep upstream's `LICENSE`. Every upstream file WangFin changes must carry a short notice that WangFin modified it, with the date (GPL-2.0 §2a). WangFin's own new files are GPL-2.0 too.
- **The SDK jump coming upstream:** draft PR #5948 moves the app to `jellyfin-sdk-kotlin` 1.9.x, which requires server 12.0 or newer (we have 12.4) and renames API calls. Keep WangFin's direct SDK calls few and in one place so that rebase is easy to fix.

### 7.2 The WangFin service (new; runs on the media server)

**Why a service [Claude's call]:**
1. The future phone and iPad apps can use the same recommendations and request logic.
2. The Jellyfin and Seerr admin API keys stay on the media server and never sit on the Shields.
3. It can see every profile's data when needed.

**Where [Claude's call]:** the media server, as a container in the media-stack compose project (`<media-stack-repo>`), following the media server's rules (§6).
- It sits on the media stack's internal network with a published LAN port. The builder picks a free port (the ports in use are listed in `local/household.md`).
- Its state is a small SQLite database under `<media-stack-dir>/config/wangfin/`.
- It has Watchtower's disable label and an `ops/` healthcheck.
- The Shields reach it at `<media-server-lan-ip>`; Docker services aren't discoverable on the LAN.

**How a TV proves who it is:** it sends the current profile's own Jellyfin token, the one it already has. The service checks it by calling Jellyfin's `GET /Users/Me` with that token (cached for a few minutes) to learn which profile is asking. No new secrets live on the TV.

**Transport [Claude's call]:**
- Plain HTTP on the LAN. That is the same trust level as the app's existing Jellyfin connection, which already sends the same token in clear text to the server's LAN address.
- The service must never log tokens or `Authorization` headers.
- If the Jellyfin connection moves to HTTPS, the service moves with it.

**How the app finds it [Claude's call]:** the app derives the service URL from the Jellyfin server address it's connected to (same host, the service's port). A WangFin setting can override it. The Shields reach Jellyfin by the media server's LAN address, so this needs no discovery.

**Source and deploys [Claude's call]:**
- The service's source lives in this repository under `service/`. It's public, with no secrets.
- The media-stack compose project builds the container from this repository at a pinned tag.
- Deploys go through the media server's admin session, on request, following that server's rules, until a direct deploy path is agreed. Service changes are rare.
- The API is versioned (`/v1`) and stays backward-compatible, so the two TVs can run different app builds for a while.
- Tests never create real Seerr requests: every request auto-approves and really downloads. Use a dry-run mode or a fake Seerr.

**Language [Claude's call]:** Python, managed with `uv` (the household convention). The framework is the builder's choice.

**Interface sketch (the builder may reshape it):**
- `GET /v1/home`: the profile's in-library rows (§8.2).
- `GET /v1/discover`: the profile's not-owned rows (§8.3).
- `GET /v1/search?q=…`: titles not in the library, with status (§8.3).
- `POST /v1/request {tmdbId, mediaType}`: files a Seerr request credited to this profile (§8.3).
- `DELETE /v1/request/{id}`: the Undo (§8.3).
- `GET /v1/requests`: this profile's requests with status.
- `POST /v1/feedback {kind: like|dislike|not_interested, tmdbId | jellyfinItemId}`.
- `GET` / `PUT /v1/onboarding`: the first-run picks of a new profile.
- `GET /v1/health`.

**Speed target [Claude's call]:** cached answers in under 300 ms on the LAN. A full recompute for one profile takes a few seconds at most. A full-library pull with watch data measured **3.4 MB in ~0.75 s** on the media server.

### 7.3 The update and rollout pipeline (runs on the build host)

**Trigger:** a nightly systemd timer on the build host checks upstream for new release tags. [Claude's call]

**Selecting releases:**
- Accept only tags matching `^v\d+\.\d+\.\d+$` on a `release-*` branch.
- Never use GitHub's "prerelease" flag; research found it set wrongly on this repo in both directions.

**Rebase, not merge:**
- Move the WangFin stack onto the new tag with `git rebase --onto <newTag> <oldTag>`.
- **Publishing the rebased branch [Owner]:**
  - After the device gate passes, the pipeline may **force-push** the rebased `main` to GitHub automatically.
  - Use `--force-with-lease`, and first tag the previous stack (for example `wangfin/<oldTag>-<n>`) so history is never lost.
  - A rebase that applies with **no conflicts**, leaving WangFin's own commits textually unchanged (confirm with `git range-diff`), needs **no** separate code review. **[Owner]**
  - Anything resolved or changed by hand gets the normal independent review before it's committed.
- A plain merge across a minor release conflicts even with no WangFin changes, because of upstream's own cherry-picks. In research, a small hook stack rebased cleanly onto v0.20.0, v0.20.2 and master.
- How often each kind of release arrives:
  - **Patch releases** (every few weeks, 3–46 files) should rebase unattended.
  - **Minor releases** (roughly 4–12 months apart, ~400–500 files) may not. A failed rebase stops the pipeline, ships nothing, and sends a Telegram message.

**Build and checks:**
- Build the signed release APK. **Require** an explicit version and all four signing inputs at the pipeline's entry point. Upstream silently falls back to version `0.0.0-dev.1` (versionCode 1) and to an unsigned build.
- Before any install, verify the built APK's applicationId, signing certificate and versionCode (`apksigner verify --print-certs`, `aapt2 dump badging` or equivalent).
- Run unit tests for WangFin's own code plus upstream's tests. WangFin's own code ships with unit tests; upstream areas that WangFin hooks get focused tests where practical.
- Run lint and detekt. Upstream sets them not to fail the build (`abortOnError = false`, `ignoreFailures = true`), so record upstream's findings as a baseline and fail only on **new** findings.
- Where the Android SDK lives (a pinned container or a user-level install on the build host) is the builder's choice. It needs to be reproducible.

**Device gate on the living room Shield** (§8.9):
1. Wait until it is idle at night (§8.9 step 1). From then on the gate owns the Shield: it wakes it, and the asleep and display-off conditions apply only to this start check. During the run, any sign of a person (a key press the gate didn't send, another app in front, another session on the device) aborts the run (§8.9 step 1).
2. Run the playback suite, the seek checks and the smoothness measurements on the **known-good build already installed**. That run is the night's baseline. If it shows the night is inconclusive (§8.9), stop here: install nothing, and retry the next night.
3. Install the candidate, and run the same suite, checks and measurements on it.
4. Compare the two runs (§8.9). If the candidate fails, ship nothing further, reinstall the known-good build at its next idle moment, and send a Telegram message.
5. Put the Shield back to sleep.

**Roll out to the bedroom Shield** in its next idle window, only after the living room passes. [Claude's call]
- **No playback test in the bedroom.** Waking it would light the monitor and risk the aux speakers in a room where people sleep.
- Install only when the bedroom Shield passes **the same idle checks as §8.9 step 1**, then confirm the installed version over adb, which doesn't wake it.
- While that 24-hour watch or a rollback is pending, the bedroom gets **no further upgrade**, because a newer install would replace the rollback point.
- For the next 24 hours, watch for WangFin crash reports from the bedroom device. Two crashes, or any playback-error report, roll the bedroom back to the known-good build at its next idle moment and send a Telegram message. A single crash restarts the 24-hour watch, and the build becomes known-good there only after 24 clean hours.

**Keep the last known-good APK per device** for rollback. Each Shield's known-good build is the last one that ran there without trouble: for the living room, one that passed the gate; for the bedroom, one that went 24 hours without crash or playback-error reports. A candidate never becomes a device's rollback target until it has earned that there. **[Claude's call]**

**Report:** a one-line Telegram message on success, and a short one with the failing step on failure, through the build host's Telegram notifier.

**Shield addresses:** they change and can't be reserved, so the pipeline finds them by their hardware addresses each run. Bedroom MAC: `<bedroom-shield-mac>`. Record the living room MAC on first contact. An ARP lookup after a ping sweep of `<lan-subnet>` is one way. **[Claude's call]**

**WangFin's own changes** (new features, WangFin fixes) go through exactly the same gate.

**GitHub Actions:** upstream's workflows trigger only on pushes to `master` and `release-*` and on pull requests, so they don't run on WangFin's `main`. The pipeline on the build host is the only automated build and test. [Claude's call]

## 8. Features

### 8.1 Shuffle (within a show) **[Owner: the behavior. Claude's call: the formula]**

**What research found about today's shuffle** (app 0.20.2, server 12.4):
- No random order is ever reused. The server shuffles all of the show's episodes with a fresh OS-seeded generator. The app takes up to 150 of them and **shuffles them again** with a fresh generator.
- Nothing looks at watch history, and nothing remembers the previous shuffle. So last night's episodes are exactly as likely as anything else to come up first.
- When playback is interrupted and resumed from Continue Watching, the queue is lost, and what follows is the **next episode in order**, not the shuffle.
- An upstream issue (#6088, filed 2026-12-17 on 0.20.2 + 12.4.0) describes the owner's complaint exactly. It has no response.

**WangFin's shuffle:**
1. **Pool:** every non-missing episode of the show, or of the season when shuffling a season. **Specials (season 0) are left out** [Claude's call]. There is no 150 cap.
2. **Data:** fetch the pool with the profile's own token, including per-episode user data (`GET /Shows/{seriesId}/Episodes?isMissing=false&userId=…`, no `sortBy`, no `limit`). This returns `LastPlayedDate`, `PlayCount` and `Played`.
3. **Weight per episode:** let `d` be the days since `LastPlayedDate`.
   - Never played, or no date: weight **1.0**.
   - Otherwise: **max(0.02, 1 − e^(−d/30))**.
   - Examples: watched yesterday ≈ 0.03; a week ago ≈ 0.21; a month ago ≈ 0.63; three months ago ≈ 0.95.
   - So recent episodes sink to the back, and long-unseen ones are as likely as unwatched ones. Nothing is ever impossible.
4. **Order:** a weighted random permutation with no repeats. Give each episode the key `u^(1/w)`, where `u` comes from `SecureRandom`, freshly seeded on every press, and sort by key, highest first.
5. **Queue:** play that order. Upstream's `PlaybackLauncher` re-shuffles every shuffle uniformly, which would erase the weighting. WangFin must bypass it **for its own shuffle only**.
6. **Remembering the shuffle [Claude's call]:**
   - When a shuffle starts, save its order for that profile and show. Use the profile's Jellyfin display preferences (`/DisplayPreferences/wangfin-shuffle?client=wangfin`, custom prefs), so both TVs share it.
   - **What continues the shuffle:**
     - Playing the shuffle's *current* episode again (the one that was playing when you stopped), or its *next* episode as shown in WangFin's Next Up row, from anywhere: Continue Watching, the Shield's Watch Next card, the Next Up row, or the episode's details page.
     - When that episode ends, the in-player "next up" screen and autoplay go to the next episode **in the shuffle**.
     - While a shuffle is active, the show's card in WangFin's Next Up row shows the shuffle's next episode, not the next one in order.
   - **What ends the shuffle:**
     - Deliberately playing any *other* episode of that show (not the shuffle's current or next one), for example from the season list. That means "I want this one", and playback goes on in order from there.
     - Pressing Play (in order) on the show's page.
     - Pressing Shuffle again, which starts a fresh shuffle.
   - The saved order expires after 7 days, or when the shuffle runs out.
   - Display-preference writes replace the whole set for that id and client, so the last writer wins. The code must tolerate losing a write.
   - This means WangFin's `PlaybackHelper` also sees ordinary (non-shuffle) episode plays. It looks each one up against the active shuffle and passes it through unchanged when there's no match.

**Where it hooks:**
- Bind WangFin's own `PlaybackHelper` in `wangfinModule`. It handles `shuffle=true` for SERIES and SEASON, from both the details-page button and the card Menu or Play-key popup (`getItemsToPlay` and `retrieveAndPlay`). It handles episode plays that belong to an active shuffle (step 6), and passes everything else to upstream's `SdkPlaybackHelper`.
- Hook the in-player next-episode step (the legacy player's queue and its Next Up screen), so that a shuffle continued from a single-episode resume goes on in shuffle order.
- Add one hook at the `PlaybackLauncher` re-shuffle.
- Don't depend on `playback/core`'s `ShuffleOrderIndexProvider`, which has known index bugs.

**Known quirks to live with:**
- `PlayCount` goes up on every playback start, even ones abandoned seconds in, which is why the weight doesn't use it.
- Re-watching an already-played episode updates `LastPlayedDate` only once a progress or stop report carries a position above 0. With the server's minimum resume percentage now 0 (§8.10), that means after the first progress report. Before the change it took the first 5%.
- Marking a whole season "played" stamps today's date on every episode in it. The shuffle then treats them as just watched for a while.
- On the shared admin profile, either person's viewing pushes an episode away for both. This is intended, since they watch together.

**Out of scope:** a shuffle started from a phone and cast to the Shield. Upstream hard-codes no shuffle on that path.

### 8.2 Home (only things you can play right now) **[Owner: layout B. Claude's call: the rows]**

Home matches mockup B (`docs/superpowers/mockups/home-layout-b.png`; titles and art there are placeholders):
- the WangFin top bar: logo, Home, Discover, Shows, Movies, Search, and the profile picture
- a large "Picked for you" title from the library, with Play, Shuffle (for shows) and More info
- rows

Everything on Home plays immediately. Nothing on Home needs a request.

**Rows, in order:**
1. **Continue watching** (upstream's resume row). With the §8.10 setting it includes anything started, and it gains the "Remove from Continue Watching" action.
2. **Next up**: upstream's data, except that a show with an active WangFin shuffle shows the shuffle's next episode (§8.1).
3. **Picked for you:** library titles the profile hasn't finished, ranked by the recommendation engine (§8.4).
4. **Because you watched _X_:** one or two rows of library titles similar to things the profile recently finished.
5. **Haven't started yet:** unwatched library shows and movies that match the profile's taste.
6. **Comfort rewatches:** titles the profile finished and liked a long time ago.
7. **Recently added** (upstream's).
8. **My Media:** the library tiles (Movies, TV Shows, Collections), so collections (box sets), favorites and playlists stay reachable.

**WangFin composes Home itself [Claude's call]:**
- WangFin builds this row list in its own code, instead of the home sections stored on the server. Those are shared with jellyfin-web, so WangFin doesn't change them.
- One hook in `HomeRowsFragment.kt` hands row building to WangFin. Appending after upstream's rows can't produce this order.
- The Shows and Movies buttons in the top bar open those libraries.

**If the WangFin service is down or slow** (no answer within ~1.5 s): Home shows only the rows that don't need it (1, 2, 7 and 8) and quietly retries later. Home must never show an error or block on the service.

**Implementation notes from the research:**
- Home is a Leanback `RowsSupportFragment` (`HomeRowsFragment`) inside a Compose screen. New rows are `HomeFragmentRow` classes in WangFin's files. Upstream's resume, latest and library-tile rows are reused as they are. The Next Up row wraps upstream's query and swaps in shuffle episodes.
- Don't add values to `HomeSectionType`: that list is shared with jellyfin-web through the server's display preferences.
- Upstream re-runs `Retrieve()` on every row when watch data changes. A row built from a static list **duplicates its cards** each time, so WangFin rows must clear before re-adding, or use their own adapter.

### 8.3 Discover and requests **[Owner: separate tab, Request button, auto-approve for every profile. Claude's call: the rows and the mechanics]**

A **Discover** tab sits next to Home in the top bar. It is a new screen in WangFin's own files: its own fragment and destination, with one hook in `MainToolbar.kt`. It can be built in Compose with the app's existing `ui/base` components.

**Rows:**
1. **For you:** not-owned titles ranked for this profile (§8.4).
2. **Because you watched _X_:** not-owned titles similar to the profile's recent favorites.
3. **Trending this week.**
4. **Coming soon.**
5. **Your requests:** this profile's requests and their status (requested, downloading, available). An available title plays directly.

**Every tile:**
- Shows its status.
- Pressing OK opens a details page with **Request** (or Play, if it has become available) and "Not interested", which hides it for this profile.

**Search finds things you don't have yet [Owner: in the existing Search]:**
- WangFin's Search shows two groups of results:
  - **In your library:** upstream's results, which play right away.
  - **Not in your library:** from Seerr's search through the service (`GET /v1/search?q=…`), each with its status and a **Request** button. Results that are already available are left out of this group.
- Voice search on the Shield goes to the same screen.
- This needs one more hook, in upstream's search screen.
- If the service is down, Search shows library results only.

**Requests:**
- The service files the request in Seerr, credited to the profile.
- Mechanism: the Seerr API key with `userId` set to the profile's Seerr user id in the request body. This field is in Seerr's documented API, unlike the undocumented `X-API-User` header.
- Because the API key acts as an admin, the request is created approved, which matches the owner's decision. The profile's Seerr account also has AUTO_APPROVE, so it behaves the same either way.
- Movies request the movie. Shows request **all seasons** [Claude's call]. Seerr's "all" leaves out specials and seasons already available or requested.
- Handle Seerr's distinct outcomes: 201 created; 202 nothing left to request; 403 not allowed; 409 already requested.
- **Guardrails [Owner: confirm big ones, plus undo. Claude's call: the thresholds]:**
  - Movies and short shows request on one press.
  - A **long show** (more than 3 seasons or more than 40 episodes, from Seerr's title details) first shows a confirm screen with its season and episode counts.
  - After **any** request, an **Undo** button stays on screen for about 10 seconds.
    - Undo cancels **only what that request added**: the new Seerr request, plus the movie, show or seasons it newly added to Radarr or Sonarr, together with anything those downloaded.
    - It never touches files, seasons or titles that were already in the library, or that another request (from any profile) also asked for. If it can't tell, it cancels the request and leaves the media alone.
    - The builder must check which Seerr API calls do that cleanly at 3.5.2, because requests are auto-approved and the download may already have started.
    - If Undo can't fully clean up, say so on screen. Never fail silently.

**Linking Seerr accounts:**
- The service finds a profile's Seerr user by its Jellyfin user id.
- If a profile has no Seerr account, the service creates one through Seerr's "import from Jellyfin" with REQUEST + AUTO_APPROVE (permissions 160). [Claude's call, following the owner's auto-approve decision]

**If the service is down:** Discover shows a plain "Discover isn't available right now" message. Home and Search fall back as described above. Playback is never affected.

### 8.4 The recommendation engine (in the service) **[Owner: personalized per profile, works for any profile. Claude's call: the approach]**

Stock building blocks are not enough on their own:
- Seerr has **no** per-user "for you" feature, only trending/popular/upcoming lists and per-title recommendations and similar titles.
- Jellyfin's built-in suggestions are mostly random or movie-only.

So the engine is WangFin's own, deliberately simple and explainable. **Version 1:**

- **Inputs per profile:**
  - From Jellyfin (one `/Items` call): every movie, series and episode, with that profile's watch data (`Played`, `PlayCount`, `LastPlayedDate`, favorites and likes) and metadata (TMDB id, genres, tags, studios, people, year, community rating).
  - The profile's onboarding picks (§8.4, "New profiles") and its likes, favorites and "not interested" choices (§8.3).
- **What "liked" means [Claude's call]:** Jellyfin's own Favorite (the heart already on every details page) and its like/dislike rating. WangFin adds **no** new thumbs buttons to in-library pages, because that would need a hook into upstream's large `FullDetailsFragment`. "Not interested" exists only on Discover's own pages.
- **"Engaged" titles:**
  - A movie the profile finished.
  - A show where the profile has watched at least 3 episodes or finished one.
  - Each is weighted by how recent it is (60-day half-life) and how much of it was watched.
- **Taste profile:** weighted genres, keywords, studios and people across engaged titles, plus onboarding picks.
- **Candidates:**
  - For Home: library titles not finished.
  - For "comfort rewatches": titles finished long ago.
  - For Discover: Seerr's per-title `recommendations` and `similar` lists for the profile's top ~15 engaged titles, plus trending and upcoming. Drop anything available, partially available or already requested (Seerr's `mediaInfo.status`), and anything the profile marked "not interested".
- **Score:**
  - similarity to the taste profile
  - how many of the profile's titles independently suggested it
  - a quality prior (TMDB rating, shrunk toward the mean when it has few votes)
  - a small freshness bonus
- **Results:**
  - Rows are **diversified** so they aren't all one genre.
  - Each pick carries a short reason ("Because you watched _X_").
- **New profiles (cold start):**
  - The first time a profile opens WangFin, it asks it to **pick a few titles or genres it likes**, using posters from the library and trending.
  - Those picks act as engaged titles.
  - Until then, Discover leans on trending and popular titles, and Home on recently added and highly rated titles.
- **Freshness:** results are cached per profile and recomputed when they are older than ~15 minutes, or after that profile finishes something.

The builder may improve on this, as long as it stays explainable, works for a profile with no history, and meets the speed target in §7.2.

### 8.5 Profiles and switching **[Owner: "incredibly quick and easy". Claude's call: the design]**

**What research found:**
- The stock server (12.4) handles this well. The app stores one access token per profile; tokens never expire; and signing in as one profile doesn't sign another out, because the app gives each profile its own device id.
- The official app's switch is slow because it sends you back through the whole sign-in screen: about 5+ presses and two full-screen reloads.

**WangFin:**
- **"Who's watching?" when WangFin opens [Claude's call: when]:**
  - It appears when WangFin starts fresh, and whenever WangFin comes back to the front after the Shield went to sleep or after 30 minutes or more in the background.
  - Otherwise you land back exactly where you were.
  - On a Shield the app process stays alive for days, so "only on a fresh start" would almost never show it.
  - A row of faces in a **fixed order**: first the order set in WangFin's settings (by default `<admin-profile>`, `<partner-profile>`, `<friend-profile>`), then any other profiles signed in on that TV, alphabetically. The nightly gate's test profile never appears.
  - The profile used last on that TV is already focused, so one OK press continues.
  - Faces come from Jellyfin's `/UserImage`, which needs no sign-in. A profile without a picture gets a colored initial.
- **Switching at any time:**
  - The profile picture in the top bar (Home, Discover, Search) opens the same picker as an overlay. From any other screen, Back returns to Home first.
  - WangFin doesn't hijack a remote button for this. Every button already has a job in upstream's screens, and a global key hook would touch many upstream files.
  - Choosing a profile swaps to its stored token and rebuilds the main screen, never going back through the startup screens.
  - Rebuild the whole main screen, not just Home, because upstream has a history of state leaking across user switches.
  - **Target:** under 1.5 s from choosing to a usable Home on the Shield. Measure it (§8.8).
- **No PIN or password on switching** (household use).
- **Signing each profile in, once per TV:**
  - Use Quick Connect: the TV shows a 6-digit code, and the person approves it from their phone. A password also works.
  - After that, switching never asks again.
- **Error handling:**
  - Upstream turns a *timeout* into "please sign in". WangFin must tell the two apart: a slow or unreachable server shows "Can't reach the server", and only a real 401 or 403 shows "Sign in again (Quick Connect)".
  - Don't record a failed switch as the "last user".
- **Keep profiles separate during a switch:**
  - Upstream rebinds one shared API client on every switch.
  - Its session switch isn't serialized the way session restore is.
  - Signing out doesn't clear the client's token.
  - Some row loads run on process-wide coroutines that outlive the screen.
  - So WangFin's switch must: serialize switches; clear the client's credentials on sign-out or a failed switch; and cancel or discard every in-flight, user-bound request when the profile changes, except pending playback reports, which are flushed under their own profile's token (§8.10). Otherwise one profile's data could land on another's screen.
  - Test this with rapid repeated switches and delayed server responses.
- **Security hygiene:** upstream's backup rules include the token file `authentication_store.json` despite a comment saying they don't. WangFin overrides both backup resources in its own source set to exclude it from Android backups.
- **Which profiles appear:** the ones signed in on that TV, except the test profile. Unused accounts on the server aren't signed in on WangFin, so they don't appear. [Claude's call]

### 8.6 Seeking **[Owner: tap = 5 s; holding accelerates; ~3 minutes to the end is unacceptable. Claude's call: the curve]**

- **A tap** of right or left moves **5 seconds**, even when the controls are hidden. The controls appear as it happens. Today the first press only reveals the controls.
- **Holding** right or left starts a **scrub**:
  - The position marker moves, and the trickplay thumbnail shows where you'd land.
  - The speed ramps up the longer you hold. **About 5 seconds of holding crosses a 2-hour movie**, and the ramp scales with the runtime, so a 22-minute episode ramps more gently.
  - **Releasing** stops the marker exactly where it is and performs **one** seek to that spot. The player isn't asked to seek at every step along the way, which matters most when the server is transcoding.
  - A tap right after releasing fine-tunes by 5 s.
- **The media fast-forward and rewind buttons** on the Shield remote behave exactly like holding right and left. [Claude's call]
- **Starting curve** (builder may tune it, keeping the 5-second figure):
  - Distance covered = runtime × (t / 5 s)³, where t is the time held so far (measured as event time minus key-down time).
  - For a 2-hour movie that's about 1 minute after 1 s of holding, 8 minutes after 2 s, 26 minutes after 3 s, and the whole movie after 5 s.
  - Give it a floor so a short episode still moves at least ~10 s in the first second.
  - Base the curve on elapsed time, never on the key-repeat count. The repeat rate on the Shield is unknown and can be changed in system settings.
- **Pause state:** if playback was paused before the scrub, it stays paused after the seek. Upstream's `PlaybackController.seek()` always resumes, which WangFin fixes. [Claude's call]

**What research found** (app v0.20.2; `master` is identical in every seek-related file):
- **Which player:** the default, "legacy" video player is built on androidx.leanback 1.2.0. The newer "rewrite" player (`playback_new`) is off by default and hidden in release builds. **WangFin ships with the legacy player only, and hides the rewrite-player option.** [Claude's call: one player to perfect and to test]
- **Why holding is linear today:**
  - With the overlay hidden, the first D-pad press only reveals the controls.
  - After that, every key-down *and every auto-repeat* moves the scrub marker one fixed step of `skipForwardLength`, with trickplay shown and playback paused.
  - Releasing does **not** seek. Only OK commits, and Back cancels.
  - The media fast-forward and rewind keys add one skip per event and seek once, 800 ms after the last one.
- **Where the tap length comes from:** `skipForwardLength` and `skipBackLength` (defaults 30 s and 10 s) are stored **on the server** in display preferences `usersettings` / client `emby`, which jellyfin-web shares. **Don't change those.** Hard-code WangFin's 5 s tap in WangFin's code, so the web client is unaffected.
- **What already works:** the leanback scrub already does "preview with trickplay, then one seek". WangFin keeps that and adds acceleration plus a commit on release.
- **Why one seek per gesture matters:**
  - Direct play seeks are cheap HTTP range reads.
  - On a **transcode**, a seek more than 24 s ahead, or any seek backward, kills ffmpeg on the server and starts a new one. Many seeks per second would thrash it.

**Hook design** (smallest footprint; matches what prior-art forks do):
1. **A new WangFin class** for the gesture: tap vs hold, the curve, and the target position.
   - It is pure logic with unit tests.
   - Anchor its 5 s grid at the current playback position.
2. **A short hook at the top** of `CustomPlaybackOverlayFragment`'s key-intercept listener.
   - It takes D-pad left and right, plus fast-forward and rewind, when the item can seek and no guide, popup or skip overlay is showing.
   - It takes them when the overlay is hidden or the progress bar has focus.
   - A hold that started on another control is passed through untouched.
3. **The scrub UI:** drive leanback's existing scrub preview, including trickplay.
   - Set the controls row position so leanback's own single step lands on the target. BetterJelly's position-injection technique does this.
   - Throttle trickplay thumbnail requests during fast movement (~10 Hz), because each one decodes a full tile sheet.
4. **Commit exactly once** on release, through leanback's own `stopSeek(false)` path: a synthesized OK key-up, **never** followed by Back. A synthesized Back raced ahead of OK in another fork and cancelled seeks.
5. **Add a retry guard.** `PlaybackController.seek()` silently drops a seek while the previous one is still buffering, because of its private `wasSeeking` flag. That needs a small accessor in upstream code.

The estimated upstream footprint is about 20–40 changed lines in 3–4 files.

**Prior art, all GPL-2.0, so code may be borrowed with notices:**
- BetterJelly (`onurmom365/betterjelly-androidtv` v1.0.5, based on v0.19.10): `DpadSeekKeyHandler`, `DpadSeekNavigator` and `DpadSeekCommitter`. Its hold is linear; replace that with the curve above.
- Upstream PR #5913 ("smart skip", open): escalating skips.
- Wholphin v1.1.2: acceleration tiers by title length, plus a trickplay preview with a single debounced seek.

**Re-check on every rebase:** this relies on leanback 1.2.0's internal stepping from the row's current position. Re-verify it whenever upstream bumps leanback; 1.3.0 alphas exist.

**Playback safety:** the device gate runs tap and hold seeks on every test file and checks the landing position (§8.9).

### 8.7 Branding **[Owner: name "WangFin", logo direction B "for now"]**

- **App name:** "WangFin" (capital W and F) everywhere the app names itself.
  - Of the 17 English strings that say "Jellyfin", 9 name the app itself and are overridden. Examples are "Welcome to Jellyfin!" and the "Search Jellyfin" hint in Android TV search; the list is in plan 1.
  - The rest name the Jellyfin *server* or other Jellyfin apps, so they stay as they are.
  - The `values-en-rGB` translations of the overridden strings are overridden too.
  - Some names are hard-coded in Kotlin rather than in resources. Plan 3 changes them through hooks:
    - the startup caption `jellyfin-androidtv <version>`;
    - the "Jellyfin app version" heading and caption in Settings;
    - the client name `Jellyfin for Android TV` that the app reports to the server;
    - the app and repository identifiers in crash reports and device-profile reports.
  - Settings also uses `ic_jellyfin` as the app's own icon (About), so WangFin overrides it with the WangFin mark.
  - Translations are out of scope [Claude's call]. English only.
- **Logo:** direction B, a bold W whose middle stroke shoots up into a teal-to-blue shark fin on a deep-ocean background. It is drawn as:
  - the adaptive launcher icon (with a monochrome layer),
  - the 320×180 Android TV banner,
  - the in-app top-bar logo,
  - the splash screen.
  - Mockup: `docs/superpowers/mockups/logo-concepts.png` (B is the middle one).
  - The final art needs a proper drawing pass. Treat the mockup as the direction, not the finished asset.
- **Mechanics:** all done with same-named resources in WangFin's own source set. No upstream resource file is edited.
- **Jellyfin's branding policy** (updated 2026-12-20):
  - It discourages third-party names containing "fin" (it doesn't forbid them).
  - It asks for a logo that isn't Jellyfin's shape; direction B is a new shape.
  - It allows the Jellyfin logo "as an indication of interoperability". WangFin still overrides `ic_jellyfin`, because the same resource is also the app's own About icon.
  - Builds aren't distributed, but the source is public, so the name is visible on GitHub. The owner chose it knowing the policy discourages (doesn't forbid) such names.
- **Android TV home-screen channels:** WangFin publishes its own. Turn off the official app's channels (its own setting) so the Shield's home screen doesn't show duplicate rows. Keep the official app installed as the fallback. [Claude's call]

### 8.8 "Smoother and more bug-free" **[Owner: the bar. Claude's call: how it's measured]**

**Bug policy:**
- WangFin fixes bugs it hits itself, including in the player, as **small, separate, labeled commits** in the stack.
- When an upstream release fixes the same thing, the WangFin commit is dropped at rebase.
- Nothing is sent upstream.

**Logs:**
- Upstream logs full stream URLs, and transcode URLs carry the access token (`ApiKey=`).
- Its crash reports include logcat by default and upload to the Jellyfin server.
- WangFin redacts `ApiKey=` values and `Authorization` headers before logging, and before crash reports are built.

**Measured on the living room Shield.** At every update the candidate is compared with the previous WangFin build. The official app is measured as a reference only in supervised runs (the first install, §8.9 step 5, and whenever the owner agrees to another), so the nightly gate never plays anything through the official app:
- **cold start**: launch until Home's first row is filled for the same profile. For WangFin that includes the gate pressing OK once on "Who's watching?"; the official app signs that profile in automatically. Measure with `am start -W` plus each app's first-row-filled marker in logcat.
- **profile switch**: choosing a profile until Home is usable;
- **Home load**: until the first row is filled;
- **time to first frame** after pressing Play, per test file;
- **scroll smoothness**: janky frames on Home, from `dumpsys gfxinfo`, compared with the official app's Home. Discover has no official counterpart, so it's measured against the previous WangFin build only;
- **seek**: from the moment the seek is committed until playback resumes at the target. For WangFin that moment is the key release; for the official app it's the OK press that commits its scrub.

**Gate:**
- An update fails if any measure is more than 15% worse than the previous WangFin build. [Claude's call: threshold]
- WangFin should match or beat the official app on all of them, using the latest supervised reference. Falling more than 15% behind the official app on any measure doesn't block an update, because the older WangFin build is just as slow. It is reported on Telegram and becomes the next priority fix.

### 8.9 The device gate (nightly, living room Shield) **[Claude's call, satisfying the owner's anti-goal]**

1. **Only when idle**, judged by all of these together:
   - The Shield is asleep with its display off (`dumpsys power`: `mWakefulness=Asleep`, `Display Power: state=OFF`).
   - No app has a playing audio track (`dumpsys audio`: no `AudioPlaybackConfiguration … state:started`).
   - The focused window isn't a player (`dumpsys window` `mCurrentFocus`).
   - No other app's media session is PLAYING or BUFFERING (`dumpsys media_session`).
     - The legacy video player publishes **no** media session, so this doesn't cover WangFin or the Jellyfin app.
     - An `org.jellyfin` session listed there is not evidence either way.
   - Jellyfin's `/Sessions` shows nothing playing on that device.
   - Parse these dumps defensively; their format isn't a stable API.
   - Run during the household's night, in a quiet window that avoids the media server's own overnight jobs: upgrades, the image auto-updater, library scans and the subtitle pipeline. The exact window is in `local/household.md`. Pre-flight check: nothing is playing, and no transcode or heavy media job is running. [Claude's call]
   - **If someone starts using the Shield during a run** (a remote key press the gate didn't send, or another app in front), stop immediately. Don't kill the app to roll back. If the candidate build is installed, roll back to the known-good build at the next idle moment (re-checked every 10 minutes) and send a Telegram message. Never interrupting viewing outranks a few hours of an untested build that already passed the build and unit checks. [Claude's call]
2. **Don't wake the TV:**
   - Before anything else, read `hdmi_one_touch_play_enabled` and `hdmi_control_auto_wakeup_enabled`. If either is 1, **skip the night** and say so on Telegram.
   - Never change CEC or IR settings.
   - Whether the TV switches input by itself when it sees a signal can't be read from the Shield. The first, supervised run confirms it (step 5).
3. **Silent:** the test plays through WangFin with the **app's own player volume at 0**. Don't touch system or TV volume.
4. **Playback suite:**
   - A fixed list of real library items covering every kind of file the library has (§6):
     - 4K HDR10 HEVC Main10
     - HDR10+
     - 1080p HEVC Main10
     - 1080p and 720p H.264
     - AV1 (likely transcoded or software-decoded, so the riskiest)
     - VC-1, MPEG-2, MPEG-4 ASP, and the one AVI
     - 7.1, TrueHD, DTS-HD, and EAC3 Atmos audio
     - anime with two audio tracks
     - subtitles on
     - one forced server transcode
   - For each: start playback; confirm the first frame renders; play ~20 s with no player error; do a 5 s tap seek and a hold-scrub seek and confirm the landing positions; stop.
   - Then run the smoothness measurements (§8.8).
   - Over many nights, rotate through the rest of the library, and always include any file that has failed before.
   - **How playback is driven (from research):**
     - Neither the official app nor WangFin needs a special test hook to start playback. Jellyfin's own remote control does it: `POST /Sessions/{id}/Playing?playCommand=PlayNow&itemIds=…&startPositionTicks=…`, `/Playing/Seek`, `/Playing/Stop`, and `/Command` for switching audio and subtitle tracks.
     - The app obeys only while it's in the foreground and connected. Launch it first (`am start`), then wait until `/Sessions` shows the device with `SupportsRemoteControl=true` and the version of the build under test.
     - The server returns 204 even when nothing was delivered, so confirm `NowPlayingItem` afterwards and never trust the status code.
     - Remote Pause, Unpause and PlayPause all *toggle*, so track the pause state yourself.
     - Hold-seeks and taps are real remote key presses, sent with `adb shell input keyevent` plus long-press events. That exercises WangFin's actual seek code.
     - WangFin may add a test-only entry point if it helps, for example to report per-run results or to switch to the test profile. If it does, guard it with `android:permission="android.permission.DUMP"`: the adb shell holds that permission and ordinary apps don't. Never use an unguarded exported component.
   - **How pass or fail is decided (from research):**
     - Turn on the app's own Developer setting "Enable debugging" once per Shield, in WangFin and, for supervised reference runs, in the official app too. It survives `install -r`. Media3's `EventLogger` then logs `renderedFirstFrame`, dropped frames, decoder names, audio underruns and player failures.
     - Stream logcat during each test (`adb logcat -v epoch`).
     - **Fail on any of:**
       - Media3's stable-tag errors: "Playback error", "Recoverable renderer error", "Video codec error", "Audio codec error", "Audio sink error", "Failed to initialize decoder".
       - The app's own error messages, matched **by text**, because release builds obfuscate its log tags: "Player error encountered - retrying", "Playback error -", "Error trying to seek transcoded stream".
       - Any crash or ANR.
       - No first frame within the deadline, which catches the silent spinner.
       - A play method **worse** than that file's baseline (`/Sessions` `PlayState.PlayMethod`, best to worst: DirectPlay, DirectStream, Transcode). The legacy player silently retries a failed direct play as a transcode, so "it played" alone proves nothing. A *better* play method than the baseline is reported, not failed, and becomes the new baseline.
     - **Regressions only:** each night, run the same suite on the known-good build and on the candidate. [Claude's call]
       - A build fails where a file passed on known-good and fails on the candidate.
       - It also fails where a file that already fails on known-good (the AV1 files may) fails **worse** on the candidate. Worse means a more severe class: a crash or ANR is worse than a player error, which is worse than a fallback to transcode. Otherwise, files that fail the same way on both builds are reported in the Telegram message, not blocking.
       - **The night must be valid:** if the known-good build fails a file it passed on the previous night, or fails one of its known-problem files in a more severe class than before, the server or network is probably at fault. The night is then inconclusive, nothing is judged or shipped, and it's retried the next night.
     - A build that fails is retried once the next night, to rule out a flaky night (the server busy, Wi-Fi). If it fails again, it's rejected until a new upstream tag or WangFin commit arrives.
     - Record the baseline from the current known-good build **under the same night-time conditions**. With the TV off, the Shield may see different audio capabilities over HDMI, so daytime results aren't comparable.
     - Re-check the matched message texts on every rebase. An upstream wording change would silently disable a matcher.
   - **A dedicated test profile:** test playback changes the account's play counts, last-played dates, resume points and remembered audio and subtitle choices. So the gate plays as a dedicated Jellyfin test user, not as a real profile, and switches the TV back to the last real profile afterwards. The test user is hidden from WangFin's "Who's watching?". It must be created on the server (see §10; the owner approved it).
   - **Server access for the gate:**
     - The idle check must see every profile's sessions on that Shield, and the gate drives the test user's session.
     - So the build host holds **one dedicated Jellyfin API key for the gate**, named so it can be revoked on its own, stored readable only by the owner (`systemd-creds` or 0600).
     - This is an exception to "admin keys only on the media server", chosen so the gate doesn't depend on the WangFin service. [Claude's call]
   - **Secrets in logs:** logcat from transcoded sessions contains access tokens (`ApiKey=` in stream URLs). Redact them before storing logs, and keep the gate's log archive private.
5. **The very first install** has no earlier WangFin build to compare against. [Claude's call]
   - Before this gate exists (plan 6), WangFin is installed by hand (plan 1): the owner checks playback, and a downgrade or rollback is proven there.
   - The first *gate* run then follows this step.
   - It happens during the day, with the owner at home.
   - The suite runs with the official app on the same Shield as the reference for **playback**: first frame, errors and play method.
   - The **seek checks** can't be compared with the official app, which only commits a scrub when you press OK. They're judged on their own terms: a tap lands within ±1 s of its 5 s target, and a hold-scrub lands within ±1 s of where the marker stopped. The same absolute rule applies on every later night.
   - The owner tries it out before anything is automatic.
   - If it fails, WangFin goes back to the last hand-installed build, using the rollback route proven in plan 1. It is never uninstalled, which would erase its profiles and settings. The official app stays there as the fallback either way.
   - This first run also confirms that the TV stays off and silent, and proves that a downgrade works (step 6).
6. **Installing and rolling back:**
   - Keep every deployed APK and its sha256 on the build host.
   - Install with `adb install -r` only after the idle check, because a replacing install kills the running app.
   - **Roll back** on any failure: reinstall the previous known-good APK on the living room Shield at its next idle moment, and send a Telegram message. The bedroom never gets the build.
   - AOSP Android 11 lets an adb-shell install downgrade a release app and keep its data with `adb install -r -d`. It also offers `adb install --enable-rollback` plus `pm rollback-app`. Both are verified only in AOSP source, not on NVIDIA's firmware. **Prove one of them once on the living room Shield** before relying on it (during the first install, step 5).
   - Never let a build go out without an explicit version, or it gets versionCode 1 and fails as a downgrade.
7. **Limits:** the gate is a regression filter, not proof. It can't see:
   - whether the picture is actually right (colors, HDR switching on, corruption after the first frame),
   - real audio output (passthrough format, lip sync),
   - whether subtitles really appear on screen on time,
   - problems an hour into a file, or in files it didn't sample.
   The owner's day-to-day use remains the final test. WangFin should make reporting easy (§11).

### 8.10 Continue Watching catches everything **[Owner: the goal and the server-setting approach. Claude's call: the details]**

**Why it fails today** (verified in `jellyfin@v12.4`, `UserDataManager.UpdatePlayState`):
- The server zeroes any reported position below `MinResumePct` percent of the runtime. The default is 5, which is about the first minute of a 22-minute episode.
- So an episode exited a few seconds in is saved as "not started" and never reaches Continue Watching, in any app.

**The fix [Owner]:**
- Set the server's `MinResumePct` to **0**, in the dashboard under Playback, Resume. A position above 0 is then always kept.
- `MaxResumePct` (90) and `MinResumeDurationSeconds` (300) stay as they are.
- This is a server setting, not a code change, so it works in every app: WangFin, the official app, and the phone, iPad and web clients. **Done 2026-12-20.**
- **Side effect on very short items:** for anything shorter than `MinResumeDurationSeconds` (5 minutes), any progress now marks it *played* instead of being ignored. That covers short extras or specials, if the library has any. Lowering `MinResumeDurationSeconds` would avoid it; that's the owner's call.

**What WangFin adds [Claude's call]:**
- **Report progress early.** The server keeps a resume position only from progress and stop reports, not from the start report. So WangFin sends its first progress report within a couple of seconds of the first frame, and a stop report with the real position whenever the player closes (Back, Home, a new item).
  - Send all playback reports **in order through a single queue**, across session changes too: replaying, moving to the next episode, or a stream change. So a session's stop report always lands before the next session's start, and no progress report is ever sent after its session's stop report.
  - Each queued report carries the token of the profile that was watching and is sent with it, never with whatever profile the shared API client holds later.
  - A profile switch (§8.5) **flushes** pending playback reports, with a short time limit, instead of cancelling them. They are the one exception to "cancel in-flight user-bound requests on a switch". Upstream's reporting helper sends them concurrently, so a delayed progress report could overwrite the final stop position, or revive a session that has already stopped.
  - If the app process is killed abruptly, the last few seconds since the previous report can be lost. If it's killed before the *first* progress report has arrived, the episode may not appear at all. That's why the first report comes so early. Accept this small window.
- **A "Remove from Continue Watching" action** on Continue Watching cards. Accidental two-second plays now show up too, in every app.
  - It must clear only the resume position, without touching `LastPlayedDate` or `PlayCount`, which the shuffle depends on (§8.1).
  - It goes through the same playback-report queue, after any pending reports for that item, so a late stop report can't bring the position back.
  - The builder picks the server API call that does exactly that. Marking an item unplayed is **not** acceptable, because it also resets the play count and the last-played date.
- **Effect on shuffle:** an *unplayed* episode already gets a `LastPlayedDate` when playback starts (§8.1). The new setting additionally stamps one when you briefly **re-watch** an already-played episode, so the shuffle pushes it back for a while. That is consistent with anti-recency, and the episode is still one press away in Continue Watching.
- **Make sure it appears on Home:** upstream drops the resume row when it's empty, and refreshes only rows that already exist. So WangFin's Home composition (§8.2) must re-check Continue Watching when Home comes back from the player. Because the stop report is asynchronous, it re-checks again when the server's watch-data change notice (`UserDataChanged` over the websocket) arrives, and adds the row if it's missing. Otherwise a title started from an empty Continue Watching wouldn't appear until Home is rebuilt.

## 9. Data WangFin stores

- **On each Shield:** upstream's stored profile tokens (excluded from backups, §8.5) and app settings.
- **On the Jellyfin server, per profile,** in display preferences under client `wangfin`: the active shuffle order per show (§8.1). This is stock server storage; no server change.
- **In the WangFin service's SQLite on the media server:** onboarding picks, feedback (like, dislike, not interested), cached recommendations, and the mapping from Jellyfin profile to Seerr user.
- **Secrets:**
  - The service's Jellyfin and Seerr API keys live only in the media server's untracked `.env`.
  - The gate's own Jellyfin API key lives on the build host (§8.9).
  - The WangFin signing keystore lives on the build host outside the repository (e.g. `~/.local/share/wangfin/`, 0600). Its passwords are in a `0600` file next to it (`signing.env`), so the unattended timer can read them. systemd 255 on the build host has no per-user `systemd-creds`.
  - None of these go in any repository or on a Shield.

## 10. Setup outside the code

- **Authorize the build host for ADB on both Shields.** The owner accepts a prompt on each TV. Do it in one go when the owner is home, together with re-accepting the media server's key on the bedroom Shield. **[Owner agreed]**
- **Install on the build host:** the Android SDK (platform 37, build-tools ≥ 36) and platform-tools (`adb`).
- **Create the WangFin signing keystore** and back it up in the owner's **Bitwarden** vault **[Owner]**: the keystore file (as an attachment, or base64 text in a secure note) plus its two passwords. The owner saves it; the build host never holds Bitwarden credentials. Test restoring the backup **before the first install**, because the key can never change.
- **Match each TV's app settings.** WangFin is a fresh install with upstream defaults; it can't read the official app's settings. Right after the first WangFin install on each Shield, and before any baseline testing, compare the official app's settings screens by hand, for example max bitrate (matters for the bedroom's 2.4 GHz Wi-Fi), audio output and passthrough, refresh-rate switching, subtitles and Next Up, and set WangFin the same way.
- **Create the WangFin service container** on the media server with the two API keys in `.env` (coordinated with the media server's admin session, which follows the rules in §6).
- **Sign each profile in to WangFin once on each TV,** using Quick Connect from the person's phone.
- **The friend:** create the Jellyfin user `<friend-profile>` and its Seerr account (REQUEST + AUTO_APPROVE) **when the owner says so**. Not yet.
- **A test profile for the nightly gate (§8.9):** a dedicated Jellyfin user that can see both libraries, is hidden from login screens, and has no Seerr account. It must be created on the server. **[Owner approved]** The service must never auto-create a Seerr account for it.
- **One-time checks on the living room Shield:**
  - Turn on the "Enable debugging" developer setting in WangFin, and in the official app for the supervised reference runs.
  - Confirm the Shield doesn't suppress debug logging (`getprop | grep log.tag`).
  - Prove that a downgrade or rollback works (§8.9 steps 5–6).
  - Record the decoder names and play methods as the baseline.
- **Turn off the official app's Android TV home channels** on both Shields.

## 11. Risks and unknowns

- **Minor upstream releases** (hundreds of files, roughly once or twice a year) will sometimes break the rebase or the build. The pipeline then ships nothing and alerts. Someone (the owner, or a Claude session under the owner's normal review rules) has to fix the stack.
- **Upstream's SDK jump** (PR #5948) will rename SDK calls WangFin uses. Expect one manual fix when it lands.
- **Watchtower may pull a major Jellyfin release** unattended. That can break the official app as much as WangFin. The gate catches playback failures but can't prevent a server change.
- **The bedroom's 2.4 GHz Wi-Fi** limits bitrate. 4K HDR files may need server transcoding there. That is existing behavior, not WangFin's.
- **The few AV1 files:** the Shield has no AV1 hardware decoding, and the media server's GPU can't decode AV1 either. They may play poorly. That is existing behavior; the gate will surface it.
- **Watch-data quirks** affect shuffle and recommendations (§8.1).
- **Rollbacks across data changes:** rolling back to an older build is safe only if the newer build didn't migrate on-device data to a format the older one rejects. Upstream's sign-in store, for example, refuses unknown schema versions, so profiles would need signing in again.
  - The pipeline (plan 6) checks each upstream update for such changes: a version bump in `AuthenticationStore`, or new database or preference migrations. When it finds one, it holds the update and asks the owner on Telegram before installing.
  - Recovery after such a rollback is signing in again with Quick Connect.
- **A rollback point can silently fail to exist:** if downgrades are refused and Android didn't enable a rollback for an upgrade, that device has no way back. The pipeline then stops upgrading that device and alerts the owner. Recovery is a reinstall, which loses WangFin's on-device data (sign-ins and settings).
- **Back up the server's configuration** before WangFin starts writing per-profile state there (§9). That's not WangFin's job, but WangFin depends on it.
- **GPL-2.0:** the public repository distributes the source, so it stays GPL-2.0 with upstream's `LICENSE`, and modified upstream files are marked (§7.1). Built APKs are not published. Code may be borrowed only from GPL-2.0 or MIT projects. Wholphin's Suggestions row is GPL-2.0, and Seerr's API spec and SuggestArr are MIT. GPL-3.0 and AGPL projects are ideas only.
- **Upstream defects found by static review** (Codex, 2026-12-20). Not verified on a device. Fix them as WangFin patches if they bite, especially since playback errors are the top anti-goal:
  - A stale playback start can apply to the next item: a slow media-segment or stream request for the previous episode finishes after next-episode or stop, in `PlaybackController` and `PlaybackControllerHelper.applyMediaSegments`.
  - A subtitle stream whose delivery method is missing becomes `DROP` (since `v0.20.2`'s #6019 fix). With forced burn-in on during a transcode, that can restart playback repeatedly.
  - A media-source response with no source still hits a null-pointer error in `PlaybackController.startItem`.
- **Reporting problems [Claude's call]:** upstream's crash reports already upload to the owner's own Jellyfin server. WangFin keeps that. Jellyfin keeps those logs only 3 days, though, so the pipeline should copy any new crash report to the build host nightly.

## 12. Left to the builder

- Libraries and frameworks: the service framework, the HTTP client and JSON in the app (kotlinx-serialization recommended because of R8), and the build container vs host SDK.
- Exact visual design within mockup B and logo B, focus behavior, and animations.
- The service's port, schema and caching details, within the targets above.
- The device gate's implementation, within §8.9: how test items are chosen (by item id; the list stays in the local-only `local/` folder because it identifies titles in the household's library), the timeouts, and the parsing.
- The constants in the shuffle weight and the seek curve, as long as they keep the behavior described.
- How to structure WangFin's commit stack, and the exact wording of Telegram messages.

## 13. Working rules for agents

`AGENTS.md` (with `CLAUDE.md` linked to it) at the repository root holds the short version of this document's working rules:
- placeholders, never household details
- release tags and rebase
- hooks only, listed in `docs/wangfin/HOOKS.md`
- GPL notices
- nothing upstream
- the review rule

## 14. Sources

- Research notes with file and line references at exact upstream tags, each checked by a separate fact-checker:
  - `docs/superpowers/research/2026-12-20-recon-shuffle-fork-data-priorart.json`
  - `docs/superpowers/research/2026-12-20-recon-profile-switching.json`
  - `docs/superpowers/research/2026-12-20-recon-seek-devicetest.json` Checked against: `jellyfin-androidtv@v0.20.2` and master `ffa613c`, `jellyfin@v12.4`, `seerr@v3.5.2`, `jellyfin-sdk-kotlin@v1.8.12`.
- Live facts about the media server and the Shields: read by the media server's admin session, 2026-12-20.
- Home layout and logo mockups: `docs/superpowers/mockups/`.
