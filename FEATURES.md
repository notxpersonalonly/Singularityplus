# Singularity+ — App Advantages
## No Local Accounts Required
The app functions out of the box on any local host without pre-configured accounts or credentials.
## Multi-Platform KMP
A single Kotlin Multiplatform codebase targets Android, iOS, and tvOS/visionOS with shared logic for scrapers, catalogues, and authentication.
## Scraper-First Playback
Ranked working-link logic (`ScraperLinkManager`) automatically tries the best source first and falls back through the list.
## Modular Catalogues
Home, search, and library pages use `CatalogRepository` with pagination, unreleased-content filtering, and server/addon support.
## Composable UI
Built with Compose Multiplatform, supporting both floating and bottom navigation patterns for a consistent experience across form factors.
## Flexible Auth
First-open sign-in supports Singularity+ account, simple guest/username-password login, and Google Sign-In (Google option placed below guest).
## Online Catalogues
Homepage catalogues are fetched live from servers and addons rather than relying on offline caches.
## tvOS / visionOS Ready
Added `tvosArm64()` and `tvosSimulatorArm64()` targets to the KMP build so Apple TV builds ship alongside mobile.
## Clean Provider List
`DefaultProviders.kt` now only contains scrapers and TV channels — torrents and Telegram references removed.
