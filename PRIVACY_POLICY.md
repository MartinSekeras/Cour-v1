# Privacy Policy for Cour

**Effective Date:** December 20, 2026  
**Last Updated:** December 25, 2026  
**App:** Cour (`uk.co.courstudio.cour`) — Android & Wear OS Companion  
**Developer:** Cour Studio  
**Contact:** mar.sekeres@gmail.com

---

## 1. Overview

Cour is an independent anime, manga, light novel, and anime theme music companion app for Android phones, foldables, tablets, and Wear OS smartwatches. Your privacy matters to us, and Cour is engineered to run directly on your devices without any developer-operated backend:

- We do **not** operate our own servers to collect, store, profile, or sell your personal information.
- We do **not** include advertising networks, behavioral trackers, third-party analytics SDKs, or telemetry beacons.
- All network connections enforce encrypted **HTTPS** (`usesCleartextTraffic="false"`).
- Signing in with AniList or adding an optional personal xAI (Grok) API key is completely optional. You can browse public catalogs, stream anime opening/ending themes, customize themes, and maintain local guest lists without creating an account.

This Privacy Policy explains what data Cour stores locally on your devices, how third-party services are contacted directly when you use online features, how mature (`18+`) and community content is handled, and how you can manage or erase your data at any time.

---

## 2. Information Stored Locally on Your Devices

To keep you signed in, remember your customization choices, reduce redundant network requests, and support offline viewing, Cour stores the following data locally on your Android device (and, if paired, your Wear OS smartwatch):

- **Sign-In Token & Optional xAI API Key:** If you sign in with AniList or enter your own optional personal xAI (Grok) API key in Settings, those credentials are stored exclusively on your phone using Android Keystore-backed `EncryptedSharedPreferences` (`AES-256-GCM` master key, encrypting preference keys with **`AES-256-SIV`** and preference values with **`AES-256-GCM`**). If hardware-backed encrypted storage is unavailable on a device, credentials are held only in volatile session memory (`RAM`) and are never written to unencrypted disk files.
- **Profile, Navigation & Display Preferences:** A local snapshot of your basic AniList profile (username, user ID, avatar URL, banner URL, and status line), guest-mode watch/read lists and favorites, recent search queries, recommendation seed history, customizable navigation bar layout and default start screen, onboarding status, and display preferences (title language, score format, voice-actor language, foldable rail alignment, and mature content filter).
- **Theme Studio Profiles & Theme Share Codes:** Custom themes you create or import in **Theme Studio** (color tokens, dark/light base mode, dynamic cover-tint toggle, and floating glass/music bar transparency settings) are saved locally on your device. Shareable theme text codes are generated and parsed entirely offline on your device without contacting any server.
- **Music Hub Playlists & Liked Tracks (No Media File Downloads):** Playlists you create, theme songs you like, and lightweight song/show metadata caches are saved locally on your device. **Cour never downloads, caches, or writes copyrighted audio or video stream files to your device's storage**—all opening and ending themes are streamed ephemerally over HTTPS in volatile memory (`RAM`), and fresh stream links are resolved on demand when you press play.
- **Local Caches & Episode Reminders:** A bounded local API response cache (catalog details, search tags, discovery shelves, and episode guides with automatic expiration and size limits), Coil image thumbnails (including Theme Studio preview posters), cached anime news articles, dub availability records, cross-platform anime ID mappings, and episode airing reminder subscriptions.
- **Home-Screen Widget & Paired Wear OS Watch Cache:** A local snapshot of your currently watching series and upcoming airing countdowns used to render the **Cour: Up Next** home-screen widget. If you pair a Wear OS smartwatch, your watch locally caches your active watchlist snapshot, upcoming airing countdowns, active Cour theme accent colors, current Music Hub track title/artist/progress and phone media volume level, and compact (`200×200`) downscaled anime poster thumbnails for offline watch-face and Tile rendering.
- **On-Device Diagnostic Inspector (`DebugLogger`):** In debug builds only (`BuildConfig.DEBUG`), Cour maintains an optional in-app **Debug Logs & API Limits** inspector that holds up to 200 recent API rate-limit and action entries strictly in volatile memory (`RAM`)—never written to disk files and never transmitted off-device. Authentication headers, OAuth bearer tokens, and API keys are automatically redacted (`████████`) before entries are stored in memory, and the buffer is wiped immediately when cleared in Settings or when the app closes. In production release builds, `DebugLogger` is completely disabled.

**Excluded from Cloud Backups:** Cour explicitly excludes your preference and credential stores from Android Auto Backup and device-to-device cloud transfers so your AniList sign-in token and optional xAI API key never leave your device automatically.

---

## 3. Third-Party Services Connected Directly from Your Device

When you use online features, Cour connects **directly from your device** to the third-party services below over HTTPS. Cour Studio does not proxy, intercept, or log these requests. Each service processes requests under its own terms and privacy policy:

| Service | Why Cour Uses It | What Is Sent | Privacy Policy |
|---|---|---|---|
| **AniList** (`graphql.anilist.co`, `anilist.co`) | Optional OAuth sign-in, watch/read list sync, scores, favorites, catalog & tag search, airing schedules, reviews, forums, nested thread replies, notifications, activity feeds, user follows, and account maturity preference sync | Public catalog queries; when signed in, your AniList OAuth token alongside read queries for your account and **explicit user-initiated actions** (creating, updating, or deleting watchlist/readlist entries; toggling anime, manga, character, staff, or studio favorites; creating or deleting forum threads, thread comments, status activities, and activity replies; liking threads, comments, or activities; rating reviews; following/unfollowing users; and updating your `18+` adult content display setting) | [anilist.co/privacy](https://anilist.co/privacy) |
| **AnimeThemes** (`rs.animethemes.moe`, `a.animethemes.moe`, `v.animethemes.moe`) | Music Hub discovery, seasonal & watchlist OP/ED matching, artist profiles, random theme shuffle, and ephemeral HTTPS audio (`.ogg`) / creditless video (`.webm`) streaming | Public anime IDs, slugs, theme IDs, or search terms, plus standard HTTPS streaming headers (IP address and app User-Agent; no personal account data) | [animethemes.moe](https://animethemes.moe) |
| **xAI (Grok)** (`api.x.ai`) | Optional AI Watchlist Assistant and optional AI-assisted news summaries (**disabled unless you supply your own xAI API key**) | Your xAI API key, the prompt or question you submit, and relevant anime watchlist or news article context needed to answer your request | [x.ai/legal/privacy-policy](https://x.ai/legal/privacy-policy) |
| **Kitsu** (`kitsu.io`) | Episode guides, episode synopses, official streaming service links, and automatic backup metadata failover when AniList is unavailable or rate-limited | Public anime/manga titles or IDs only (no personal data) | [kitsu.app](https://kitsu.app) |
| **AnimeSchedule** (`animeschedule.net`) | Checking dub availability, episode dub counts, and dub premiere/delay schedules when viewing anime details | Public AniList anime IDs only (queried unauthenticated; no account credentials or personal data) | [animeschedule.net](https://animeschedule.net) |
| **Anime Offline Database** (`raw.githubusercontent.com/manami-project/anime-offline-database`) | Periodic (at most once every 7 days) download of the public open-source JSON index mapping AniList IDs to Anime News Network (`ANN`) encyclopedia IDs locally on device *(Cour does not send API requests directly to Anime News Network servers)* | Standard unauthenticated HTTPS `GET` request to GitHub Raw CDN (no account credentials, tokens, or user queries) | [docs.github.com/site-policy/privacy-policies](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) |
| **MyAnimeList & Jikan** | Public anime industry news feeds and supplementary metadata | Public RSS/news feed requests or anime IDs (no account credentials) | [myanimelist.net/about/privacy_policy](https://myanimelist.net/about/privacy_policy) |
| **Image & Media Thumbnail Hosts** (AniList CDN, AnimeThemes CDN, DiceBear, YouTube thumbnails) | Displaying cover posters, character/artist portraits, placeholder avatars, trailer thumbnails, and news banners | Standard HTTPS image requests (IP address and standard HTTP headers) | Respective provider policies |

**User-Initiated Account Changes Only:** Only actions you explicitly trigger in Cour (including `+1`/`-1` episode or status updates you tap on a paired Wear OS watch) ever send authenticated write requests to AniList. Cour never posts, likes, follows, or modifies your AniList account autonomously in the background.

### External Links
Cour displays links to official external platforms (such as Crunchyroll, Netflix, HIDIVE, YouTube, Dailymotion, Discord, Ko-fi, AniList web pages, or links shared by users in forum discussions). Cour validates external links to ensure secure web protocols before opening them in your browser or external app. Once you leave Cour, the destination site or app is governed by its own privacy policy.

---

## 4. Device Permissions & Wear OS Smartwatch Sync

Cour follows least-privilege principles and requests only the Android permissions required for active features:

- **Internet & Network State (`INTERNET`, `ACCESS_NETWORK_STATE`):** Required to load anime/manga metadata, posters, news, stream OP/ED themes over HTTPS, and sync with AniList.
- **Foreground Media Playback (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`):** Used exclusively while you actively stream anime opening/ending themes in the Music Hub so playback continues smoothly when switching apps or locking your screen, and to display Android's standard system media player controls. Playback and the foreground service stop immediately when you close the player or dismiss Cour from recent apps.
- **Notifications (`POST_NOTIFICATIONS`, optional on Android 13+):** Requested only if you subscribe to local episode airing reminders (and used by Android's standard media session notification during active music playback).
- **Exact Alarms & Startup Reminder Restore (`SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`):** Used solely to deliver subscribed episode airing notifications at the scheduled broadcast time and to restore your active episode alarms after a device reboot, app update, or timezone change. If exact alarms are turned off in system settings, Cour gracefully falls back to standard Android reminders.
- **Vibration / Haptics (`VIBRATE`):** Provides subtle tactile feedback on interactive controls and smartwatch buttons/rotary crown detents.
- **Watch Wake Lock (`WAKE_LOCK`, Wear OS companion only):** Allows the paired Wear OS companion app to briefly finish processing incoming watchlist or playback sync packets.

Cour **never** requests access to your GPS/location, contacts, camera, microphone, call logs, SMS, advertising ID, or personal photos/files.

### Wear OS Smartwatch Companion (`:wear`)
If you use **Cour for Wear OS** on a paired smartwatch, your phone and watch communicate directly through **Google Play Services Wearable Data Layer** (Bluetooth / local network / Google Wear sync):
- **Phone to Watch:** Your currently watching series, upcoming airing countdowns, downscaled (`200×200`) anime poster thumbnails, active Cour custom theme accent colors, and current Music Hub track details plus phone media stream volume level.
- **Watch to Phone:** Episode progress adjustments (`-1` / `+1` episode), watchlist status changes (*Watching*, *Completed*, *Paused*), manual sync requests, music transport commands (*Play/Pause*, *Next*, *Previous*), and rotary crown media volume adjustments (`AudioManager.STREAM_MUSIC`).
- No watch data is ever sent to Cour Studio servers.

---

## 5. Data Sharing, Sale & Tracking

- We do **not** sell, rent, license, or trade any personal information.
- We do **not** collect Google Advertising IDs (`AAID`) or share user behavior with advertisers or data brokers.
- Information only leaves your device when your device communicates directly with the third-party APIs listed in Section 3 or syncs privately with your paired Wear OS smartwatch.

---

## 6. Your Choices, Cache Controls & Data Deletion

You have direct, granular control over everything stored by Cour:

- **In-App Privacy & Cache Controls:** Open **Settings → Content & Privacy** at any time to:
  - **Clear Search History** (removes saved local search suggestions).
  - **Clear Image Cache** (deletes cached Coil cover art and poster files).
  - **Clear API Cache** (wipes all locally cached AniList/Kitsu metadata responses).
- **Manage Custom Themes, Playlists, AI & Debug Logs:** Delete custom themes in **Theme Studio**, delete playlists or liked songs in **Music Hub**, clear in-memory diagnostic entries in **Debug Logs & API Limits** (when running a debug build), or disable the AI Assistant and remove your optional xAI API key in **Settings**.
- **Sign Out:** Signing out in **Settings** immediately erases your stored AniList OAuth token and resets cached account state on your device.
- **Complete Local Erasure:** You can permanently erase all local data, encrypted credentials, databases, playlists, themes, and reminders at any time via **Android Settings → Apps → Cour → Storage & cache → Clear storage**, or by uninstalling Cour from your phone and watch.
- **Manage Your AniList Account Data:** You can edit or delete your own watchlist entries, status posts, thread comments, and replies from inside Cour. To export or permanently delete your AniList account, visit [anilist.co/settings](https://anilist.co/settings).

---

## 7. Security

Cour protects your local data using Android Keystore-backed `EncryptedSharedPreferences` (`AES-256-GCM` master key with `AES-256-SIV` key encryption and `AES-256-GCM` value encryption) for your AniList sign-in token and optional xAI API key, disables cleartext HTTP traffic app-wide, redacts credentials from debug-build in-memory logs, sanitizes external URLs and imported theme strings, validates incoming smartwatch commands, and excludes sensitive preferences from cloud backups. While we apply strong industry-standard safeguards, no electronic storage or network transmission can be guaranteed 100% impenetrable.

---

## 8. Mature Content (`18+`), Community Content & Children's Privacy

### Mature (`18+`) Content Policy & Safe Defaults
- **Hidden by Default:** Cour enforces a strict safe-by-default content posture. All explicit or adult-flagged (`18+`) anime, manga, Hentai genres, adult metadata tags, adult airing schedule entries, and NSFW-flagged theme song versions are **disabled and hidden by default** across Search, Discovery, Airing Calendar, Media Details, Music Hub, Home-Screen Widgets, and the Wear OS companion.
- **Strict 18+ Age Gate for Opt-In:** The **Show Adult Content (18+)** toggle in **Settings → Content & Privacy** is intended **exclusively for adults aged 18 years or older** (or the legal age of majority in your jurisdiction). You confirm that you meet this age requirement before enabling the toggle. When signed in with AniList, Cour also respects your AniList account's adult-content eligibility (`displayAdultContent`). Disabling the toggle immediately hides `18+` shelves, adult tag/genre filters, and adult catalog queries.

### User-Generated Content (UGC) & Spoilers
- Community forum threads, nested comment replies, user reviews, and activity feed posts displayed in Cour originate from public AniList community members.
- Cour automatically masks spoiler-tagged text and media behind tap-to-reveal spoiler guards and defaults to non-spoiler OP/ED theme versions in the Music Hub.
- Moderation, reporting, and blocking of community members or user-generated posts are managed through AniList's platform tools and community guidelines at [anilist.co](https://anilist.co).

### Children's Privacy
- Cour is **not** directed to children under the age of 13 (or the minimum digital consent age in your country), and connecting an AniList account or enabling optional third-party services requires meeting each service's minimum age requirements.
- Cour Studio does not knowingly collect personal information from children under 13. If you are a parent or guardian and believe a child has contacted us or stored information you need assistance removing, please contact us at **mar.sekeres@gmail.com**.

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy periodically as new features are introduced or legal requirements evolve. Material updates will be reflected by updating the **Last Updated** date at the top of this document. Continued use of Cour after an update constitutes acceptance of the revised policy.

---

## 10. Contact Us

If you have questions, privacy inquiries, or feedback regarding Cour, please contact:

- **Developer:** Cour Studio  
- **Email:** mar.sekeres@gmail.com
