---
title: "Technology | Postfold"
description: "Postfold is built with SwiftUI, Swift 6, SwiftData and CloudKit. Post content comes only from each platform's public oEmbed service."
url: "https://postfold.space/technology/"
---

# Technology

Postfold is a native Apple app. Here is what it's built with and why.

### SwiftUI & Swift 6

A fully native interface for iPhone and iPad, written in Swift 6 with strict concurrency checking.

### SwiftData + CloudKit

Your library is stored with SwiftData and synced through the private CloudKit database in your iCloud.

### Apple frameworks first

Apple frameworks everywhere except ads, which use the Google Mobile Ads SDK and its consent library, and usage statistics, which use Google Analytics for Firebase without the advertising identifier. No crash-reporting libraries from other companies.

## Architecture

- **App + Share Extension.** The Share Extension never opens the database. It reads a small list of your folders and drops each new save into an inbox in a shared App Group container. The main app imports the inbox when it opens. This keeps the extension fast and avoids two processes writing to the same store.
- **Shared Swift package.** Link parsing, oEmbed parsing, models and the sort/filter query live in one local package used by both the app and the extension.
- **CloudKit-friendly model.** Every field has a default and relationships are optional, as CloudKit requires. Duplicates created by offline saves on two devices are merged on launch.

## Content from social platforms, done by the book

- **oEmbed only.** Post text and embed markup come from each platform's public oEmbed endpoint (on X, requested with `dnt=true` and `omit_script=true`). Responses are parsed without loading HTML into a web view. LinkedIn posts and other links are saved as plain links, with no request.
- **Official embed.** The details screen renders the oEmbed HTML with the platform's own embed script (on X, `widgets.js`) in a `WKWebView`. Every link tap is handed to iOS, which opens the platform's app or Safari.
- **Post dates from IDs.** Post IDs on X, Threads, Instagram, TikTok and LinkedIn encode their creation time, so Postfold can sort by date posted without any extra request.
- **Polite re-checks.** A background refresh task re-checks a small batch of the oldest saves, one request at a time.

## Privacy, verified

- Ads come from the Google Mobile Ads SDK, behind Google's consent form and the iOS tracking prompt. Tracking with the advertising identifier happens only inside Google's SDK, which declares it in its own privacy manifest, and ad requests carry nothing from your library.
- Crash and performance diagnostics use Apple's MetricKit and Xcode Organizer, with an opt-out in Settings. No third-party service receives them.
- Usage statistics use Google Analytics for Firebase in its version without the advertising identifier (`FirebaseAnalyticsCore`): a few named events with no parameters, behind the same opt-out. The Share Extension contains no Google code.
- Clipboard detection asks iOS for a yes/no "is there probably a link?" answer, so no paste prompt appears and nothing is read until you tap Paste.
- Apart from Google's ad and analytics services, the only network hosts the app talks to are the embed and image servers of the platforms your saved posts come from.

## Requirements

iPhone or iPad with iOS 18 or later. Some interface touches use iOS 26 features when available.
