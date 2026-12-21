# phalanx-releases

This repo is the release and update feed for Phalanx desktop builds. The source lives in `wenTheRealBrokerage/phalanx` (private). This repo is public so that installed apps can read updates without a token. Keep source code, build scripts and secrets out of it. The only tracked files are this one and `README.md`.

## How the feed works

- A Phalanx build gets its feed at build time from `T3CODE_DESKTOP_UPDATE_REPOSITORY=wenTheRealBrokerage/phalanx-releases`. The packaged app's `Contents/Resources/app-update.yml` then reads `provider: github`, `owner: wenTheRealBrokerage`, `repo: phalanx-releases`, `releaseType: release`.
- The app's updater (electron-updater) reads `latest-mac.yml` from the newest published, non-prerelease release. Drafts are invisible to it, so a draft is a safe place to stage a release.
- Nightly builds (versions ending `-nightly.<date>.<n>`) would use prereleases and a `nightly` channel. None exist yet.

## How a release goes here

1. In the `phalanx` repo, on the commit being released (normally `main`):
   ```sh
   . ~/.cargo/env
   T3CODE_DESKTOP_UPDATE_REPOSITORY=wenTheRealBrokerage/phalanx-releases vp run dist:desktop:dmg
   ```
   This writes to `release/`: `Phalanx-<version>-<arch>.dmg`, `.zip`, both `.blockmap` files, and `latest-mac.yml`.
2. Check the build: mount the DMG and confirm the bundle id is `com.testudoforge.phalanx` and `app-update.yml` points at this repo.
3. Create a **draft** release tagged `v<version>` with exactly those five files (not `builder-debug.yml`):
   ```sh
   gh release create v<version> -R wenTheRealBrokerage/phalanx-releases --draft \
     --title "Phalanx <version>" --notes "..." \
     Phalanx-<version>-arm64.dmg Phalanx-<version>-arm64.dmg.blockmap \
     Phalanx-<version>-arm64.zip Phalanx-<version>-arm64.zip.blockmap latest-mac.yml
   ```
   The tag is created on `main` only when the release is published.
4. Wen publishes. An agent never publishes, deletes or edits a published release unless Wen asks in so many words. Publishing pushes the update to every installed app.

## Rules

- Never replace or rename files on a published release: `latest-mac.yml` holds their sha512 hashes, so a mismatch breaks updates. Ship a new version instead.
- The version comes from `apps/desktop/package.json` in `phalanx`. Each release needs a version higher than the last one, or installed apps won't see it.
- Builds are unsigned until Apple signing is set up (phalanx ROADMAP 4.4). macOS will not install an update the app downloads itself until then.
