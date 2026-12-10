# SettleIn

Set up a new Mac in one download.

Pick the apps you want on settlein.dev and download SettleIn. Open it, and
it downloads, verifies and installs every app you picked into /Applications.

Status: planning v0.1.0. Nothing to install yet.

## How it works

1. Pick apps on settlein.dev.
2. Download SettleIn. Its name lists your picks, like Ninite.
3. Open it. It fetches each app from the vendor's own URL, checks the
   checksum and the developer signature, and installs it.

SettleIn reads Homebrew's public cask data to find official download URLs.
It never runs Homebrew.

## Requirements

Apple silicon Mac, macOS 14 or later.
