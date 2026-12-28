# FlixTop

A personal movie and TV catalog with a watchlist, episode tracking, Continue Watching, and built-in playback. FlixTop is poster-first and fast to browse, available as an installable web app and a native Android TV app.

- **Web app:** https://flixtop.watchroom.workers.dev
- **Android TV APK:** [Download the latest release](https://github.com/jsndlr/flixtop-pub/releases/latest)
- **Current TV version:** 0.1.25 ([what's new](https://github.com/jsndlr/flixtop-pub/releases/tag/tv-v0.1.25%2Bvc25))

This repository hosts the public Android TV APK builds and release notes. The app source is maintained separately and privately.

## What FlixTop does

FlixTop keeps one person's or a small group's watching life in one place, without feeds, followers, or ratings to perform.

### Discover and browse

- Trending, popular movies, and popular TV shows
- Search across movies, TV, and people
- Discover by genre, year, and sort order
- Browse titles by streaming provider
- Rich title pages with cast, recommendations, seasons, and episodes

### Track and continue

- Personal watchlist
- Watched state for movies and individual episodes
- Watch history and Continue Watching with next-episode tracking
- Upcoming calendar for shows and releases
- Multiple profiles per account
- Google-style sign-in on TV with a QR code

### Watch

- Built-in HLS video player with stream source fallback and quality selection
- Subtitle support with auto-sync, plus audio track and playback settings
- Official YouTube trailers
- Selected Philippine shows with full episodes from official YouTube channels
- Offline downloads in the web app for supported sources
- Full-screen trailer playback on TV
- Skip intro, recap, credits, and next-episode prompts
- Smooth D-pad hold-to-seek preview on TV: hold Left or Right, see the preview build up, and jump once on release
- Watch Party on the web with shared playback controls and a synced room clock

### A TV-first experience

The Android TV app is remote-first, with poster rows, a sticky hero that follows the highlighted title, a profile picker at launch when an account has multiple profiles, cache-first catalog loading, image caching, and an in-app updater that checks this repository's GitHub Releases.

The web app is an installable PWA with dark mode by default, responsive layouts for phone and desktop, and a built-in player.

## Tech stack

| Area | Technology |
| --- | --- |
| Web | React 19, TypeScript, TanStack Router, TanStack Query, TanStack Form, Vite+ (Voidzero), Tailwind CSS v4, Base UI / shadcn-style components, hls.js |
| Web delivery | Installable PWA with vite-plugin-pwa and Workbox, hosted on Cloudflare Workers |
| Android TV | Kotlin, AndroidX, Media3 ExoPlayer with HLS, OkHttp, Coil, ZXing, Kotlinx Coroutines, Gradle |
| Backend | Convex (TypeScript queries, mutations, and actions with its built-in database), Better Auth, rate limiting, Zod |
| Catalog data | TMDB API for titles, posters, cast, episodes, and metadata |
| Infra and tooling | pnpm monorepo, Vite+, Varlock environment validation, Wrangler, Playwright, Robolectric and JUnit, GitHub Releases for APK delivery |

## Android TV installation

1. Download the latest `FlixTop-TV-*.apk` from [Releases](https://github.com/jsndlr/flixtop-pub/releases/latest).
2. Sideload it onto an Android TV or Google TV device (minimum Android 8.0, API 26).
3. Allow installs from unknown sources for the installer app when Android asks.

Future updates are offered inside the TV app through the update banner, which downloads from this repository's latest public release. Release builds are currently QA-signed for personal testing, not production distribution.

## Notes

FlixTop is a personal project and does not host or provide media content. Users are responsible for using it only with lawful access to the content they watch.

Metadata, posters, and artwork come from TMDB. This product uses the TMDB API but is not endorsed or certified by TMDB. Trailers are played from YouTube.
