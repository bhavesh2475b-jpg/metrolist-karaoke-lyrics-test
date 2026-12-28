# Metrolist & BTMix — Karaoke & Animated Lyrics Test Builds

Test `arm64-v8a` debug builds integrating:

- **Karaoke / Vocal Separation Engine** from [Lelonio/Square](https://github.com/Lelonio/Square) (LiteRT `2.4.2`, GPU MDX-Net 15 MB & CPU Spleeter 39 MB downloaded on demand)
- **Animated Lyrics Engine** (word/letter spring animation ported from [Spicy Lyrics](https://github.com/Spikerko/spicy-lyrics), with proportional word timing estimation for line-synced lyrics)

## BTMix Build (v2 — BTMix Animated, Vertical Dials, Separate Package ID)

- **Package name:** `com.btmix.music.debug` (installs cleanly alongside Metrolist)
- **[BTMix-karaoke-lyrics-arm64-debug.apk](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/BTMix-karaoke-lyrics-arm64-debug.apk)** (`arm64-v8a`, ~54 MB)
  - SHA-256: `dd9f25b2a729a042037247dc6213d71be230e95c4ec60903faf84eb36cbd627f`
- **[btmix-karaoke-lyrics-sources.zip](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/btmix-karaoke-lyrics-sources.zip)** — patch + added Kotlin files (GPL-3.0-or-later / AGPL-3.0)

### Where to find the options in BTMix
- **Settings → Lyrics → Display:** `Lyrics engine` (`BTMix Default` / `BTMix Animated`) and `BTMix sync mode` (`Syllable` / `Word` / `Line`).
- **Settings → Player → Karaoke (vocal separation):** `Enable karaoke mode`, `Show vertical sliders on lyrics page`, `Karaoke model` (`Quality GPU · 15 MB` / `Light CPU · 39 MB`), `A cappella (vocals only)`, and `Vocal separation strength`.
- **Lyrics page 3-dot menu:** All of the same toggles, vertical slider toggle, model switch, strength slider, and live model download/ready status.
- **Lyrics page (when karaoke enabled & vertical sliders on):** Apple Music-style **Karaoke** and **A cappella** vertical capsule dials in the bottom-right corner.

## Upstream Metrolist Build

- **[Metrolist-karaoke-lyrics-arm64-debug.apk](https://github.com/bhavesh2475b-jpg/metrolist-karaoke-lyrics-test/raw/main/Metrolist-karaoke-lyrics-arm64-debug.apk)** (`arm64-v8a`, `v14.2.1`, ~55.2 MB)
  - SHA-256: `35bf4c33755fb2793128d3552e5614aa7b8fab81b1c3507be0e0a68ee3216012`
