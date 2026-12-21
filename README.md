# Phalanx releases

Built releases of [Phalanx](https://github.com/wenTheRealBrokerage/phalanx), an unofficial fork of T3 Code that can continue a usage-limited thread on another Claude account. This repo holds no source code: only release files, and the update feed the Phalanx desktop app reads.

## Install (macOS, Apple silicon)

1. Download `Phalanx-<version>-arm64.dmg` from the latest [release](../../releases).
2. Open it and drag Phalanx into Applications.

Builds are not yet signed with an Apple Developer ID, so macOS blocks the app the first time you open it. Clear the block with:

```sh
xattr -dr com.apple.quarantine /Applications/Phalanx.app
```

Until builds are signed, the app cannot install updates itself: download and open the new DMG by hand.

Phalanx shares its data with T3 Code (`~/.t3`), so don't run both apps at the same time.
