# Cour — Technical Application Documentation

## 1. System & Project Overview

**Cour** (`uk.co.courstudio.cour`) is a multi-module Android and Wear OS application built in **Kotlin** with **Jetpack Compose** for anime, manga, light novel, and anime theme music enthusiasts. Engineered for standard smartphones, **foldable devices / tablets**, home-screen widgets, and **Wear OS smartwatches**, Cour operates completely serverless on the developer side—connecting directly from client devices to public and user-authenticated anime APIs while enforcing tiered local Room caching, encrypted credential storage, and strict rate-limit protection.

### Multi-Module Gradle Topology (`settings.gradle.kts`)

| Module | Namespace | `applicationId` | SDK Targets | Role |
|---|---|---|---|---|
| **`:app`** | `com.example` | `uk.co.courstudio.cour` | `minSdk = 25`, `targetSdk = 36`, `compileSdk = 36.1` | Primary Android phone, foldable, and tablet client, Media3 foreground music service, Glance widget, and Wearable Data Layer host bridge |
| **`:wear`** | `com.example.wear` | `uk.co.courstudio.cour` | `minSdk = 30`, `targetSdk = 36`, `compileSdk = 36.1` | Dedicated Wear OS smartwatch companion app, ProtoLayout Up Next Tile, and Watch Face Complication provider (shares `applicationId` and signing config with `:app` for Google Play Wearable Data Layer routing) |

---

## 2. Core Technology Stack

- **Language & Compiler**: Kotlin (JVM target `11`, `isCoreLibraryDesugaringEnabled = true`), Kotlin Symbol Processing (**KSP**) for Room & Moshi codegen, `kotlinx.serialization-json`.
- **UI & Adaptive Layout**: Jetpack Compose BOM, **Material Design 3 (M3)**, `material3-window-size-class`, custom **Liquid Glass** translucent chrome (`LiquidGlassControls.kt`, `LiquidGlassNavComponents.kt`), and **Wear Compose** (`wear-compose-material`, `wear-compose-foundation`) on `:wear`.
- **State & Architecture**: MVVM (`AndroidViewModel` + `StateFlow` / `SharedFlow`) backed by domain repositories (`AniListRepository`, `MusicPlaylistRepository`, `DubAvailabilityRepository`, `NewsRepository`, `SubscriptionRepository`) and `ApiCacheCoordinator`.
- **Networking & Rate Limiting**:
  - **Retrofit 2 + OkHttp 4 + Moshi** for AniList GraphQL, Kitsu JSON:API, xAI Grok REST, Dub sources, and MAL RSS feeds.
  - Custom `OkHttp` + `kotlinx.serialization` GraphQL POST client (`AnimeThemesGraphQlClient`) for AnimeThemes' Rust server (`https://rs.animethemes.moe/graphql`).
  - `RateGate` token-bucket / sliding-window throttling, exponential retry handling, and `DebugLogger` (`BuildConfig.DEBUG`-gated, 200-entry volatile RAM ring buffer with automatic Bearer token and API key redaction—never persisted to disk or sent off-device).
- **Media Streaming**: **AndroidX Media3** (`media3-exoplayer`, `media3-session`, `media3-ui`) running inside `ThemePlaybackService` (`MediaSessionService`, `foregroundServiceType="mediaPlayback"`).
- **Local Persistence & Security**:
  - **Room SQLite Database** (`AppDatabase`, schema **version `10`**, 10 entities, 5 DAOs).
  - **AndroidX Security Crypto** (`EncryptedSharedPreferences` with `AES256_SIV` keys and `AES256_GCM` values in `SessionManager`, automatic legacy token migration, and volatile in-memory fallback).
- **Images, Widgets & Wearables**:
  - **Coil Compose** + `coil-gif` with memory/disk cache controls.
  - **Jetpack Glance** (`glance-appwidget` + `glance-material3`) for the **Cour: Up Next** home-screen widget.
  - **Google Play Services Wearable Data Layer** (`play-services-wearable`), **Wear Tiles / ProtoLayout** (`tiles`, `protolayout-material`), and **Watch Face Complications** (`watchface-complications-data-source-ktx`).
- **Verification**: JUnit 4, **Robolectric** JVM Compose UI & service unit tests, and **Roborazzi** screenshot regression support.

---

## 3. Adaptive Form-Factor & Customizable Navigation Architecture

Cour dynamically adapts both its navigation shell and screen spatial layouts across `Compact`, `Medium`, and `Expanded` window width classes without losing scroll state or ViewModel state.

### 3.1 Customizable Liquid Glass Shell (`AppNavigation.kt`, `NavigationCustomization.kt`, `CustomizeNavigationScreen.kt`)
- **Folded / Compact Posture (`StandardLayout`)**:
  - Renders a floating **Liquid Glass** bottom navigation capsule (`LiquidGlassNavComponents.kt`) paired with an optional floating mini music player bar stacked cleanly above it.
  - **User-Customizable Bar Topology**:
    - Rightmost slot is a permanent, spring-animated **Circle-to-Chevron** `Canvas` overflow toggle (+1 slot).
    - Users can pin **2 to 5 primary destinations** (`3 to 6` total bar slots) from 9 supported routes: `Dashboard`, `Search`, `Forum`, `Lists`, `Music`, `Activity`, `Chat` (AI Assistant), `Profile`, and `Settings`.
    - Any unpinned destinations automatically populate the floating chevron submenu (`sanitizeNavigationLayout` guarantees the user's chosen `defaultStartRoute` always remains pinned on the primary bar, and dynamically removes `Route.ASSISTANT` when the AI Assistant is toggled off).
- **Unfolded / Tablet Posture (`UnifiedExpandedLayout`)**:
  - Switches at `WindowWidthSizeClass.Medium` (or `>= 600.dp` width) to a persistent `72.dp` vertical **`FixedNavigationRail`** with `CourLogo` home anchor, labeled destinations, pinned `Settings` action, and configurable **Left / Right rail docking** (`PaneAlignment.LEFT` / `PaneAlignment.RIGHT`).

### 3.2 Modular Screen Triads (`Coordinator` + `*Common` + `*SinglePane` + `*DualPane`)

| Feature Domain | Coordinator | Shared UI & Logic | Compact Layout | Foldable / Tablet Layout |
|---|---|---|---|---|
| **Dashboard** | `DashboardScreen.kt` | `DashboardCommon.kt` | `DashboardSinglePane.kt` | `DashboardDualPane.kt` |
| **Search & Discovery** | `SearchScreen.kt` | `SearchCommon.kt` | `SearchSinglePane.kt` | `SearchDualPane.kt` |
| **Media Detail** | `MediaDetailScreen.kt` | `MediaDetailCommon.kt`, `MediaStatsSection.kt`, `MediaReviewsSection.kt` | `MediaDetailSinglePane.kt` | `MediaDetailDualPane.kt` |
| **My Lists** | `MyListsScreen.kt` | `MyListsCommon.kt` | `MyListsSinglePane.kt` | `MyListsDualPane.kt` |
| **Profile** | `ProfileScreen.kt` | `ProfileCommon.kt`, `ProfileRedesignHeader.kt`, `ProfileOverviewTab.kt`, `ProfileStatsTab.kt`, `ProfileFavouritesTab.kt` | `ProfileSinglePane.kt` | `ProfileDualPane.kt` |

---

## 4. Theme Studio & Semantic Color Engine

**Files**: `ThemeStudioScreen.kt`, `ThemeStudioComponents.kt`, `CustomThemeModels.kt`, `ColorPickerSheet.kt`, `ThemeStudioPosterCache.kt`, `Theme.kt`, `LiquidGlassControls.kt`

- **21 Semantic Token Slots (`ThemeTokenSlot`) Across 6 Categories**:
  1. `SURFACES`: `background`, `surface_card`, `surface_variant`, `outline`, `outline_variant`
  2. `TYPOGRAPHY`: `text_primary`, `text_secondary`, `text_on_primary`
  3. `ACCENTS`: `primary_accent`, `secondary_accent`, `tertiary_manga_accent`, `error_accent`
  4. `GLASS_AND_MUSIC`: `glass_surface_tint`, `glass_border_tint` (alpha-capable), `music_bar_surface`, `music_bar_accent`
  5. `SCORE_BADGES`: `score_high`, `score_mid`, `score_low`
  6. `WATCHLIST_STATUS`: `status_watching`, `status_completed`, `status_planning`, `status_paused`, `status_dropped`
- **Resolution & Contrast Engine (`CourThemeResolver`)**:
  - Evaluates `ThemeBasePosture` (`DARK` / `LIGHT`), actual background luminance (`< 0.45f`), automatic `onPrimary`/`onSecondary` contrast flipping, dynamic media cover-art tint toggle (`allowDynamicCoverTint`), and independent **Floating Nav Glass Opacity** (`glassOpacity`) and **Mini Music Bar Opacity** (`musicBarOpacity`) sliders (`25%–100%`).
  - Ships 5 built-in presets (**AMOLED Pitch**, **Midnight Sakura**, **Nord Frost**, **Cyber Neon**, **Warm Paper**) alongside user-saved `CustomThemeProfile`s.
- **Interactive Live Stage Preview**:
  - Renders live floating Liquid Glass navigation and mini-player bars over a horizontal row of real Discovery anime poster cards (`ThemeStudioPosterCache`) so users can inspect glass translucency and specular borders before saving.
- **Hardened Offline Share Codec (`ThemeShareCodec`)**:
  - Exports human-readable `key=value; ...` strings (e.g., `name=Midnight Sakura; base=dark; glass=86%; bg=#120C18; primary=#F472B6`) and supports legacy `COUR1:` Base64URL payloads.
  - Enforces strict input hardening: `8192`-char cap, `64`-segment cap, JSON nesting depth cap (`<= 4`), Unicode control & bidi-override stripping, and forced `0xFF` opaque alpha on non-alpha token slots so imported codes can never turn text or cards invisible.
  - Active custom theme accents (`primary`, `secondary`, `musicAccent`, `themeName`) automatically sync to any paired Wear OS watch via `WearableSyncManager.syncActiveThemePalette`.

---

## 5. Music Hub & Ephemeral Media3 Streaming Architecture

**Files**: `MusicScreen.kt`, `MusicHubSections.kt`, `MusicPlayerSheet.kt`, `MusicShowDetailsSheet.kt`, `MusicDialogsAndFocusSheets.kt`, `MusicViewModel.kt`, `AnimeThemesGraphQlClient.kt`, `MusicModels.kt`, `MusicPlaylistRepository.kt`, `ThemePlaybackService.kt`

- **Zero-AniList-Quota GraphQL Client (`AnimeThemesGraphQlClient`)**:
  - Queries `https://rs.animethemes.moe/graphql` directly via POST with a coroutine sliding-window rate limiter (`MAX_REQUESTS_PER_MINUTE = 82`, safely under AnimeThemes' `90 req/min` cap).
  - **Batched Operations**:
    - `fetchDiscoveryHome`: Current season anime themes + newly added OP/EDs in 1 GraphQL call.
    - `fetchShowsByAniListIds`: Maps the user's in-memory AniList watchlist IDs via `filterAnimeByExternalSite(site: ANILIST)` with **0 extra AniList requests**.
    - `fetchShowThemes`: Resolves full show synopsis, studios, franchise relations, external resources, artists, and all OP/ED/IN versions in 1 nested GraphQL call (`ShowDetailFields`).
    - `fetchThemeShuffle`: Server-side `themeShuffle` filtered by OP/ED type, era (`yearGte` / `yearLte`), and `spoiler = false` default.
    - `searchAll` & `fetchArtistDetail`: Unified songs/anime/artists search and complete artist performance credits.
    - `resolveStreamsByThemeIds`: Resolves fresh playable `.ogg` / `.webm` URLs on demand for saved playlist or liked tracks without persisting expiring or downloadable stream URLs to disk.
- **Ephemeral Media3 Playback Engine (`ThemePlaybackService` & `ThemePlayerController`)**:
  - Runs an `ExoPlayer` instance inside a `MediaSessionService` (`foregroundServiceType="mediaPlayback"`) using `DefaultHttpDataSource` (`allowCrossProtocolRedirects = false`) with **zero disk cache** (`SimpleCache` / `DownloadManager` intentionally omitted—streams live exclusively in volatile RAM over HTTPS).
  - **Seamless Audio ↔ Creditless Video Switching**: Defaults to lightweight `.ogg` audio streaming and swaps in-place to high-definition creditless `.webm` OP/ED video at the exact millisecond playback position (`setMediaMode`), with automatic audio-to-video stream error failover and version selector (`v1`, `v2`, defaulting to `!isSpoiler && !isNsfw`).
  - Exposes `ThemePlaybackRegistry` for Android lock-screen / Bluetooth headset `MediaSession` controls and real-time Wear OS Music Remote synchronization, and cleanly terminates playback on `onTaskRemoved` / `shutdown()`.

---

## 6. Tiered Persistent API Cache & Failover Engine

**Files**: `ApiCacheCoordinator.kt`, `ApiCacheEntity.kt`, `AniListRepository.kt`, `KitsuApiService.kt`, `RateGate.kt`

To minimize AniList GraphQL rate-limit pressure while keeping airing and user-list data fresh, `ApiCacheCoordinator` wraps read queries in a 4-stage pipeline:

1. **Tiered Room Cache Hit (`0` network calls)**:
   - `tags` (`MediaTagCollection`): **7 days**
   - `media_detail` (Finished / Cancelled), `character`, `staff`, `studio`, `kitsu_episodes`: **24 hours**
   - `recommendations` (Seed picks): **12 hours**
   - `media_detail` (Airing): **Dynamic airing-aware TTL** (`5 min` to `2 hours`, expiring `2 minutes` after `nextAiringEpisode.airingAt`)
   - `discovery` & `calendar`: **45 minutes**
   - `search`: **30 minutes**
   - User-specific list mutations immediately invalidate affected `media_detail:<id>` and `seed_rec:<id>` keys.
2. **In-Flight Request Coalescing**: Concurrent callers requesting the same `cacheKey` await a shared `CompletableDeferred`, eliminating duplicate parallel GraphQL requests.
3. **LRU & Stale Housekeeping**: Caps `api_cache` at `MAX_CACHE_ENTRIES = 500` via periodic background LRU eviction and prunes entries older than the `7-day` stale grace window on startup.
4. **Automatic 429 / Offline Failover**: If AniList returns HTTP `429` or the device is offline, `resolveFailover` transparently serves stale Room entries (up to 7 days past TTL) and falls back to **Kitsu JSON:API** metadata where supported, recording live hit/savings telemetry (`ApiCacheMetrics`) surfaced in **Settings → Content & Privacy → Clear API Cache**.

---

## 7. Feature Modules & Community Readability Architecture

- **Dashboard & Airing Calendar (`Dashboard*.kt`)**: Optimistic single-mutation `+1` episode updates, date-navigable airing schedule with one-tap notification bell subscriptions, and seed-based *"Because you watched..."* shelves.
- **Universal Search & 350+ Tag Engine (`Search*.kt`)**: Scope switcher (`Anime`, `Manga`, `Light Novels`), draft-staged filter sheet (`Sort`, `Format`, `Status`, `Season`, `Year`, `18 Official Genres`, `+ Include` / `− Exclude` across ~350+ AniList tags with `0%–90%` minimum tag relevance slider), and removable active filter pills.
- **Media Details, Kitsu Episodes, Dub Verification, Stats & Reviews (`MediaDetail*.kt`, `KitsuEpisodesSection.kt`, `DubAvailabilityRepository.kt`, `MediaStatsSection.kt`, `MediaReviewsSection.kt`)**: Cover-art dynamic palette extraction, tappable `#Tag` chips that deep-link into pre-filtered Search, Kitsu episode guides with official streaming links, multi-source English/multi-language dub verification (`DubInfoBottomSheet`), distribution charts, and community reviews.
- **Forum, Activity Feed & Nested Comment Sub-Screens (`ForumScreen.kt`, `ThreadDetailScreen.kt`, `ActivityFeedScreen.kt`, `ActivityFeedSheets.kt`, `AniListMarkupText.kt`, `AniListMediaEmbed.kt`)**:
  - **Depth-Capped Reply Readability**: To prevent deeply nested AniList forum or activity threads from collapsing into unreadable narrow strips on mobile screens, comment cards render at most **1 direct inline reply preview** beneath a root comment. Deeper reply chains (`depth >= 2`) display a *"View more replies"* affordance; tapping a comment card pushes a focused **Comment Thread Sub-Screen** onto an internal drill-down stack (with full hardware/gesture `BackHandler` unwinding), resetting horizontal indentation so arbitrarily deep conversations remain full-width and legible.
  - Custom `AniListMarkupText` + `AniListMediaEmbed` parser handles AniList markdown, inline media embeds, images, YouTube links, and tap-to-reveal `~!spoiler!~` guards.
- **Cour x Grok Cloud AI Assistant (`GrokAssistantScreen.kt`, `GrokAssistantViewModel.kt`, `ChatModels.kt`)**: Optional bring-your-own-key xAI (`https://api.x.ai/v1/chat/completions`) assistant augmented with the user's AniList watchlist RAG context and clickable linkified anime/manga titles. Can be completely hidden from navigation via **Settings**.
- **Rich Episode Notifications (`NotificationScheduler.kt`, `NotificationReceiver.kt`, `NotificationActionReceiver.kt`, `BootReceiver.kt`, `RichNotificationCardRenderer.kt`)**: Schedules exact airing alarms (with graceful inexact fallback if `canScheduleExactAlarms()` is revoked), renders poster-enriched notification cards, and restores alarms across `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `TIME_SET`, `TIMEZONE_CHANGED`, and `SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`.
- **Jetpack Glance Home-Screen Widget (`UpNextWidget*.kt`)**: Responsive `Small` / `Medium` / `Large` widget rendering upcoming watchlist episodes, countdowns, refresh action, and deep-links into `MediaDetailScreen`.

---

## 8. Dedicated `:wear` Wear OS Companion Architecture

**Phone Files (`:app`)**: `WearCompanionModels.kt`, `WearPosterAssetHelper.kt`, `WearableSyncManager.kt`, `PhoneWearableListenerService.kt`, `SettingsWatchSubmenu.kt`  
**Watch Files (`:wear`)**: `WearMainActivity.kt`, `WearWatchApp.kt`, `WearShowDetailScreen.kt`, `CourWearTheme.kt`, `UpNextTileService.kt`, `NextAiringComplicationService.kt`, `WearDataListenerService.kt`, `WearPhoneBridge.kt`, `WearLocalStore.kt`, `WearPosterCache.kt`, `WearDataModels.kt`

### 8.1 Wearable Data Layer Contract (`WearSyncContract`)

| Direction | Path / Key | Mechanism | Payload & Behavior |
|---|---|---|---|
| Phone → Watch | `/cour/companion_snapshot` | `DataClient` (`PutDataMapRequest`) | `WearCompanionSnapshot` JSON (`watching`, `upcoming`, `isSignedIn`, `username`, `theme: WearThemePalette`) + up to 12 deduplicated `poster_<mediaId>` Wearable `Asset`s (`200×200` JPEG @ quality `72`, phone-side LRU cached) |
| Phone → Watch | `/cour/music_state` | `DataClient` (`PutDataMapRequest`) | `WearMusicState` JSON (song, anime, artist, `OP/ED` badge, play state, position/duration, `volumePercent`, `volumeStep`, `maxVolumeStep`) + `music_cover` Wearable `Asset` |
| Watch → Phone | `/cour/request_sync` | `MessageClient` | Triggers immediate full snapshot + poster Asset + music state push from phone |
| Watch → Phone | `/cour/increment_progress` | `MessageClient` | `"mediaId:targetProgress"` — quick `+1 Ep` from Watch card or Up Next Tile |
| Watch → Phone | `/cour/update_entry` | `MessageClient` | `"mediaId:targetProgress:STATUS"` (`CURRENT`, `COMPLETED`, `PAUSED`) from Watch Show Detail screen; validated by `WearCommandValidator`, mutated on AniList, and re-synced |
| Watch → Phone | `/cour/music_command` | `MessageClient` | `TOGGLE_PLAY_PAUSE`, `NEXT`, or `PREVIOUS` routed directly to `ThemePlaybackRegistry` |
| Watch → Phone | `/cour/volume_delta` | `MessageClient` | Signed step delta (`-3..+3`) from watch rotary crown/bezel adjusting phone `AudioManager.STREAM_MUSIC` and echoing updated `WearMusicState` |

### 8.2 Watch Surfaces & UX
1. **Horizontal 4-Page Watch App (`WearWatchApp.kt` + `WearShowDetailScreen.kt`)**:
   - **Watching**: Full-bleed poster cards with dark readability scrims, one-tap `+1 Ep` pill with haptics, and tap-to-open **Show Detail** (`-1` / `+1` `48.dp` tactile steppers, progress bar, and *Watching / Completed / Paused* status chips).
   - **Airing**: Upcoming airing episode countdowns with full-bleed poster backdrops.
   - **Music Remote**: Full-bleed album/anime cover art backdrop, haptic transport controls, and **rotary crown / bezel volume control** (`Modifier.onRotaryScrollEvent` + `FocusRequester`) with an animated curved right-bezel volume arc HUD.
   - **Connection & Theme Sync**: Live phone link status, synced Cour theme badge, and manual sync trigger.
2. **Synced Theme & OLED Contrast Guard (`CourWearTheme.kt`)**: Applies the phone's active custom theme accents while keeping `#000000` pure OLED black outer margins and lifting dark phone accents (`luminance < 0.24f`) so watch typography and chips always remain legible.
3. **Poster-Backed Up Next Tile (`UpNextTileService.kt`)**: Converts cached watch posters into `160×160` little-endian `IMAGE_FORMAT_RGB_565` pixel buffers (`WearPosterCache.loadTileInlineRgb565`) served via ProtoLayout `ResourceBuilders.InlineImageResource` behind a dark scrim with dynamic `resourcesVersion` invalidation (`cour_tile_p_<mediaId>_<timestamp>`) and interactive `+1 Ep` `CompactChip`.
4. **Watch Face Complication (`NextAiringComplicationService.kt`)**: Supports `SHORT_TEXT`, `LONG_TEXT`, and `RANGED_VALUE` complication slots on third-party watch faces.
5. **Phone Settings Telemetry (`SettingsWatchSubmenu.kt`)**: Displays paired watch nodes, last sync timestamp, active synced theme name, and live counts for synced Watching shows, Airing items, and Poster assets.

---

## 9. Room Database Schema (`AppDatabase` — Version 10)

`AppDatabase` (`ani_companion_database`, `version = 10`) persists 10 entities across 5 DAOs:

| Entity (`tableName`) | DAO | Primary Key | Purpose |
|---|---|---|---|
| `SubscriptionEntity` (`subscriptions`) | `SubscriptionDao` | `mediaId: Int` | Subscribed airing anime for scheduled local episode release alarms |
| `DubAvailabilityEntity` (`dub_availability`) | `DubDao` | `anilistId: Int` | Verified dub status (`DUB_AVAILABLE`, `DUB_IN_PROGRESS`, `SUB_ONLY`, `UNKNOWN`), episode counts, and languages |
| `AnnIdMappingEntity` (`ann_id_mapping`) | `DubDao` | `anilistId: Int` | Maps AniList IDs to Anime News Network IDs via `OfflineDbLoader` |
| `OfflineDbMetaEntity` (`offline_db_meta`) | `DubDao` | `id: Int = 1` | Tracks refresh timestamps for the offline cross-ID mapping index |
| `NewsEntity` (`news_articles`) | `NewsDao` | `url: String` | Offline cache for parsed anime industry news articles & high-res banners |
| `MusicPlaylistEntity` (`music_playlists`) | `MusicDao` | `id: Long` (auto) | User-created local OP/ED playlists (name, description, cover artwork URL) |
| `MusicPlaylistTrackEntity` (`music_playlist_tracks`) | `MusicDao` | `(playlistId, trackKey)` | Ordered track metadata JSON entries belonging to a playlist |
| `MusicLikedTrackEntity` (`music_liked_tracks`) | `MusicDao` | `trackKey: String` | User-liked OP/ED track metadata JSON entries (stream URLs resolved fresh at playback) |
| `MusicAnimeCacheEntity` (`music_anime_theme_cache`) | `MusicDao` | `cacheKey: String` | Local cache of parsed `ThemeAnimeSummary` metadata keyed by `al:<id>` or `slug:<slug>` |
| `ApiCacheEntity` (`api_cache`) | `ApiCacheDao` | `cacheKey: String` | Tiered TTL JSON response cache (`category`, `expiresAtMs`, `lastAccessedMs`, `sizeBytes`) |

---

## 10. Security, Mature Content (`18+`) & Google Play Compliance

- **Credential Protection**: OAuth tokens and optional third-party API keys are stored exclusively in `EncryptedSharedPreferences` (`ani_tracker_secure_prefs`) and excluded from cloud backup and device transfer (`backup_rules.xml`, `data_extraction_rules.xml`).
- **Dual-Layer Mature (`18+`) Content Gating**:
  - `SessionManager.isAdultContentEnabled` defaults to `false`.
  - When `false`, all `18+` media (`isAdult = false` GraphQL filter), `Hentai` genre pills, adult `MediaTagCollection` entries, `Adult (18+)` discovery rows, and NSFW theme defaults are suppressed across the entire app, widgets, and watch companion.
  - When signed into AniList, `AniListRepository` additionally tracks `aniListAccountAdultEnabled` (`Viewer.options.displayAdultContent`) so authenticated GraphQL queries respect account-level maturity permissions without breaking public queries.
- **Input & Transport Hardening**:
  - `android:usesCleartextTraffic="false"` enforced in `AndroidManifest.xml`; `SafeUrlUtils.sanitizeWebUrl(..., requireHttps = true)` validates outbound links and media stream URIs.
  - `WearCommandValidator` bounds-checks all incoming watch payloads (`MAX_PAYLOAD_BYTES`, positive `mediaId`, `0..5000` episode range, allowlisted `CURRENT`/`COMPLETED`/`PAUSED` statuses, and `-3..+3` volume steps) and checks `sessionManager.isLoggedIn` before invoking AniList mutations.
  - Zero broad storage, location, camera, microphone, or advertising ID permissions; foreground media service uses explicit `foregroundServiceType="mediaPlayback"`.
