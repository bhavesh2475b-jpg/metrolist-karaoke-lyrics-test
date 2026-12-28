# Metrolist — Karaoke & Animated Lyrics Test Build

Test `arm64-v8a` debug build of [Metrolist](https://github.com/MetrolistGroup/Metrolist) (`743a0fdbab27db6d5003f37505e2625be7c4d9c2`, `v14.2.1`, package `com.metrolist.music.debug`) integrating:

- **Karaoke / Vocal Separation Engine** from [Lelonio/Square](https://github.com/Lelonio/Square) (LiteRT `2.4.2`, GPU MDX-Net 15 MB & CPU Spleeter 39 MB downloaded on demand)
- **Animated Lyrics Engine** from [Lelonio/Square](https://github.com/Lelonio/Square) (word/letter spring animation ported from [Spicy Lyrics](https://github.com/Spikerko/spicy-lyrics), with proportional word timing estimation for line-synced lyrics)

## Downloads

- **[Metrolist-karaoke-lyrics-arm64-debug.apk](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/Metrolist-karaoke-lyrics-arm64-debug.apk)** (57,866,274 bytes, `arm64-v8a`)
  - SHA-256: `35bf4c33755fb2793128d3552e5614aa7b8fab81b1c3507be0e0a68ee3216012`
- **[metrolist-karaoke-lyrics-sources.zip](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/metrolist-karaoke-lyrics-sources.zip)** — patch + all added Kotlin source files (GPL-3.0-or-later / AGPL-3.0)

## How to Test

1. Install the APK (can be installed alongside regular Metrolist because its package ID is `com.metrolist.music.debug`).
2. Play a song and open **Lyrics** — Square Animated lyrics are on by default.
3. Tap the floating **Mic** button (bottom-right) to adjust **Karaoke** / **A cappella**, pick **GPU (15 MB)** or **CPU (39 MB)** model, switch **Square Animated** / **Classic**, and change **Syllable** / **Word** / **Line** sync mode.
