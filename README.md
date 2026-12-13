<div align="center">

# Meluno

**A music player that takes the colour of the song.**

An offline-first, plugin-based music player for Android, built with Flutter.

![Flutter](https://img.shields.io/badge/Flutter-3.44-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.12-0175C2?logo=dart&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![State](https://img.shields.io/badge/State-Riverpod-4F46E5)
![Database](https://img.shields.io/badge/Database-Drift%20%2F%20SQLite-003B57?logo=sqlite&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active%20development-orange)

[Demo video](#demo) · [Features](#features) · [Architecture](#architecture) · [Engineering challenges](#engineering-challenges) · [Contact](#about-the-author)

</div>

---

> **About this repository.** This repo is **documentation only**. The source code
> lives in a private repository. This README is a complete technical walkthrough
> of the project, and I'm happy to give a live code walkthrough or grant
> temporary read access to reviewers on request. See [Contact](#about-the-author).

## Contents

1. [Overview](#overview)
2. [Demo](#demo)
3. [Features](#features)
4. [Architecture](#architecture)
5. [Key design decisions](#key-design-decisions)
6. [Data model](#data-model)
7. [Cloud sync design](#cloud-sync-design)
8. [Engineering challenges](#engineering-challenges)
9. [Tech stack](#tech-stack)
10. [Quality and verification](#quality-and-verification)
11. [Roadmap](#roadmap)
12. [Known limitations](#known-limitations)
13. [Credits](#credits)
14. [About the author](#about-the-author)

---

## Overview

Meluno began as an attempt to revive the aging open-source Spotube app. Its
dependency tree had decayed (many git-pinned forks) and extraction of streaming
sources kept breaking, so I decided on a **clean rewrite on current
dependencies** instead of patching.

The result plays your **own music library, offline**, can **sync it across
devices through your own Google Drive**, and is structured so new music sources
can be added as **plugins** rather than rewrites. The name comes from its
signature feature: the interface re-tints itself from the cover art of the song
that's playing.

**Goals**

- Fast, reliable local playback that never depends on a network.
- An architecture where an unreliable source can fail without taking the app
  down.
- Data-integrity-first sync: never destroy, always deduplicate.
- A polished, modern interface rather than a utility-grade one.

## Demo

| | |
|---|---|
| ![Home](docs/screenshots/home.jpg) | ![Player](docs/screenshots/player.jpg) |
| **Home** | **Full player** |
| ![Library](docs/screenshots/library.jpg) | ![Dark theme](docs/screenshots/dark.jpg) |
| **Library** | **Dark theme** |

**Demo video:** Not currently published.

## Features

Status key: ✅ working and tested on a physical device · 🚧 implemented or in progress, still being verified · ⏸ built but switched off

### Playback and library

| Feature | Status |
|---|---|
| Import individual audio files and recursively scan folders | ✅ |
| Background playback with lock-screen and notification controls | ✅ |
| Queue: shuffle, repeat (off / all / one), jump, drag-to-reorder, swipe-to-remove | ✅ |
| Sleep timer (countdown or end of current track) | ✅ |
| Persistent library that survives app restarts and updates | ✅ |
| Browse by artists, albums and folders; sort by title, artist, album, duration or date added | ✅ |
| Unified search across all registered sources | ✅ |
| Playlists with generated mosaic thumbnails; rename, delete, reorder | ✅ |
| M3U playlist import and export | ✅ |
| Favourites and complete play history | ✅ |

### Discovery and insight

| Feature | Status |
|---|---|
| **On This Day**: tracks you played on today's date in earlier years | ✅ |
| **Smart playlists**: Most Played, Recently Added, Forgotten (not played in 30+ days) | ✅ |
| Per-track listening statistics, with a 12-month activity strip | ✅ |
| Track and file inspection (tags, path, size) | ✅ |

### Lyrics

| Feature | Status |
|---|---|
| Time-synced (LRC) lyrics with live line highlighting, fetched from an open lyrics API | ✅ |
| Manual lyrics override: paste plain or LRC text, with automatic format detection | ✅ |

### Interface

| Feature | Status |
|---|---|
| Light and dark Material 3 themes with persistent choice | 🚧 |
| Per-song accent colour extracted from embedded cover art | 🚧 |
| Embedded cover-art extraction from local audio files | 🚧 |
| Master animation toggle (press feedback, play/pause morph, equalizer) | 🚧 |
| Full redesign of every screen on the new design system | 🚧 |
| Appearance settings: font scale, corner radius, glow, tile height, remaining-time display | ✅ |

### Cloud and integrations

| Feature | Status |
|---|---|
| **Bidirectional Google Drive sync**, hash-deduplicated (see [design](#cloud-sync-design)) | 🚧 |
| YouTube source plugin | ⏸ upstream extraction libraries are currently broken |
| Discord Rich Presence, Last.fm scrobbling | ⏸ implemented, deliberately disabled |

## Architecture

```mermaid
flowchart TB
  subgraph UI["UI layer — Flutter, Material 3"]
    Shell["Shell: drawer · bottom nav · mini player"]
    Pages["Pages: Home · Tracks · Albums · Playlists · Queue"]
    Player["Full player: waveform · lyrics · sleep timer"]
  end

  subgraph State["State — Riverpod notifiers"]
    PC["Player"]
    QC["Queue"]
    LIB["Library · Favourites · Playlists"]
    SYNC["Cloud sync"]
  end

  subgraph Core["Core services"]
    PB["Playback service — media_kit"]
    AH["Audio handler — lock screen / notification"]
    REG["Plugin registry"]
  end

  subgraph Sources["Source plugins"]
    LOC["Local files"]
    YT["YouTube — parked"]
  end

  DB[("Drift / SQLite")]
  DRIVE["Google Drive API v3"]

  Shell --> PC
  Pages --> LIB
  Player --> QC
  PC --> PB
  QC --> PB
  PB --> AH
  PB --> REG
  REG --> LOC
  REG -.-> YT
  LIB --> DB
  LOC --> DB
  SYNC --> DB
  SYNC --> DRIVE
```

**Layers**

- **UI layer.** Stateless-leaning widgets that watch Riverpod state. Screens
  contain no business logic.
- **State layer.** Notifiers own behaviour: queue ordering, repeat rules, sleep
  timer, favourites, settings. Cross-cutting events (for example "the library
  changed") are broadcast streams, so screens subscribe instead of polling.
- **Core services.** One playback service wraps the audio engine. A bridge
  exposes playback state to the operating system's media controls. A registry
  owns all source plugins.
- **Plugins.** Each source implements one interface: search, resolve a stream
  and optionally supply lyrics or recommendations. The core never inspects
  source-specific data, so adding a source doesn't touch playback code.

## Key design decisions

| Decision | Why | Trade-off accepted |
|---|---|---|
| **Plugin interface with a failure-isolating registry** | The previous app broke whenever one source broke. A source that fails to initialise is skipped, never fatal. | A little indirection on the search and playback path |
| **Self-contained track snapshots** in playlist, history and favourite rows | One list can mix tracks from different sources and still renders if a source is later removed. | Some duplicated metadata in the database |
| **Riverpod notifiers** over widget-local state | Playback, queue and settings are shared by many screens and must survive navigation. | Slightly more ceremony per feature |
| **Shuffle through a play-order permutation** | The track list and the play order stay independent, so reordering or removing items stays correct with shuffle on or off. | Queue operations must translate between two index spaces |
| **Content-hash sync instead of filename or timestamp matching** | Renamed or moved files aren't re-uploaded, and two devices with the same song never create duplicates. | The first sync must hash the whole library |
| **Non-destructive conflict policy** | If a file's content differs, both versions are kept. A personal library should never silently lose a file. | Edited versions of one song coexist instead of merging |
| **OAuth refresh token in a local config, no in-app sign-in** | The in-app sign-in flow was fragile across a breaking library redesign. A stored token lets sync run silently, and switching Drive accounts means replacing three values. | Credentials must be kept out of version control |
| **No live full-screen blur, no looping animation over a blur** | Live blur filters are re-run on the GPU every frame, which is expensive on mid-range phones. Effects are cached layers animated with opacity or translation only. | A slightly less "glassy" look |

## Data model

Local persistence uses **Drift on SQLite** with explicit, versioned migrations
(currently **5 schema versions**), so existing installs upgrade in place without
data loss.

| Table | Purpose |
|---|---|
| `LocalTracks` | Indexed audio files: title, artists, album, duration, path, date added |
| `Playlists` / `PlaylistEntries` | Playlists and their ordered, snapshot-based entries (cascade delete) |
| `PlayHistory` | One row per play, powering Recently Played, On This Day and statistics |
| `Favorites` | Favourited tracks, keyed by track id so toggling is idempotent |
| `ManualLyrics` | User-supplied lyrics overrides that take priority over fetched ones |
| `CloudSyncFiles` | Per-track sync bookkeeping: content hash, file modified-time, Drive file id |

## Cloud sync design

The same rule is applied in both directions: **a song is identified by the hash
of its bytes**, not by its name or location.

```mermaid
flowchart LR
  A["List Drive folder, paginated"] --> B["Set of Drive MD5s"]
  C["Hash local files, streamed and cached by mtime"] --> D["Set of local MD5s"]
  B --> E{"Local hash in Drive?"}
  D --> E
  E -- "No" --> F["Upload"]
  E -- "Yes" --> G["Skip"]
  B --> H{"Drive hash in local library?"}
  D --> H
  H -- "No" --> I["Download and index into library"]
  H -- "Yes" --> J["Skip"]
```

**Guarantees**

- **No duplicates.** Identical content is never transferred twice, even when the
  file has been renamed.
- **Minimal transfers.** After a first sync, only genuinely new songs move in
  either direction.
- **Nothing is overwritten.** Differing content is stored as a separate file.
- **Failures are isolated.** One failed transfer is counted and reported; the
  rest of the sync continues.
- **Offline-first.** Downloaded songs are indexed through the same pipeline as
  manually imported files, so they're searchable and playable offline.
- **Scales past 1,000 files.** Drive listings are paginated, so large libraries
  aren't silently truncated (which would otherwise cause re-uploads).
- **Memory-safe hashing.** Files are streamed through the hash function rather
  than loaded whole, and hashes are cached against file modified-time so
  unchanged files are never re-read.

Access uses the restricted `drive.file` scope. The app can access files it creates and files the user explicitly opens or shares with it through an eligible picker/selection flow; it does not request unrestricted access to the user's entire Drive.

## Engineering challenges

### 1. Device restarts under graphics load
Dragging the seek bar on a test phone caused a **full device reboot**, not just
an app crash, which pointed at GPU or memory pressure rather than a Dart
exception. The cause was a combination of a full-screen blur filter and an
animated shadow blur, both re-running on the GPU every frame.
*Approach:* the heavy effects were redesigned as cached layers animated only by
opacity or translation; a tiny image stretched across the screen replaced the
live blur; seek events were throttled so a drag produces a few seeks per second
instead of dozens, with a guaranteed final seek; and artwork decoding got a
size-bounded LRU cache.

### 2. Stale screens
Tabs kept alive in an `IndexedStack` loaded their data once and never refreshed
after imports or favourites changed. Rather than force rebuilds, the data layer
now publishes change streams that screens subscribe to.

### 3. A breaking change in a core dependency
The Google sign-in package had just been redesigned (a new singleton API with
authentication and authorization split apart), invalidating most tutorials. I
researched the new model and built against it, then simplified further by moving
to a stored-refresh-token flow, removing an entire class of platform
configuration (signing fingerprints, client types).

### 4. Android storage fragmentation
Media permissions differ before and after Android 13, and one OEM build
mis-resolved the generic permission mapping on a real Android 11 device. The app
now branches on the SDK version explicitly instead of trusting the abstraction.

### 5. Toolchain compatibility
Resolving incompatible combinations of Gradle, the Android Gradle Plugin, Kotlin
and the JDK; R8 release-build failures from missing keep rules; and a core
library desugaring conflict caused by declaring two overlapping artifacts.

### 6. Knowing when to stop
YouTube extraction was failing across several open-source libraries (streams
resolved, then returned HTTP 403). After systematic elimination I documented the
evidence and **parked the feature behind the plugin interface** instead of
shipping something unreliable. This is exactly the failure mode the plugin
architecture was designed to contain.

## Tech stack

| Area | Technology |
|---|---|
| Framework | Flutter 3.44, Dart 3.12, Material 3 |
| State management | Riverpod, flutter_hooks |
| Audio | media_kit (libmpv), audio_service |
| Persistence | Drift (SQLite), shared_preferences, flutter_secure_storage |
| Files and metadata | file_picker, audio_metadata_reader, permission_handler, device_info_plus, path_provider |
| Networking and cloud | Dio, lrclib REST API, Google Drive API v3, OAuth2 (googleapis_auth), crypto (MD5) |
| UI | google_fonts, iconsax_plus, custom painters (waveform seek bar) |
| Build and tooling | Gradle, Android Gradle Plugin, Kotlin, JDK 21, R8/ProGuard, build_runner, drift_dev |

## Quality and verification

- Features are verified by **manual testing on physical Android devices**,
  including an Android 11 device and a newer Android 13+ device, in both debug
  and release builds.
- Database changes ship with **explicit migrations** and are tested by upgrading
  an existing install rather than reinstalling.
- Unreliable external dependencies are treated as expected to fail: plugin
  initialisation, lyrics lookups and sync transfers are all wrapped so a failure
  degrades one feature, not the app.
- An automated test suite is **not yet in place** and is on the roadmap.

## Roadmap

- [ ] Finish porting every screen to the new design system
- [ ] Automated tests for the queue engine and sync decision logic
- [ ] Verify cloud sync across multiple physical devices
- [ ] Equalizer and audio effects
- [ ] Home-screen widget with playback controls
- [ ] Desktop support (Windows and Linux)
- [ ] Revisit the YouTube source once a stable extractor exists

## Known limitations

- **Android only** for now; desktop and iOS are not started.
- **Cloud sync matches identical files only.** A different rip, bitrate or edited
  tags produces different bytes, so both versions are kept.
- **Deleting a song doesn't propagate.** Sync only adds; a song deleted on one
  device but still in Drive will be downloaded again.
- **Tag editing** is not supported yet; metadata is read-only.
- Streaming sources are not available while the YouTube plugin is parked.

## Credits

- Originally inspired by **[Spotube](https://github.com/KRTirtho/spotube)**.
  Meluno is an independent rewrite and shares no code with it.
- Interface design is **inspired by [Namida](https://github.com/namidaco/namida)**,
  an open-source music player. It is an independent implementation, not a copy.
- Lyrics are provided by **[LRCLIB](https://lrclib.net)**, a free community
  lyrics database.
- Built on the excellent [media_kit](https://github.com/media-kit/media-kit),
  [audio_service](https://pub.dev/packages/audio_service),
  [Riverpod](https://riverpod.dev) and [Drift](https://drift.simonbinder.eu).
- Developed with AI assistance for implementation and debugging; architecture
  decisions, device testing and integration were mine.

## About the developer

**Jaydeep Poojary** · Flutter Developer · Navi Mumbai, India

- Portfolio: https://jaydeep-portfolio-5yb.pages.dev/
- LinkedIn: https://www.linkedin.com/in/jaydeep-poojary-218186279
- GitHub: https://github.com/JaydeepPoojary
- Email: www.jaydeeppoojary2001@gmail.com

The source code for this project is maintained in a private repository. For a walkthrough or code discussion, please reach out through LinkedIn or email.

---

## License

All Rights Reserved.

See [LICENSE](LICENSE) for details.
