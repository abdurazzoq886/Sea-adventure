# Sea adventure

An original, fully playable, kid-friendly underwater adventure for **Android, Linux and PC**.
Pilot **Nur**, a cheerful little submarine, through eight ocean worlds: collect pearls, dodge sea
creatures, manage your oxygen and discover real ocean facts hidden inside golden shells.

Built with React + TypeScript + Vite and a hand-authored Canvas 2D engine. All artwork, animation,
music and sound effects are generated in-house — no third-party game assets, no ads, no tracking, no
accounts and no extra permissions. The whole game works offline.

| Platform | Delivery |
|---|---|
| **PC / Mac browser** | Widescreen desktop shell with navigation rail, mission panel, keyboard + mouse controls, fullscreen |
| **Android** | Installable PWA (Chrome → *Install app*); native **APK** produced by the included Capacitor pipeline |
| **Linux** | Installable PWA **and** a real Debian package: `release/dengiz-sarguzashtlari_1.0.0_all.deb` |

---

## 1. What changed for PC

The game is no longer a phone-sized frame on desktop. From **1024 px wide** it becomes a proper
desktop application:

- **Widescreen game stage** with a persistent left **navigation rail** (home, levels, journal,
  how-to, settings, expedition log, fullscreen, sound, install).
- **Live mission panel** beside the gameplay: progress, pearls, oxygen, hearts, best score,
  objectives with live check-offs, reef life and keyboard shortcuts.
- **Mouse steering** (click/drag anywhere) plus **WASD / arrow keys**; `P`/`Esc` pause,
  `R` retry, `N` next level after a win.
- **Fullscreen** toggle, hover states, visible focus rings, scrollbars and native cursor changes.
- **Reef briefing** on the main menu: target pearls, air supply, creatures to spot, hidden facts and
  a desktop controls card.
- **Two-column** level map, sea journal, how-to and settings; scrollable result and pause dialogs
  that fit short screens.
- Resolution-aware canvas: corrected DPR for large displays, capped world bounds so ultrawide
  monitors don't trivialise the game, and keyboard hints instead of touch hints.
- The same screens reflow back to the original portrait, touch-first layout on phones.

## 2. Game concept & mechanics

| | |
|---|---|
| Genre | Side-scrolling underwater adventure with levels and star ratings |
| Audience | Children 4+ and families; educational |
| Content | 8 reefs, 14 real ocean facts, original audio |
| Session | ~50–82 seconds per level |
| Controls | Drag / mouse steer, or WASD + arrows; pause with `P`/`Esc` |

**Goal.** Reach the glowing reef gate before your air runs out.

**Collectibles**

| Item | Effect |
|---|---|
| Pearl | +50 points (+ combo up to +100), counts toward the pearl target |
| Air bubble | +24% oxygen, +20 points |
| Heart | Restores one heart (max 3) |
| Starfish | +35 points |
| Golden shell | +80 points and unlocks a real sea fact |

**Hazards.** Jellyfish, sea urchins, mines, crabs and rocks cost one heart, 7% oxygen and reset your
combo, followed by 1.5 s of invulnerability. Lose all hearts → hull failure; zero oxygen → out of
air. Both end the dive with a retry screen.

**Difficulty.** Reefs grow longer, faster and denser; obstacle types are introduced progressively
(urchins at level 2, mines at 3, crabs at 4). Air timers tighten and the current speeds up as you
travel.

**Stars (1–3 per level).** Reach the gate = 1 star minimum; ≥ 66 % of the pearl target = 2 stars;
100 % = 3 stars. Stars unlock the next reef. Best scores, stars, pearls, discovered facts and
settings persist in `localStorage`.

**Screens.** Splash, main menu (with desktop briefing), level map, gameplay with HUD, countdown,
pause, level complete, game over/retry, settings, how to play and sea journal.

## 3. Audio

A Web Audio synthesis engine generates everything live: pentatonic background music with echo,
filtered surf ambience with evolving pads, and distinct effects for pearls (pitch rises with the
combo), air refills, hearts, shells, hits, level completion and failure. Music, effects and ambience
have separate persisted volume sliders. Audio unlocks on the first interaction and suspends when the
app is backgrounded.

## 4. Project structure

```
index.html                     app shell, PWA metadata
capacitor.config.ts            native Android wrapper configuration
public/                        manifest, service worker, icons, .deb download
src/
  App.tsx                      app state, navigation, persistence, install flow, desktop shell
  game/
    types.ts                   shared data model
    levels.ts                  8 level configs + 14 facts + helpers
    engine.ts                  world, physics, spawning, collisions, scoring, HUD, rendering
    art.ts                     procedural ocean, creatures, submarine, collectibles, set pieces
    audio.ts                   Web Audio engine (music, SFX, ambience)
    storage.ts                 defensive save/load/reset
  screens/                     Splash, Menu, Levels, Game, Settings, HowTo, Journal
  components/                  DesktopRail, FullscreenButton, OceanBackdrop, ui, icons
  hooks/useDesktop.ts          responsive desktop detection
packaging/
  build-deb.mjs                real Debian package builder (dpkg-deb)
  build-apk.sh                 local Android APK pipeline (Capacitor + Gradle)
  patch-android.mjs            portrait lock, label, version bump
.github/workflows/build-apk.yml CI that compiles an installable APK
release/
  dengiz-sarguzashtlari_1.0.0_all.deb
```

## 5. Develop & build

Requires Node.js 20+.

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in dist/
npm run preview  # serve the built game
```

## 6. Linux `.deb` package

A **real, verified Debian binary package** is included:

```bash
sudo apt install ./release/dengiz-sarguzashtlari_1.0.0_all.deb
dengiz-sarguzashtlari          # or launch it from the app menu
```

The package installs the complete offline game to `/opt/dengiz-sarguzashtlari/game`, a launcher,
`/usr/bin/dengiz-sarguzashtlari`, a desktop entry and 192/512 px icons. The launcher opens the game
full-window in Chrome/Chromium app mode (Firefox and `xdg-open` fallbacks), with a dedicated profile
so progress is preserved. Declared dependency: any of `chromium`, `chromium-browser`,
`google-chrome-stable`, Brave, Edge or Firefox.

Rebuild it after changing the game:

```bash
npm run build
node packaging/build-deb.mjs          # → release/…_all.deb + dist/downloads/…
node packaging/build-deb.mjs 1.1.0    # custom version
```

Inspect it with `dpkg-deb -I release/dengiz-sarguzashtlari_1.0.0_all.deb` and
`dpkg-deb -c release/dengiz-sarguzashtlari_1.0.0_all.deb`. The same installer is available from the
in-game **Settings → Get the PC & Linux apps** card on the hosted site.

## 7. Android APK

The game is a static PWA and is wrapped with Capacitor. The build pipeline is complete, but a
compiled `.apk` binary is **not checked in**: this development sandbox has no JDK or Android SDK.
You can produce one in either of two ways:

### Option A — GitHub Actions (no local Android tools needed)

Push the repository and run **Actions → Build Android APK → Run workflow**. The workflow sets up
Node 20, Java 21 and Android SDK 35, builds the web game, generates the native shell, patches
portrait orientation/version and uploads an installable APK artifact. For a signed release, add
repository secrets `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` and
`ANDROID_KEY_PASSWORD`, then enable the *release* input.

### Option B — local machine with Android Studio / SDK

```bash
bash packaging/build-apk.sh                       # debug APK
VERSION=1.0.0 VERSION_CODE=1 RELEASE=1 bash packaging/build-apk.sh   # signed release (see script)
adb install -r release/dengiz-sarguzashtlari_1.0.0.apk
```

Package id `com.dengiz.sarguzashtlari`, portrait lock, native splash `#041a2b`, no runtime
permissions beyond the platform defaults. The Android WebView hardware back button is wired to the
game's History API handling: pause first, then leave the dive.

### Option C — direct PWA install

Open the hosted game in Chrome for Android → **⋮ → Install app**. It launches full-screen, portrait
and offline. On iOS use Safari → Share → *Add to Home Screen*.

## 8. Android / PWA / desktop lifecycle

- Portrait phone layout with `100dvh` and safe-area insets; widescreen desktop layout from 1024 px.
- Touch, mouse and keyboard input; no zoom, tap highlight or bounce scrolling.
- Auto-pause when the tab/app is hidden; audio suspend/resume; `visibilitychange` cleanup.
- Offline service worker with stale-while-revalidate caching and navigation fallback.
- Defensive saves: malformed or partial `localStorage` data is sanitised; storage failures degrade
  gracefully; WebAudio or Canvas unavailability shows friendly fallbacks.
- Haptics, screen-shake and touch-guide settings; reduced-motion support; visible focus rings.

## 9. Verified tests

- Production build and strict TypeScript checks pass.
- Engine simulation over all 8 levels: steering, spawning, collisions, oxygen depletion, hull
  failure, gate completion, star awards, restart, pause/resume, resize.
- Mobile and desktop DOM navigation: every screen, rail navigation, pause/retry, install sheet,
  `.deb` download link, save persistence and desktop mission panel.
- Save sanitisation (invalid stars, volumes, facts, levels), star unlock logic and fallback levels.
- `.deb` verified with `dpkg-deb` and its launcher validated with `sh -n`.

## 10. Credits & licence

Original implementation. Artwork is drawn procedurally with Canvas 2D; icons and the logo are
original assets in this repository; music and SFX are synthesised by the included Web Audio engine.
Bundled fonts (Nunito, Baloo 2 via Fontsource) are SIL Open Font License. No assets from the
referenced commercial game were used.
