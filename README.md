# SERA releases

Signed downloads of [SERA](https://github.com/realbakari/SERA-releases/releases/latest) for macOS, and the feed SERA reads to update itself.

## Download

**[Download SERA for Mac](https://github.com/realbakari/SERA-releases/releases/latest/download/SERA.dmg)** — always the newest version.

Open the disk image and drag SERA to Applications. SERA needs macOS 26 or later on a Mac with Apple silicon.

Every earlier version is on the [Releases](https://github.com/realbakari/SERA-releases/releases) page.

## How updates work

Once SERA is installed you don't need to come back here. SERA checks for a new version about once a day and offers it to you; you can also choose **SERA › Check for Updates…** at any time, or change how updates behave in **Settings › General › Updates**.

- [`appcast.xml`](appcast.xml) is the update feed. It lists each version, its release notes, and where to download it. SERA reads it from <https://realbakari.github.io/SERA-releases/appcast.xml>.
- Each update is a zip attached to a release in this repository.
- Every build is signed with a Developer ID certificate and notarized by Apple.
- Every update is also signed with an EdDSA key that only SERA's developer holds. SERA checks that signature before it installs anything, so a download that has been altered, or that comes from anywhere else, is refused.

## What is in this repository

Only the update feed and this page. The downloads themselves are attached to the releases. SERA's source code is not here.
