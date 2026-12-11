# Static analysis: Indistract Minimalist Launcher 1.21-beta3

SHA-256 `12b6649643eca3527ff5f4de4818f7247dca3c2b8750a2cfbc3560cb2c1a0a89`
Package `com.indistractablelauncher.android`, versionCode 91, minSdk 21, targetSdk 34.

Method: decoded manifest, DEX class names and the JavaScript string table.
The app was not run and function bodies were not decompiled.
REA's own tools were not used.

## Structure
- React Native; UI logic is in `assets/index.android.bundle` (Hermes bytecode v96)
- Native modules: installed apps and icon packs, battery, calendar, do-not-disturb,
  settings, app usage
- Components: home activity, accessibility service (`TapLockService`), device admin
  receiver, Quick Settings tile (`ToggleService`)

## Features seen in UI text
Favourites, hidden apps, rename, search, themes, fonts, icon packs, clock, date,
battery, calendar, weather, screen time, quotes, year-progress widget, grayscale,
double tap to lock, swipe down for notifications. The free tier limits favourites
and hidden apps; Pro raises the limits.

## Services and permissions worth knowing
- Firebase (including Crashlytics and Performance) and Google Play Billing
- URLs in the bundle include `api.openweathermap.org` and
  `us-central1-indistractableproject.cloudfunctions.net` (purpose not established)
- Requests include usage stats, calendar read/write, coarse location, query all
  packages, overlay, and write secure settings

A declared permission or embedded URL does not show when, or whether, it is used.
