# WangFin: working rules for agents

WangFin is a personal fork of [jellyfin/jellyfin-androidtv](https://github.com/jellyfin/jellyfin-androidtv) for two NVIDIA Shield TV Pro boxes. Read the design first: `docs/superpowers/specs/2026-12-20-wangfin-design.md`.

## This repository is public: no household details

- Never commit hostnames, IP or MAC addresses, real profile names, people's names, home-directory paths, tokens, API keys, passwords or chat ids.
- Use the placeholders the design uses, such as `<media-server>` and `<admin-profile>`. The real values are in `local/household.md`, which git ignores. Read it when you need them, and never copy them into tracked files.
- Before every commit, read `git diff --cached` for anything private.
- The signing keystore and its passwords live outside the repository.

## Upstream

- Build on upstream **release tags** (`vX.Y.Z` on `release-X.Y.z`), never `master`. The `upstream` remote is `https://github.com/jellyfin/jellyfin-androidtv.git`.
- WangFin is a short stack of commits on top of the current tag. Move it with `git rebase --onto <newTag> <oldTag>`. Don't merge upstream.
- WangFin code lives in its own source set and package. Upstream files get only small hooks, and each one is listed in `docs/wangfin/HOOKS.md` (create the file with the first hook).
- Never edit upstream's `strings.xml`, `gradle/libs.versions.toml` or root `README.md`. WangFin's README is `.github/README.md`.
- Mark every upstream file WangFin modifies with a short `Modified for WangFin, YYYY-MM-DD` comment (GPL-2.0 §2a).
- Nothing goes upstream: no pull requests, issues or comments to the Jellyfin project.

## Playback comes first

Any playback error is the project's worst failure. Touch the player only through the hooks the design names (seeking, the shuffle queue) and through small, separate bug-fix commits.

## Process

- Record design decisions in the design document.
- The owner's machine-wide rules apply: every change gets an independent review before it is committed, and commits carry no AI attribution. One owner-approved exception: the update pipeline's automatic rebase onto a new upstream tag needs no separate review when it applies with no conflicts and leaves WangFin's own commits textually unchanged (design §7.3).
