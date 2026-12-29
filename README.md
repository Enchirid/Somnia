# SOMNIA

SOMNIA is an Android app for discovering and watching movies and series. I built it around an extension-based system, so the app can work with different content providers instead of depending on one built-in streaming source.

The app itself handles the experience: browsing, searching, loading providers, finding playable sources, choosing what to watch, and managing viewing progress. The providers supply the sources; SOMNIA brings the pieces together.

## Features

- **Home and Discovery** – Browse movies and series.
- **Search** – Find titles across the available catalog and providers.
- **Extensions** – Load supported providers to find and resolve streaming sources.
- **Source Selection** – Compare available results and select a source to play.
- **Playback** – Watch supported content with playback, audio, and subtitle controls.
- **Library** – Keep track of titles to return to.
- **Continue Watching** – Keep viewing progress so an unfinished title can be resumed.
- **Accounts** – Sign in and access account-related services.
- **Cloud Sync** – Optional, manual synchronization for supported library and Continue Watching data. It is off by default.
- **APK Updates** – Check for app updates and verify downloaded APKs before installation.

## How it works

SOMNIA is made up of a few separate systems. Each one has a specific responsibility.

### 1. The Android app

The Android application is responsible for the actual viewing experience. It handles the interface, catalog browsing, search, extension loading, source extraction, source ranking, source selection, playback handoff, and fallback behavior.

When a title is opened, SOMNIA works with the available providers to find a playable source. It then processes the results on the device, applies its source-selection rules, and passes the selected stream to the playback system.

This work happens in the app. Supabase is not used as a streaming resolver and does not decide which provider or stream should be selected.

### 2. Extensions and streaming providers

Extensions are what allow SOMNIA to work with different streaming websites and sources.

A provider can have its own method for searching a title and resolving a playable link. SOMNIA loads the supported extension, requests the available results, and handles the sources returned by that provider.

This means SOMNIA does not host the movies or series itself. It also means source availability can vary: a provider can change its website, stop responding, or become unavailable without the app itself being offline.

The [SOMNIA extension repository](https://github.com/Enchirid/Somnia) maintains the extension catalog and related provider files. The published starting catalog contains 547 entries. Extensions remain the work of their respective authors, and their original attribution and package integrity information are preserved.

### 3. Source selection and playback

Finding a link is only part of the process. SOMNIA also has to decide which available result is suitable for playback.

The app evaluates source information such as quality and audio details, applies its selection rules, and can try another eligible result when a source fails. It avoids treating an unclear or conflicting audio label as an automatic match, and keeps manual audio selection available where supported.

Once a source is selected, the app hands it to the playback system. Playback controls, audio choices, subtitles, and viewing progress are handled as part of the Android app experience.

### 4. Supabase and account services

Supabase is used for SOMNIA's backend services, including authentication, device information, payment-related services, and supported synchronization.

It is separate from the streaming system. Supabase does not scrape providers, extract streaming links, rank sources, or host the video being watched.

Cloud Sync is optional and manual. When enabled, it is intended to synchronize supported library and Continue Watching data. It is disabled by default.

### 5. GitHub and app updates

GitHub has two separate roles in the project: hosting the extension catalog and distributing SOMNIA APK releases.

The in-app updater checks GitHub Releases for a newer build, downloads the APK, and verifies details such as the file size, SHA-256 checksum, Android package name, version code, and signing identity before handing the file to Android's installer.

GitHub handles the APK download. Supabase continues to handle account and access-related backend services; making an APK publicly downloadable does not grant an account, payment, or license entitlement.

## Getting SOMNIA

SOMNIA is distributed as an Android APK. Download the APK from the project's official release page, open it on your device, and follow Android's installation prompts.

## Development

SOMNIA is an independent project that I develop and maintain. Its app, provider catalog, and backend each have their own responsibilities, and I continue to work on improving how they fit together.

Third-party extensions and streaming providers may have their own terms, availability, and requirements. Their inclusion in the catalog does not mean that SOMNIA owns or operates those services.

---

**SOMNIA**  
Built independently.
