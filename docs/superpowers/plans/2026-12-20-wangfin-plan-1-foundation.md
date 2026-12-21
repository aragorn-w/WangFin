# WangFin Plan 1: Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produce a signed, WangFin-branded release APK on the build host, and install it next to the official Jellyfin app: first on the living room Shield, then, once that passes, on the bedroom Shield.

**Architecture:**
- WangFin is the upstream `v0.20.2` tag plus a short stack of commits. WangFin's own files are:
  - `app/src/release/res`: the release build type's source set, which overrides upstream resources without editing them. Debug builds stay unbranded and are never installed on a Shield.
  - `tools/wangfin`: a Python package for version numbers, brand assets, and building and verifying the APK.
  - `docs/wangfin`: the hook and override inventory, and the base tag.
- The only upstream file touched is `app/build.gradle.kts`: one trailing block, marked and listed.

**Tech Stack:** Android Gradle Plugin 9.5.3, JDK 21 and Android SDK platform 37 (all as upstream pins them). Python 3.12 with `uv` (build backend `hatchling`), `pytest`, `ruff`, `cairosvg`, `fonttools`. `keytool`, `apksigner`, `aapt2`, `adb`.

**Spec:** `docs/superpowers/specs/2026-12-20-wangfin-design.md`. Sections 7.1, 8.5 (backup hygiene), 8.7, 9 and 10 apply here, as split in `docs/superpowers/plans/2026-12-20-wangfin-roadmap.md`.

## Global Constraints

- **Identity:** applicationId `com.wangfin.androidtv`. Keep upstream's `namespace` (`org.jellyfin.androidtv`).
- **Version numbers:**
  - `versionCode = upstreamVersionCode × 100 + wangfinRevision`. For example, 0.20.2 is 200299, so the first WangFin build is 20029901.
  - Each build gets a **unique versionName**: the upstream version plus a WangFin suffix, for example `0.20.2-wangfin.1`.
- **Base:** build on upstream **release tags** (`vX.Y.Z`), never `master`. This plan's base is `v0.20.2`.
- **Upstream files:**
  - Never edit upstream's `strings.xml`, `gradle/libs.versions.toml` or root `README.md`.
  - Mark every upstream file WangFin modifies, and every upstream file WangFin copies in order to modify it, with a short `Modified for WangFin, YYYY-MM-DD` comment (GPL-2.0 §2a).
  - List each one in `docs/wangfin/HOOKS.md`.
- **Public repository:**
  - Never commit hostnames, IP or MAC addresses, real profile names, people's names, home-directory paths, tokens, API keys, passwords or chat ids. Real values live in the git-ignored `local/household.md`.
  - Stage explicit paths. Stage a folder only when its own `.gitignore` already excludes caches, as with `tools/wangfin`.
  - Never print household details into the conversation beyond the one value a step needs.
- **Signing:**
  - One WangFin keystore, made once and **never changed**, kept outside the repository and backed up in the owner's **Bitwarden** vault. The owner saves the backup themselves.
  - The keystore and its password file are mode `0600`. The design's §9 records this; systemd 255 on the build host has no per-user `systemd-creds`.
- **Python tooling:** `uv`, `ruff check`, `ruff format --check`, `pytest`.
- **Before every commit:** run the owner's independent Codex review on the staged diff until it reports nothing substantive. Commit messages carry no AI attribution.
- **Branch:** work on `plan-1-foundation`. Fast-forward `main` to it at the end (Task 7).
- **SDK paths:** use `$HOME/.local/share/android-sdk/...` explicitly in every command. Nothing on the host sets `ANDROID_HOME`, and shells don't keep exports between commands.
- **Shields:** never change a Shield's HDMI-CEC or IR settings.

## Review Focus

1. **A release built without WangFin's version settings** falls back to upstream's versionCode (1 or 200299), below any installed WangFin build, and fails to install as a "downgrade". Expected: the build refuses, however the release task was requested (`assembleRelease`, `assemble`, `build`, abbreviations). Pinned in Task 3, Step 3.
2. **A release signed with no key or the wrong key** blocks every later update. Expected: verification refuses it. Pinned in Task 5 (`test_verify_rejects_unsigned`, `test_verify_rejects_wrong_certificate`).
3. **The build silently uses the wrong upstream version:** a beta tag, or a stale `BASE` after a rebase. Expected: it refuses, and says why. Pinned in Task 2 (`test_base_tag_rejects_prerelease`, `test_base_tag_rejects_stale_base`).
4. **The TV launcher, Android TV search or Settings still shows Jellyfin's app branding.** Expected: every upstream branding resource and identity string, in every English locale folder, has a WangFin override. Pinned in Task 4 (`test_every_branding_resource_is_overridden`, `test_english_locale_overrides`), plus screenshots in Task 6.
5. **Access tokens go into Android backups, or a Python cache leaks a home path into the public repo.** Expected: neither. Pinned in Task 4 (`test_backup_rules_match_upstream_minus_tokens`), plus Task 2's `.gitignore` and Task 7's added-file scan.

## Deferred to later plans

- **Remaining hard-coded Jellyfin app names in Kotlin** go to **plan 3**. All need Kotlin hooks, and plan 3 reworks those screens anyway:
  - the startup caption `jellyfin-androidtv <version>` (`ui/startup/fragment/SelectServerFragment.kt`);
  - the "Jellyfin app version" heading and its caption (`ui/settings/screen/about/SettingsAboutScreen.kt`);
  - the client name `Jellyfin for Android TV` that the app reports to the server (`di/AppModule.kt`);
  - the app and repository identifiers in crash reports and device-profile reports (`telemetry/TelemetryService.kt`, `deviceProfileReport.kt`).
- **The comparative playback suite for a first install** goes to **plan 6**: the full suite against the official app as the reference (design §8.9 step 5). Plan 1's first install is checked by the owner by hand, plus a proven downgrade.
- **The nightly gate's test profile** goes to **plan 6**. So do the one-time living room checks: "Enable debugging" in both apps, `getprop | grep log.tag`, and recording decoder names and play methods (design §10).
- **The WangFin service container** goes to **plan 4** (design §10).

---

### Task 1: Android toolchain on the build host, plus a baseline upstream build

**Files:**
- Create (untracked; upstream's `.gitignore` already ignores it): `local.properties`

**Interfaces:**
- Produces:
  - A JDK 21 with `javac`.
  - `$HOME/.local/share/android-sdk` with `cmdline-tools/latest`, `platform-tools` (`adb`), the platform and build-tools that AGP needs, and accepted licenses.
  - `local.properties` with `sdk.dir=<that path>`. `wangfin-build` reads it (Task 5).

- [ ] **Step 1: Create the branch.**
  - Run: `git switch -c plan-1-foundation main`
  - Expected: `Switched to a new branch 'plan-1-foundation'`

- [ ] **Step 2: Install a JDK.** The host has only the Java runtime; there is no `javac`.
  - Run: `sudo aptitude install -y openjdk-21-jdk-headless && javac -version`
  - Expected: `javac 21…`.

- [ ] **Step 3: Install the Android command-line tools.**
  - Fetch `https://dl.google.com/android/repository/repository2-3.xml`.
  - In the `cmdline-tools;latest` package, take the **linux** archive's `<url>` and that same archive's `<checksum type="sha1">`.
  - Download `https://dl.google.com/android/repository/<url>` into the session scratch folder and check it with `sha1sum -c`. Google publishes no SHA-256 for this file.
  - Unzip it and move its `cmdline-tools` folder to `$HOME/.local/share/android-sdk/cmdline-tools/latest`.
  - Record `Pkg.Revision` from `cmdline-tools/latest/source.properties`.

- [ ] **Step 4: Accept the licenses and install platform-tools.**
  - Run: `S=$HOME/.local/share/android-sdk; yes | $S/cmdline-tools/latest/bin/sdkmanager --sdk_root=$S --licenses >/dev/null && $S/cmdline-tools/latest/bin/sdkmanager --sdk_root=$S "platform-tools" && $S/platform-tools/adb version`
  - Expected: `Android Debug Bridge version …`

- [ ] **Step 5: Point Gradle at the SDK.**
  - Run: `printf 'sdk.dir=%s\n' "$HOME/.local/share/android-sdk" > local.properties && git check-ignore local.properties`
  - Expected: `local.properties`

- [ ] **Step 6: Baseline build and tests of the unmodified upstream code.**
  - Run: `./gradlew :app:assembleDebug :app:testDebugUnitTest`
  - Expected: `BUILD SUCCESSFUL`. With licenses accepted, AGP downloads platform `android-37` and its build-tools by itself.
  - Then run `$HOME/.local/share/android-sdk/cmdline-tools/latest/bin/sdkmanager --sdk_root=$HOME/.local/share/android-sdk --list_installed` and record the build-tools version.

- [ ] **Step 7: Confirm AGP's release task names** for the Task 3 guard.
  - Run: `./gradlew :app:tasks --all | grep -E '^(assemble|package|bundle)Release\b'`
  - Expected: `assembleRelease`, `packageRelease` and `bundleRelease` are listed. If the names differ, use the listed ones in Task 3.

---

### Task 2: Version tooling (`tools/wangfin`)

**Files:**
- Create:
  - `tools/wangfin/pyproject.toml`:
    - project `wangfin-tools`, `version = "0.1.0"`, `requires-python = ">=3.12"`
    - dependencies `cairosvg`, `fonttools`; `[dependency-groups] dev = ["pytest", "ruff"]`
    - `[project.scripts] wangfin-build = "wangfin_tools.build:main"`
    - `[build-system] requires = ["hatchling"]`, `build-backend = "hatchling.build"`
    - `[tool.hatch.build.targets.wheel] packages = ["wangfin_tools"]`
  - `tools/wangfin/.gitignore`: `__pycache__/`, `*.py[oc]`, `.pytest_cache/`, `.ruff_cache/`, `.venv/`, `*.egg-info/`, `build/`, `dist/`
  - `tools/wangfin/wangfin_tools/__init__.py` (empty)
  - `tools/wangfin/wangfin_tools/version.py`
  - `docs/wangfin/BASE`: one line, `v0.20.2`. The update pipeline (plan 6) rewrites it after each rebase.
- Test: `tools/wangfin/tests/test_version.py`

**Interfaces:**
- Produces:
  - `class WangFinVersion(NamedTuple): base_tag: str; revision: int; name: str; code: int`
  - `parse_release_tag(tag: str) -> tuple[int, int, int]`. Uses `re.fullmatch(r"v(\d{1,2})\.(\d{1,2})\.(\d{1,2})", tag)`, else raises `ValueError`.
  - `upstream_version_code(tag: str) -> int`, computed as `major*1_000_000 + minor*10_000 + patch*100 + 99`, the same as upstream's `buildSrc/src/main/kotlin/VersionUtils.kt` for a final release.
  - `wangfin_version(tag: str, revision: int) -> WangFinVersion`. The revision must be in 1..99, and the code at most `2_100_000_000`; otherwise it raises `ValueError`.
  - `class BaseTagError(Exception)`
  - `read_base_tag(repo: Path) -> str`. It first refreshes the upstream refs (`git fetch --quiet --tags upstream`). Raises `BaseTagError` with a reason unless all of these hold:
    - `docs/wangfin/BASE`, stripped, passes `parse_release_tag`;
    - `git merge-base --is-ancestor <tag> HEAD` succeeds;
    - the tag equals the newest final-release tag (by numeric version) among `git tag --merged HEAD`;
    - no pre-release tag (`vX.Y.Z-…`) with a higher version than the base is merged into HEAD. That catches a branch accidentally rebased onto a beta.
    - the tag is a real upstream release. Run `git ls-remote --tags upstream refs/tags/<tag> 'refs/tags/<tag>^{}'`. Take the peeled `^{}` line if there is one (an annotated tag), otherwise the direct line (a lightweight tag). It must equal `git rev-parse <tag>^{commit}`. Without network access this check fails, and nothing builds.
    - no upstream commit after the tag is in HEAD. Every commit in `<tag>..HEAD` must be unreachable from the upstream remote's refs, so `git rev-list --count <tag>..HEAD` equals `git rev-list --count <tag>..HEAD --not --remotes=upstream`. That catches untagged upstream commits, such as the tip of `release-0.20.z`.

- [ ] **Step 1: Write the failing tests.**

```python
def test_first_wangfin_build_of_v0_20_2():
    v = wangfin_version("v0.20.2", 1)
    assert (v.name, v.code) == ("0.20.2-wangfin.1", 20029901)

def test_upstream_code_matches_upstream_buildsrc():
    assert upstream_version_code("v0.20.2") == 200299
    assert upstream_version_code("v1.1.1") == 1010199

def test_revisions_stay_below_next_upstream_patch():
    assert wangfin_version("v0.20.2", 99).code < wangfin_version("v0.20.3", 1).code

def test_revision_and_code_bounds():
    for bad in (0, 100):
        with pytest.raises(ValueError):
            wangfin_version("v0.20.2", bad)
    with pytest.raises(ValueError):
        wangfin_version("v21.48.0", 1)          # code would exceed 2_100_000_000

def test_base_tag_rejects_prerelease(tmp_path):
    repo = git_repo(tmp_path, tags={"v0.21.0-beta.1": "HEAD"}, base="v0.21.0-beta.1")
    with pytest.raises(BaseTagError, match="release tag"):
        read_base_tag(repo)

def test_base_tag_rejects_non_ancestor(tmp_path):
    repo = git_repo(tmp_path, tags={"v0.20.2": "side-branch"}, base="v0.20.2")
    with pytest.raises(BaseTagError, match="not an ancestor"):
        read_base_tag(repo)

def test_base_tag_rejects_newer_prerelease_underneath(tmp_path):
    repo = git_repo(tmp_path, tags={"v0.20.2": "HEAD~1", "v0.21.0-beta.1": "HEAD"}, base="v0.20.2")
    with pytest.raises(BaseTagError, match="pre-release"):
        read_base_tag(repo)

def test_base_tag_rejects_untagged_upstream_commits(tmp_path):
    repo = git_repo(tmp_path, tags={"v0.20.2": "HEAD~2"}, base="v0.20.2", upstream_ref="HEAD~1")  # HEAD~1 is an upstream-only commit after the tag
    with pytest.raises(BaseTagError, match="untagged upstream"):
        read_base_tag(repo)

def test_base_tag_accepts_lightweight_and_annotated_upstream_tags(tmp_path):
    for kind in ("lightweight", "annotated"):
        repo = git_repo(tmp_path / kind, tags={"v0.20.2": "HEAD"}, base="v0.20.2", tag_kind=kind)
        assert read_base_tag(repo) == "v0.20.2"

def test_base_tag_rejects_upstream_tag_on_another_commit(tmp_path):
    repo = git_repo(tmp_path, tags={"v0.20.2": "HEAD"}, base="v0.20.2", upstream_tags={"v0.20.2": "HEAD~1"})
    with pytest.raises(BaseTagError, match="not an upstream release"):
        read_base_tag(repo)

def test_base_tag_rejects_tag_unknown_upstream(tmp_path):
    repo = git_repo(tmp_path, tags={"v0.20.2": "HEAD"}, base="v0.20.2", upstream_tags={})   # fake 'upstream' bare repo without that tag
    with pytest.raises(BaseTagError, match="not an upstream release"):
        read_base_tag(repo)

def test_base_tag_rejects_stale_base(tmp_path):
    repo = git_repo(tmp_path, tags={"v0.20.1": "HEAD~1", "v0.20.2": "HEAD"}, base="v0.20.1")
    with pytest.raises(BaseTagError, match="stale"):
        read_base_tag(repo)
```

  `git_repo` is a test helper. It makes a temporary repository with a few empty commits, a side branch, the given tags, `docs/wangfin/BASE`, optionally a `refs/remotes/upstream/release` ref at `upstream_ref`, and an `upstream` remote pointing at a local bare repository that holds `upstream_tags` (by default, the same tags), created as `tag_kind` tags (default `lightweight`).

- [ ] **Step 2: Run the tests and confirm they fail.**
  - Run: `cd tools/wangfin && uv run pytest tests/test_version.py -v`
  - Expected: FAIL (`ModuleNotFoundError`).

- [ ] **Step 3: Implement `wangfin_tools/version.py`** with the signatures above. Write `docs/wangfin/BASE`, `pyproject.toml` and `.gitignore`.

- [ ] **Step 4: Run the tests and lint, and confirm the package installs.**
  - Run: `cd tools/wangfin && uv run pytest -v && uv run ruff check . && uv run ruff format --check .`
  - Expected: all pass.
  - Leave the entry-point check to Task 5, where `build.py` exists.

- [ ] **Step 5: Check what will be committed, then Codex review, then commit.**
  - Run: `git add tools/wangfin/pyproject.toml tools/wangfin/uv.lock tools/wangfin/.gitignore tools/wangfin/wangfin_tools/__init__.py tools/wangfin/wangfin_tools/version.py tools/wangfin/tests docs/wangfin/BASE && ! git diff --cached --name-only | grep -E '__pycache__|\.py[oc]$|egg-info|\.venv'`
  - Expected: exit status 0, meaning the add succeeded and no cache files are staged.

```bash
git commit -m "Add WangFin version tooling and base tag"
```

---

### Task 3: Gradle hook for identity, versions and search authorities

**Files:**
- Modify: `app/build.gradle.kts`. Append one block at the end of the file; nothing else changes.
- Create: `docs/wangfin/HOOKS.md`

**Interfaces:**
- Consumes: Gradle properties `wangfin.version.name` and `wangfin.version.code`, read through upstream's `getProperty()` (buildSrc `Properties.kt`). It also reads the environment variables `WANGFIN_VERSION_NAME` and `WANGFIN_VERSION_CODE`.
- Produces: release package `com.wangfin.androidtv` (debug: `com.wangfin.androidtv.debug`). The search suggestion authority is `<applicationId>.content`.

- [ ] **Step 1: Append the hook block** to `app/build.gradle.kts`. Use the commit date for `YYYY-MM-DD`, and the task names confirmed in Task 1 Step 7.

```kotlin
// Modified for WangFin, YYYY-MM-DD: WangFin's identity, versions and search authorities.
// See docs/wangfin/HOOKS.md. Everything else WangFin changes lives in its own files.
gradle.taskGraph.whenReady {
	val releasePackaging = allTasks.any { it.project == project && it.name in setOf("packageRelease", "bundleRelease") }
	if (releasePackaging && (getProperty("wangfin.version.name") == null || getProperty("wangfin.version.code") == null)) {
		throw GradleException("WangFin release builds need wangfin.version.name and wangfin.version.code; use tools/wangfin (wangfin-build).")
	}
}
android {
	defaultConfig {
		applicationId = "com.wangfin.androidtv"
		getProperty("wangfin.version.name")?.let { versionName = it }
		getProperty("wangfin.version.code")?.let { versionCode = it.toInt() }
	}
	buildTypes {
		getByName("release") {
			resValue("string", "app_search_suggest_authority", "com.wangfin.androidtv.content")
			resValue("string", "app_search_suggest_intent_data", "content://com.wangfin.androidtv.content/intent")
		}
		getByName("debug") {
			resValue("string", "app_search_suggest_authority", "com.wangfin.androidtv.debug.content")
			resValue("string", "app_search_suggest_intent_data", "content://com.wangfin.androidtv.debug.content/intent")
		}
	}
}
```

- [ ] **Step 2: Write `docs/wangfin/HOOKS.md`.**
  - It has two tables:
    - **Hooks** (upstream files edited): file, the lines it touches, why, and the design section.
    - **Overrides** (upstream files copied and changed): the source path, the override path, and what changed.
  - The first Hooks row is this block (design §7.1).
  - Note that upstream's `resValue` for `app_id` stays namespace-based because nothing reads it.

- [ ] **Step 3: Verify the guard however release is requested.**
  - Run each of: `./gradlew :app:assembleRelease`, `./gradlew :app:assemble`, `./gradlew :app:aR`.
  - Expected: each fails with `WangFin release builds need wangfin.version.name and wangfin.version.code`.

- [ ] **Step 4: Verify identity, versions and authorities on a debug build.**
  - Run: `./gradlew :app:assembleDebug -Pwangfin.version.name=0.20.2-wangfin.1 -Pwangfin.version.code=20029901`
  - Then run `$HOME/.local/share/android-sdk/build-tools/<installed>/aapt2 dump badging <debug apk> | head -1`.
  - Expected: `package: name='com.wangfin.androidtv.debug' versionCode='20029901' versionName='0.20.2-wangfin.1' …`
  - Then run `… aapt2 dump resources <debug apk> | grep -A1 'string/app_search_suggest_authority'`.
  - Expected: the value line contains `"com.wangfin.androidtv.debug.content"`.
  - AGP replaces a duplicate `resValue` with a warning. If it errors instead, stop and report. Don't edit upstream's `buildTypes` block.

- [ ] **Step 5: Run upstream's unit tests.**
  - Run: `./gradlew :app:testDebugUnitTest`
  - Expected: `BUILD SUCCESSFUL`.

- [ ] **Step 6: Codex review, then commit.**

```bash
git add app/build.gradle.kts docs/wangfin/HOOKS.md
git commit -m "Give WangFin its own application id, versions and search authorities"
```

---

### Task 4: Brand assets and release resource overrides

**Files:**
- Create:
  - `tools/wangfin/wangfin_tools/brand.py`
  - `docs/wangfin/brand/wangfin-mark.svg`, `docs/wangfin/brand/preview-icon.png`, `preview-banner.png` and `preview-logo.png` (all generated, committed)
  - Under `app/src/release/res/`:
    - Generated by `brand.py`:
      - `drawable/app_icon_foreground.xml`, `drawable/app_icon_foreground_monochrome.xml`, `drawable/app_icon_background.xml`
      - `drawable/app_banner_foreground.xml`, `drawable/app_banner_background.xml`
      - `drawable/app_logo.xml`, `drawable-v24/app_logo.xml`
      - `drawable/ic_jellyfin.xml`: the WangFin mark, monochrome white, 24dp, because Settings uses it as the app's own icon
      - `mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/app_icon.png` and `app_banner.png`
    - Written by hand:
      - `values/logo.xml`
      - `values/wangfin_strings.xml`, `values-en-rGB/wangfin_strings.xml`
      - `xml/backup_rules.xml`, `xml/backup_content.xml`
- Modify: `docs/wangfin/HOOKS.md`. Add the two backup XML copies to the Overrides table.
- Test: `tools/wangfin/tests/test_brand.py`, `tools/wangfin/tests/test_release_res.py`

**Interfaces:**
- Produces:
  - `brand.py`'s CLI: `uv run python -m wangfin_tools.brand <repo>`. It regenerates every generated file above, so running it again gives byte-identical output.
  - Module constants `MARK` (the shapes) and `COLORS`.

**Brand values** (logo direction B, design §8.7; the mockup geometry is v1 art, and a proper drawing pass comes later). The mark is in a 100×100 box:
- Left stroke polygon `9,24 21,24 33,64 41,44 47,44 37,80 25,80`, white.
- Right stroke polygon `91,24 79,24 67,64 59,44 53,44 63,80 75,80`, white.
- Fin path `M38,78 Q48,40 70,8 Q61,38 62,78 Z`, a diagonal gradient from `#5EEAD4` to `#3B82F6`.
- Background: a vertical gradient from `#14365A` (top) to `#081422` (bottom).
- Wordmark `WangFin` in white, using DejaVu Sans Bold glyph outlines (`/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf`), converted to paths with `fontTools.pens.svgPathPen.SVGPathPen`.
- Layouts:
  - **Adaptive icon foreground:** viewport 108×108, with the mark inside the central 66×66 safe zone.
  - **Banner:** viewport 320×180. The mark is 84 units at (18, 48); the wordmark's baseline is at x 108, y 104, cap height about 28.
  - **In-app logo:** viewport 252×72, keeping upstream's size. The mark is 60 units at (6, 6); the wordmark starts at x 72 and is vertically centered.
- PNG sizes must equal upstream's exactly:
  - `app_icon`: mdpi 80, hdpi 120, xhdpi 160, xxhdpi 240, xxxhdpi 320 (square)
  - `app_banner`: 160×90, 240×135, 320×180, 480×270, 640×360

**Strings** (in `values/` and `values-en-rGB/`). Use upstream's names; only these 9 strings change, the ones where the app names itself:

| name | value |
| --- | --- |
| `app_name_release` | `WangFin` |
| `welcome_title` | `Welcome to WangFin!` |
| `searchable_hint` | `Search WangFin` |
| `no_network_permissions` | `WangFin requires network permissions to function` |
| `licenses_link_description` | `View the licenses of the libraries used by the WangFin app` |
| `tv_provider_enabled_description` | `Show WangFin channels and recommendations on the Android TV home screen` |
| `pref_screensaver_inapp_enabled_description` | `Show the WangFin screensaver while the app is open` |
| `login_help_description` | `WangFin needs a Jellyfin server to connect to. Visit the Jellyfin documentation at docs.jellyfin.org or scan the QR code to get started.` |
| `playback_video_player_external_empty` | `You don\'t have any video player apps installed on your device that can play videos from WangFin.` (the apostrophe escaped, as Android string resources require) |

- Strings that name the Jellyfin *server* or other Jellyfin apps stay as upstream has them. The design §8.7 records this rule.
- `app_name_release` is `translatable="false"` upstream, so only `values/` needs it.

**Logo colors** (`values/logo.xml`): `logo_gradient_start` `#5EEAD4`, `logo_gradient_stop` `#3B82F6`, `logo_background` `#081422`, `logo_text` `#FFFFFF`.

**Backup rules** are copies of upstream's two files, with these changes:
- A `<!-- Modified for WangFin, YYYY-MM-DD … -->` notice.
- Both `authentication_store.json` includes removed, with a comment that the access tokens are deliberately excluded (design §8.5).
- `org.jellyfin.androidtv[.debug]_preferences` replaced by `com.wangfin.androidtv[.debug]_preferences`.
- Upstream's stale `AuthenticationPreferences` include replaced by the real file name `authentication` (`auth/store/AuthenticationPreferences.kt`). It holds the auto-sign-in settings, not tokens.
- Everything else kept.

- [ ] **Step 1: Write the failing tests.**

```python
BRANDING_PREFIXES = ("app_icon", "app_banner", "app_logo", "logo.xml", "ic_jellyfin")
COMPOSITES = {"drawable/app_banner.xml", "mipmap-anydpi-v26/app_icon.xml"}   # reference overridden layers

def test_every_branding_resource_is_overridden(repo):
    upstream = {p.relative_to(main_res).as_posix() for p in main_res.rglob("*") if p.is_file() and p.name.startswith(BRANDING_PREFIXES)}
    missing = sorted(p for p in upstream - COMPOSITES if not (release_res / p).exists())
    assert missing == []

def test_png_sizes_match_upstream(repo):
    for p in release_res.glob("mipmap-*/*.png"):
        assert png_size(p) == png_size(main_res / p.relative_to(release_res))

def test_vector_viewports(repo):
    assert viewport(release_res / "drawable/app_icon_foreground.xml") == (108, 108)
    assert viewport(release_res / "drawable/app_banner_foreground.xml") == (320, 180)
    assert viewport(release_res / "drawable-v24/app_logo.xml") == (252, 72)

REQUIRED_STRINGS = {"app_name_release", "welcome_title", "searchable_hint", "no_network_permissions", "licenses_link_description",
                    "tv_provider_enabled_description", "pref_screensaver_inapp_enabled_description", "login_help_description",
                    "playback_video_player_external_empty"}

def test_english_locale_overrides(repo):
    ours = strings(release_res / "values/wangfin_strings.xml")
    assert set(ours) == REQUIRED_STRINGS                                              # all nine, nothing else
    assert ours["app_name_release"] == "WangFin" and ours["searchable_hint"] == "Search WangFin"
    assert set(ours) <= upstream_string_names(main_res / "values/strings.xml")        # overrides only
    for folder in main_res.glob("values-en*"):
        overlap = (set(ours) - {"app_name_release"}) & upstream_string_names(folder / "strings.xml")
        localized = strings(release_res / folder.name / "wangfin_strings.xml")
        assert {n: localized.get(n) for n in overlap} == {n: ours[n] for n in overlap}   # same WangFin wording, no "Jellyfin" left

def test_backup_rules_match_upstream_minus_tokens(repo):
    for f in ("xml/backup_rules.xml", "xml/backup_content.xml"):
        ours, theirs = sections(release_res / f), sections(main_res / f)   # {"cloud-backup": {...}, "device-transfer": {...}} or {"full-backup-content": {...}}
        assert set(ours) == set(theirs)                                   # no section dropped (a missing section means "back up everything")
        for name, incl in theirs.items():
            expected = {fix_names(i) for i in incl if i.path != "authentication_store.json"}
            assert ours[name] == expected
        assert "Modified for WangFin" in (release_res / f).read_text()

def test_generation_is_deterministic(repo, tmp_path):
    generate(tmp_path / "a"); generate(tmp_path / "b")
    assert tree_bytes(tmp_path / "a") == tree_bytes(tmp_path / "b")
```

- [ ] **Step 2: Run the tests and confirm they fail.**
  - Run: `cd tools/wangfin && uv run pytest tests/test_brand.py tests/test_release_res.py -v`
  - Expected: FAIL.

- [ ] **Step 3: Implement `brand.py`.**
  - One shape description (`MARK`, `COLORS`) feeds both the SVG (for the PNGs, through `cairosvg.svg2png`) and Android `<vector>` XML.
  - Polygons become `pathData` `M…L…Z`. Quadratic `Q` segments pass through unchanged.
  - Gradients use `aapt:attr` in `drawable-v24`. The pre-24 `drawable/app_logo.xml` uses solid `#3B82F6` for the fin.
  - The monochrome foreground and `ic_jellyfin` are the mark in `#FFFFFF`.
  - Write the hand-made values and backup files, then update `HOOKS.md`.

- [ ] **Step 4: Generate, then run the tests and lint.**
  - Run: `cd tools/wangfin && uv run python -m wangfin_tools.brand ../.. && uv run pytest -v && uv run ruff check . && uv run ruff format --check .`
  - Expected: all pass.

- [ ] **Step 5: Look at the art.**
  - `Read` the three `docs/wangfin/brand/preview-*.png` files.
  - The fin and W must read as in mockup B (`docs/superpowers/mockups/logo-concepts.png`, the middle one). No clipping, and the wordmark is fully inside the banner.
  - Fix and regenerate until they do.

- [ ] **Step 6: Check that it compiles into a release build.**
  - Run: `./gradlew clean :app:assembleRelease -Pjellyfin.version=0.20.2 -Pwangfin.version.name=0.20.2-wangfin.0 -Pwangfin.version.code=20029900`
  - Expected: `BUILD SUCCESSFUL`. The APK is unsigned at this point; that's fine.
  - Then run `$HOME/.local/share/android-sdk/build-tools/<installed>/aapt2 dump badging <that apk>`.
  - Expected: it contains `application-label:'WangFin'`.

- [ ] **Step 7: Codex review, then commit** with explicit paths, after the same cache-file check as Task 2 Step 5.

```bash
git add tools/wangfin/wangfin_tools/brand.py tools/wangfin/tests/test_brand.py tools/wangfin/tests/test_release_res.py tools/wangfin/pyproject.toml tools/wangfin/uv.lock app/src/release docs/wangfin/brand docs/wangfin/HOOKS.md
git commit -m "Add WangFin branding and token-free backup rules"
```

---

### Task 5: Signing key, and the build-and-verify command

**Files:**
- Create:
  - `tools/wangfin/wangfin_tools/apk.py`, `tools/wangfin/wangfin_tools/build.py`
  - Outside the repository: `$HOME/.local/share/wangfin/signing/wangfin-release.p12` and `$HOME/.local/share/wangfin/signing/signing.env` (both `0600`, in a `0700` folder), and `$HOME/.local/share/wangfin/apks/`
- Test: `tools/wangfin/tests/test_apk.py`, `tools/wangfin/tests/test_build.py`, `tools/wangfin/tests/fixtures/` (captured tool outputs, made-up digests only)

**Interfaces:**
- Consumes: `wangfin_version`, `read_base_tag` and `BaseTagError` (Task 2).
- Produces:
  - `class ApkIdentity(NamedTuple): package: str; version_code: int; version_name: str`
  - `class ApkVerificationError(Exception)`
  - `parse_badging(text: str) -> ApkIdentity`
  - `parse_signer_sha256(text: str) -> str`: lowercase hex, parsed from `apksigner verify --verbose --print-certs`. Raises `ApkVerificationError` unless the output says `Verifies` and shows exactly one signer (`Number of signers: 1`). `verify_apk` also fails on a non-zero `apksigner` exit status.
  - `verify_apk(apk: Path, expected: WangFinVersion, cert_sha256: str, build_tools: Path) -> ApkIdentity`. Package `com.wangfin.androidtv`; the code, the name and the certificate must all match.
  - `sdk_dir(repo: Path) -> Path`: `sdk.dir` from `<repo>/local.properties`, falling back to `ANDROID_HOME`.
  - `find_build_tools(sdk: Path) -> Path`: the newest `build-tools/*` folder that contains both `apksigner` and `aapt2`.
  - `main(argv: list[str] | None = None) -> int`, the `wangfin-build` CLI, with `--revision N` (required) and `--repo PATH` (default: the current repository). It:
    1. refuses unless `signing.env` and `wangfin-release.p12` both have mode exactly `0600`;
    2. computes the version from `read_base_tag`;
    3. deletes `app/build/outputs/apk/release/`, then runs `./gradlew :app:assembleRelease` with `JELLYFIN_VERSION=<x.y.z>`, `WANGFIN_VERSION_NAME`, `WANGFIN_VERSION_CODE` and the four upstream signing variables from `signing.env`;
    4. takes exactly `app/build/outputs/apk/release/jellyfin-androidtv-v<x.y.z>-release.apk` and verifies it;
    5. copies it to `apks/wangfin-<name>.apk` with a matching `.sha256`, refusing to overwrite an existing file of the same name;
    6. prints `verified com.wangfin.androidtv <code> <name>`. It never prints secret values.
  - `signing.env` keys: `KEYSTORE_FILE`, `KEYSTORE_PASSWORD`, `SIGNING_KEY_ALIAS` (`wangfin`), `SIGNING_KEY_PASSWORD` (the same as the store password, which PKCS12 requires), and `WANGFIN_CERT_SHA256` (lowercase hex, no colons).

- [ ] **Step 1: Write the failing tests.**

```python
def test_parse_badging():
    assert parse_badging(BADGING) == ApkIdentity("com.wangfin.androidtv", 20029901, "0.20.2-wangfin.1")

def test_verify_rejects_unsigned():           # apksigner output "DOES NOT VERIFY" -> ApkVerificationError
def test_verify_rejects_wrong_certificate():  # digest differs from expected -> ApkVerificationError naming both digests' first 8 chars
def test_verify_rejects_wrong_package():      # org.jellyfin.androidtv -> ApkVerificationError
def test_build_refuses_without_revision():    # main([]) -> SystemExit(2), gradle never invoked
def test_build_refuses_loose_permissions(tmp_path):    # signing.env or .p12 mode 0644 -> non-zero exit, message mentions 0600
def test_build_refuses_to_overwrite(tmp_path):         # existing apks/wangfin-0.20.2-wangfin.1.apk -> non-zero exit
def test_sdk_dir_reads_local_properties(tmp_path):     # sdk.dir=/x -> Path("/x")
```

  Gradle and the SDK tools are injected through a small runner interface, so the build tests never run Gradle.

- [ ] **Step 2: Run the tests and confirm they fail.**
  - Run: `cd tools/wangfin && uv run pytest tests/test_apk.py tests/test_build.py -v`
  - Expected: FAIL.

- [ ] **Step 3: Implement `apk.py` and `build.py`** with the signatures above.

- [ ] **Step 4: Run the tests and lint, and check the entry point.**
  - Run: `cd tools/wangfin && uv run pytest -v && uv run ruff check . && uv run ruff format --check . && uv run wangfin-build --help`
  - Expected: all pass, and the help text lists `--revision`.

- [ ] **Step 5: Create the signing key (once, ever).** Echo no secret.
  - **Never overwrite:** if `wangfin-release.p12` or `signing.env` already exists, stop and report. An interrupted earlier run must be resolved by hand, never by regenerating, because the original key may already be installed or backed up.
  - Run `umask 077` and `install -d -m 700 $HOME/.local/share/wangfin/signing`.
  - Write `signing.env` with a password from `openssl rand -base64 32`, using `set -o noclobber`.
  - In the same command, load it with `set -a; . signing.env; set +a` so `KEYSTORE_PASSWORD` is exported. Then run `keytool -genkeypair -keystore …/wangfin-release.p12 -storetype PKCS12 -alias wangfin -keyalg RSA -keysize 4096 -validity 36500 -dname "CN=WangFin" -storepass:env KEYSTORE_PASSWORD`.
  - Run `chmod 600` on both files.
  - Append `WANGFIN_CERT_SHA256`: the `SHA256:` line of `keytool -list -v`, lowercased, with the colons removed.

- [ ] **Step 6: The owner backs the key up in Bitwarden, and restores it once as a test.** This step needs the owner. Run it in the owner's own terminal (an SSH session to the build host), not through the agent, so no secret enters the conversation.
  - **Back up:**
    - The owner copies `wangfin-release.p12` **and** `signing.env` to their laptop with `scp`.
    - The owner adds the `.p12` to Bitwarden, as a file attachment or as base64 text in a secure note, along with the `KEYSTORE_PASSWORD` value read from `signing.env`.
    - Then the owner deletes the laptop copies.
  - **Restore test, using only what came out of Bitwarden:**
    - The owner downloads or decodes the `.p12` from Bitwarden and `scp`s it into their home folder on the build host as `restored.p12`.
    - The agent tells the owner the expected file `sha256sum` and certificate SHA-256. Neither is secret.
    - In their own terminal, the owner runs `sha256sum restored.p12`, then `keytool -list -v -keystore restored.p12`, and types the **Bitwarden** password at keytool's hidden prompt.
    - Expected: both values match.
    - The owner deletes `restored.p12`.

- [ ] **Step 7: Build and verify the first signed release.**
  - Run: `cd tools/wangfin && uv run wangfin-build --revision 1 --repo ../..`
  - Expected:
    - it prints `verified com.wangfin.androidtv 20029901 0.20.2-wangfin.1`;
    - `$HOME/.local/share/wangfin/apks/wangfin-0.20.2-wangfin.1.apk` and its `.sha256` exist.

- [ ] **Step 8: Codex review, then commit** the code only (no key material), with explicit paths:

```bash
git add tools/wangfin/wangfin_tools/apk.py tools/wangfin/wangfin_tools/build.py tools/wangfin/tests/test_apk.py tools/wangfin/tests/test_build.py tools/wangfin/tests/fixtures
git commit -m "Add the WangFin build-and-verify command"
```

---

### Task 6: First install, living room first (with the owner at home)

**Files:**
- Modify (local only, git-ignored): `local/household.md`. Record each Shield's MAC, current IP and installed version.

**Interfaces:**
- Consumes: the APK from Task 5, and `$HOME/.local/share/android-sdk/platform-tools/adb` (Task 1). Below, `adb` means that path.

- [ ] **Step 1: Find the Shields** without printing the household network.
  - Ping-sweep `<lan-subnet>` (from `local/household.md`) with output discarded, then run `ip neigh | grep -i -- "<bedroom-shield-mac>"`. Report only the bedroom address, never the sweep or the full neighbour table.
  - For the living room, try its last known address and confirm it in Step 2 with `adb -s <ip>:5555 shell settings get global device_name`.

- [ ] **Step 2: Authorize the build host, in one go with the owner.**
  - While the owner watches the TVs, run `adb connect <ip>:5555` for both Shields.
  - At the same moment, ask the media server's admin session to run `adb connect` to the bedroom Shield, so its prompt appears too (design §10).
  - The owner accepts every "allow this computer" prompt.
  - Expected: `adb devices` lists both Shields as `device`, and the media server's admin session confirms it is authorized.

- [ ] **Step 3: Install on the living room Shield, next to the official app.**
  - Run: `adb -s <living>:5555 install $HOME/.local/share/wangfin/apks/wangfin-0.20.2-wangfin.1.apk && adb -s <living>:5555 shell dumpsys package com.wangfin.androidtv | grep -E 'versionCode=|versionName=' && adb -s <living>:5555 shell pm list packages org.jellyfin.androidtv`
  - Expected: `versionCode=20029901`, `versionName=0.20.2-wangfin.1`, and `package:org.jellyfin.androidtv` is still listed.

- [ ] **Step 4: Look at it.**
  - Launch it: `adb -s <living>:5555 shell monkey -p com.wangfin.androidtv -c android.intent.category.LEANBACK_LAUNCHER 1`
  - Capture the Android TV home row and the app's first screen with `adb -s <living>:5555 exec-out screencap -p`, save them to the session scratch folder (never the repository), and `Read` both images.
  - Expected: the WangFin banner, name, icon and top-bar logo.
  - The known leftovers are the startup caption `jellyfin-androidtv …` and Settings' "Jellyfin app version" heading. Plan 3 removes them.

- [ ] **Step 5: The owner signs in and tries it in the living room.**
  - The owner adds the server at `http://<media-server-lan-ip>:8096`, and signs each profile in with Quick Connect from their phone.
  - The owner sets WangFin's settings to match the official app's, for example refresh-rate switching (design §10).
  - The owner plays one 4K HDR movie and one H.264 episode.
  - Expected: both play with no error, and the owner confirms.
  - The owner turns off the **official** app's Android TV home-screen channels (design §8.7, §10). The official app stays installed as the fallback.

- [ ] **Step 6: Prove a downgrade works** (design §8.9, steps 5–6).
  - Build revision 2: `cd tools/wangfin && uv run wangfin-build --revision 2 --repo ../..`.
  - Install it with `adb -s <living>:5555 install -r …/wangfin-0.20.2-wangfin.2.apk`.
  - Downgrade with `adb -s <living>:5555 install -r -d …/wangfin-0.20.2-wangfin.1.apk`.
  - Expected: `dumpsys package` shows `versionCode=20029901`, and the profiles are still signed in, so app data was kept.
  - Reinstall revision 2 to finish.
  - **If the downgrade is refused:** try the other rollback route right here. A rollback has to be enabled *at the upgrade it undoes*:
    1. Build revision 3.
    2. Upgrade from revision 2 with `adb -s <living>:5555 install -r --enable-rollback …/wangfin-0.20.2-wangfin.3.apk`.
    3. Confirm a rollback is actually available: `adb -s <living>:5555 shell dumpsys rollback` lists one for `com.wangfin.androidtv`. Android 11 can complete the install even when enabling the rollback failed.
    4. Then run `adb -s <living>:5555 shell pm rollback-app com.wangfin.androidtv`.
    5. Expected: revision 2 again, with data kept.
    6. If this is the route that works, **every** later upgrade must use `--enable-rollback` and check afterwards that the rollback is available. If it isn't, stop upgrading that device and tell the owner (design §11). That covers plan 6's pipeline and the hand installs in plans 2–5. Record it in `docs/wangfin/HOOKS.md`'s notes and in the roadmap.
  - **The bedroom step waits** until one rollback route has worked. Record which one, and the revision installed, for plan 6.

- [ ] **Step 7: Bedroom, only after the living room passed.**
  - Install revision 2 the same way.
  - The owner signs the profiles in, and matches WangFin's settings to the official app's, for example the max streaming bitrate.
  - Turn off the official app's channels there too.
  - Expected: `versionCode=20029902` and the owner sees WangFin's home screen. No playback test there.

- [ ] **Step 8: Record what was installed** in `local/household.md`: MACs, IPs and versions. Don't commit it; git ignores the file.

---

### Task 7: Finish the plan

**Files:**
- None new.

- [ ] **Step 1: Run everything once more.**
  - Run: `cd tools/wangfin && uv run pytest -v && uv run ruff check . && uv run ruff format --check . && cd ../.. && ./gradlew :app:testDebugUnitTest`
  - Expected: all pass.

- [ ] **Step 2: Check that the branch touched only what this plan allows.**
  - Run: `git diff --stat main..plan-1-foundation -- . ':!tools/wangfin' ':!docs' ':!app/src/release'`
  - Expected: only `app/build.gradle.kts`.

- [ ] **Step 3: Scan for household details and stray files.**
  - Run: `git diff --name-only --diff-filter=A main..plan-1-foundation`
  - Expected: no `__pycache__`, `.pyc`, `.venv`, `egg-info` or key files. The only binaries are the expected PNGs.
  - Then search `git diff --text main..plan-1-foundation` with `grep -c` for every real value in `local/household.md`, for IPv4 and MAC patterns, and for `/home/`. Report only the counts, never the matching lines.
  - Expected: every count is 0.

- [ ] **Step 4: Whole-branch Codex review, then fast-forward `main` and push.** The owner has authorized publishing this repository.

```bash
git switch main && git merge --ff-only plan-1-foundation && git push origin main
```

- [ ] **Step 5: Report to the owner.** Cover the JDK, command-line tools and build-tools versions, the installed versions on each Shield, the screenshots, the downgrade result, and anything that deviated from this plan.
