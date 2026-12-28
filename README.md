# Metrolist & BTMix — Karaoke & Animated Lyrics Test Builds

Test `arm64-v8a` debug builds integrating:

- **Karaoke / Vocal Separation Engine** from [Lelonio/Square](https://github.com/Lelonio/Square) (LiteRT `2.4.2`, GPU MDX-Net 15 MB & CPU Spleeter 39 MB downloaded on demand)
- **Animated Lyrics Engine** from [Lelonio/Square](https://github.com/Lelonio/Square) (word/letter spring animation ported from [Spicy Lyrics](https://github.com/Spikerko/spicy-lyrics), with proportional word timing estimation for line-synced lyrics)

## BTMix Build (Optional Settings + Lyrics 3-Dot Menu)

Base: [bhavesh2475b-jpg/BTMix](https://github.com/bhavesh2475b-jpg/BTMix) (`471b852`, `v14.2.0`, `com.metrolist.music.debug`)

- **[BTMix-karaoke-lyrics-arm64-debug.apk](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/BTMix-karaoke-lyrics-arm64-debug.apk)** (`arm64-v8a`, ~54 MB)
  - SHA-256: `cc4456858921557ecb0a6f0445ba983e060a9d8102ba946f2bed12c2c960f67d`
- **[btmix-karaoke-lyrics-sources.zip](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/btmix-karaoke-lyrics-sources.zip)** — patch + added Kotlin files (GPL-3.0-or-later / AGPL-3.0)

### Where to find the options in BTMix
- **Settings → Lyrics → Display:** `Lyrics engine` (`BTMix Default` / `Square Animated`) and `Square sync mode` (`Syllable` / `Word` / `Line`).
- **Settings → Player → Karaoke (vocal separation):** `Enable karaoke mode`, `Karaoke model` (`Quality GPU · 15 MB` / `Light CPU · 39 MB`), `A cappella (vocals only)`, and `Vocal separation strength`.
- **Lyrics page 3-dot menu:** All of the same toggles, model switch, strength slider, and live model download/ready status.

## Upstream Metrolist Build

- **[Metrolist-karaoke-lyrics-arm64-debug.apk](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/Metrolist-karaoke-lyrics-arm64-debug.apk)** (`arm64-v8a`, `v14.2.1`, ~55.2 MB)
  - SHA-256: `35bf4c33755fb2793128d3552e5614aa7b8fab81b1c3507be0e0a68ee3216012`
- **[metrolist-karaoke-lyrics-sources.zip](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/metrolist-karaoke-lyrics-sources.zip)**
