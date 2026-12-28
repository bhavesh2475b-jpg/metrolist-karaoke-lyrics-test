# BTMix — Karaoke & BTMix Animated Lyrics Builds

`arm64-v8a` builds of [BTMix](https://github.com/bhavesh2475b-jpg/BTMix) integrating:

- **Karaoke / Vocal Separation Engine** (LiteRT `2.4.2`, GPU MDX-Net 15 MB & CPU Spleeter 39 MB downloaded on demand)
- **BTMix Animated Lyrics Engine** (word/letter spring animation with automatic proportional word timing for line-synced lyrics)

## Latest: BTMix Signed Release Build (v3 — 19 MB)

- **Package name:** `com.btmix.music` (`BTMix`, installs cleanly alongside Metrolist)
- **[BTMix-karaoke-lyrics-arm64-release.apk](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/BTMix-karaoke-lyrics-arm64-release.apk)** (`arm64-v8a`, R8 + resource shrunk + Baseline Profile, ~19 MB)
  - SHA-256: `0cf17be82e125b37e4a8d9806300b935f49c2930010ba3933cfa35ccef3650cc`
- **[btmix-karaoke-lyrics-sources.zip](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/btmix-karaoke-lyrics-sources.zip)** — patch + added Kotlin files (GPL-3.0-or-later / AGPL-3.0)

### Features
- **Settings → Lyrics → Display:** `Lyrics engine` (`BTMix Default` / `BTMix Animated`) and `BTMix sync mode` (`Syllable` / `Word` / `Line`).
- **Settings → Player → Karaoke (vocal separation):** `Enable karaoke mode`, `Show vertical sliders on lyrics page`, `Karaoke model` (`Quality GPU · 15 MB` / `Light CPU · 39 MB`), `A cappella (vocals only)`, and `Vocal separation strength`.
- **Lyrics page 3-dot menu:** Same toggles, vertical slider toggle, model switch, strength slider, and live download/ready status.
- **Adaptive Apple Music-style vertical sliders on the lyrics page:** Dynamically follow each song's `MaterialTheme.colorScheme` (and Liquid Glass when active) with `playerControlBlend()`, distinct icons (**♫ Karaoke** / **((mic)) Vocals**), clear labels, and haptic boundary ticks.

## Previous Debug Builds
- [BTMix-karaoke-lyrics-arm64-debug.apk](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/BTMix-karaoke-lyrics-arm64-debug.apk) (`com.btmix.music.debug`, 53.3 MB)
- [Metrolist-karaoke-lyrics-arm64-debug.apk](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/Metrolist-karaoke-lyrics-arm64-debug.apk) (`com.metrolist.music.debug`, 55.2 MB)
