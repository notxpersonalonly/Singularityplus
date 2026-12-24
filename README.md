# Singularity+

An Android and iOS streaming app built around online catalogues, scraper links, and TV channels — designed to work without any local account setup while offering flexible sign-in options.

## What's New

- **Rebranded to Singularity+** — unified identity across Android, iOS, and tvOS with the package name `com.singularity.plus`.
- **TV Channels tab** — a dedicated section between Search and Library for live and on-demand TV content, powered by `ScraperLinkManager`.
- **Scraper auto-play** — movies now auto-play from the top-ranked server (VegaMovies) using `PlayScraperLauncher`.
- **Guest + Google Sign-In** — first-open auth supports Singularity+ account, simple guest login, and Google Sign-In (placed below guest login).
- **Online home catalogues** — home pages are fetched live from servers and addons rather than cached offline.
- **tvOS / visionOS targets** — added to the KMP build so Apple TV builds are included alongside mobile.
- **Removed torrent / Telegram providers** — `DefaultProviders.kt` now only contains scrapers and TV channels.

## App Advantages

- **No local accounts required** — the app works out of the box on any local host without pre-configured accounts.
- **Multi-platform** — single KMP codebase targeting Android, iOS, and tvOS with shared logic for scrapers, catalogues, and auth.
- **Scraper-first playback** — ranked working-link logic (`ScraperLinkManager`) tries the best source first, falling back through the list automatically.
- **Modular catalogues** — home, search, and library pages use `CatalogRepository` with pagination and unreleased-content filtering.
- **Composable UI** — built with Compose Multiplatform, supporting both floating and bottom navigation patterns.
- **Release-ready signing** — aligned release keystore and `local.properties` for Play Store and App Store builds.

## Tech Stack

- Kotlin / Compose Multiplatform
- Ktor for networking
- Compose for shared UI across Android, iOS, and tvOS

## License

Private — release key password is `@Hellopersonalonly.99`.
