---
title: Privacy policy · Watchlist for Simkl
permalink: /privacy/
---

# Privacy policy

_Last updated: 2026-12-29_

Watchlist is an unofficial client for [Simkl](https://simkl.com). The app itself has no analytics, advertising or third-party crash reporting.

## What the app sends, and to whom

- **Simkl (api.simkl.com, simkl.com).** When you sign in, simkl.com opens in your browser and sends the app an access token. The app then uses Simkl's API to read and change your lists, ratings, watch history, playback progress, profile and statistics, and to search and browse titles. Every request carries the app's public client ID and name and version; while you're signed in every request also carries your access token, including searches and the titles you open.
- **Simkl's data files (data.simkl.in).** Trending lists and release calendars are downloaded as public files. Nothing about you is sent with them: your access token only goes to api.simkl.com.
- **TMDB (api.themoviedb.org), only with your own TMDB token.** In *Settings › Cast and crew* you can enter a free API Read Access Token from [TMDB](https://www.themoviedb.org/). The app then asks TMDB for the cast and crew of a title when you open its details page, for a person's page when you open it, and for people matching what you type in Search, sending your token, the title's or person's TMDB ID or your search words, and your phone's language. Nothing about your Simkl account or library is sent. Without a token the app never contacts TMDB. TMDB's [privacy policy](https://www.themoviedb.org/privacy-policy) applies.
- **Images (wsrv.nl).** Posters, backgrounds, avatars, cast photos and trailer thumbnails are loaded through the wsrv.nl image proxy that Simkl asks apps to use (cast photos come from TMDB's image server, image.tmdb.org, and trailer thumbnails from YouTube's, img.youtube.com; only the proxy contacts those). The proxy sees which image is requested and your IP address.
- **Google Play, for Watchlist Plus.** The app asks the Google Play app on your phone what Plus costs and whether you bought it, and opens Google Play's own screen when you buy it. Nothing about your Simkl account or library is sent. Google's purchase library, which is part of the app, also sends Google technical diagnostics about itself, such as your phone's model, Android version, country, mobile network and connection type. It can do that while the app is closed.
- **Links you open** (trailers on YouTube, IMDb, TMDB, MyAnimeList and others) open in your browser or the matching app, under their own privacy policies.

## What the app stores on your device

- Your Simkl access and refresh tokens, your TMDB token if you entered one, and your settings (theme, bottom bar, content types, library options, notifications).
- Whether you have Watchlist Plus.
- A copy of your library, your Simkl profile (name, avatar, …), show details and episode lists, so the app opens fast, works offline and asks Simkl for less.
- Which episodes and movies it already notified you about, and the upcoming episodes of shows you're watching and releases of movies you plan to watch (so it can still notify you if a check runs late).
- An HTTP and image cache.
- If the app crashes: the error's stack trace with the app version and phone model, shown to you the next time the app opens so you can copy it. It is deleted after it is shown and never sent anywhere.

Only your settings (theme, bottom bar, content types, library options and whether you hid the card that offers a TMDB token) are included in Android's own backup to your Google account, if you turned that on, and in a transfer to a new phone, so they come back after a reset or on a new phone. Nothing else above is: not your tokens (you sign in again on a new phone), not your TMDB token (you enter it again), not the library copy (downloaded again after signing in), not the notification setting (it needs the permission again on a new phone). Signing out deletes your Simkl tokens, the library copy, the profile, the episode lists, the HTTP cache, the saved pictures (posters, avatars, cast photos) and the record of which episodes and movies you were notified about, and the app signs out by itself when Simkl no longer accepts your sign-in (not used for about six months, or Watchlist removed from your connected apps on simkl.com). Your settings and your TMDB token are not part of the Simkl account and stay on the phone after signing out; you can remove the token in *Settings › Cast and crew*. Uninstalling the app deletes everything.

## Background activity

Only when you turn on notifications for new episodes and releases: about every 4 hours, with a network connection, the app downloads Simkl's public calendar files (episodes, and movie releases when movies are on) and compares them with your library as last synced. For each new episode or movie it announces, it downloads that title's poster (and a show's backdrop) picture (through wsrv.nl, as everywhere in the app) to show in the notification. It does not call Simkl's API or TMDB in the background. Google's purchase library may send its own diagnostics (see "Google Play" above).

## Payment

The app is free. Watchlist Plus is a one-time purchase that Google Play handles, under [Google's terms and privacy policy](https://policies.google.com/privacy). There is no subscription. The app only learns from Google Play whether Plus was bought and never sees your payment details.

## Permissions

- **Internet** and **network state**: to talk to Simkl (and TMDB, if you added a token).
- **Google Play billing**: to buy Watchlist Plus.
- **Notifications** (Android 13+, optional): for notifications about new episodes and movie releases.
- **Run at startup**, **wake lock** and **foreground service**: added by Android's WorkManager library, which runs the scheduled checks (new episodes and movie releases) and keeps them scheduled after the phone restarts.

If this changes, this file will be updated **before** the change is released.

Questions: open an issue at https://github.com/wim-to-watchlist/wim-to-watchlist.github.io/issues.
